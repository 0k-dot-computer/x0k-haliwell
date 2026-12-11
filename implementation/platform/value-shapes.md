# Shapes: the language a value is checked against

```turtle folio:document
implementation:platform\/value-shapes a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A shape is a value of the data model that says which values a reader takes: leaves with bounds and annotations, lists, dictionaries, maybes, structs and enums, and definitions that may contain themselves. A shape is read under a closed metaschema, compiled once per use into a flat checker that walks a value once and names the place it fails, and identified by the pin of its canonical form." ;
    x0k:concerns "values", "shapes", "interfaces", "identity" ;
    x0k:cites implementation:platform\/datum,
        implementation:platform\/runtime-contract,
        implementation:platform\/datum-cbor ;
    x0k:constrainedBy architecture:core-and-edges ;
    x0k:implements architecture:value-shapes ;
    x0k:motivatedBy intent:5bac6281-af23-687c-661f-ef89737f69f6 ;
    folio:tangleCrate "crates/x0k-datum" ;
    folio:tangleRoot "src/shape.rs" .
```

Every value that crosses an interface is checked against the shape its
reader declared (`x0k:architecture/value-shapes`). This chapter is the
language those shapes are written in, the checker a shape compiles to, and
the fingerprint that identifies one.

Take the argument of Alice's model question, `{"prompt": "hi", "n": 3}`.
Its reader's shape says: a struct, closed because it is an argument, with a
required text `prompt` and an optional integer `n` between 1 and 8. The
checker walks the value once. It passes `{"prompt": "hi", "n": 3}`
unchanged, and refuses `{"prompt": "hi", "n": 9}` at `$.n`, which is above
its maximum, and `{"prompt": "hi", "temperature": 2}` at `$.temperature`,
which is not a field the shape names. Nothing is filled in, dropped or
re-spelled; the bytes the caller sent are the bytes that pass.

<a name="chunk-shape-head"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-head`</sub>

```rust {#shape-head}
//! Shapes: the language a value crossing an interface is checked against
//! (`corpora/x0k/implementation/platform/value-shapes.md`).

use std::cmp::Ordering;
use std::collections::{BTreeMap, BTreeSet};
use std::fmt;

use crate::{Datum, Integer, Reference};
```

## Keys and labels

A shape holds two kinds of names. A **key** reaches a value's bytes: a
field key, a variant name, an inline tag key. A **label** never does: a
definition's name. Keys are fixed, so a key is checked when it is born: it
is Unicode NFC, and a key someone other than the shape's namer adds is
qualified by that namer, `<namer>/<key>`, with exactly one slash between
two non-empty parts. Text values are never normalized; only keys are held
to NFC.

<a name="chunk-shape-key"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-key`</sub>

```rust {#shape-key}
/// A name that reaches a value's bytes: a field key, a variant name or an
/// inline tag key. NFC, and `<namer>/<key>` when someone other than the
/// shape's namer added it.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Key(String);

impl Key {
    /// `key`, or why it cannot be one.
    pub fn new(key: &str) -> Result<Key, BadKey> {
        if key.is_empty() {
            return Err(BadKey("a key is empty".into()));
        }
        if !unicode_normalization::is_nfc(key) {
            return Err(BadKey(format!("the key {key:?} is not NFC")));
        }
        match key.split_once('/') {
            Some((namer, rest)) if namer.is_empty() || rest.is_empty() || rest.contains('/') => {
                Err(BadKey(format!("the key {key:?} is not <namer>/<key>")))
            }
            _ => Ok(Key(key.to_string())),
        }
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}

/// Why a name cannot be a key.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct BadKey(pub String);

impl fmt::Display for BadKey {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

impl std::error::Error for BadKey {}

impl fmt::Display for Key {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

/// A key is looked up by the text a value carries.
impl std::borrow::Borrow<str> for Key {
    fn borrow(&self) -> &str {
        &self.0
    }
}
```

## The language

A shape is one of the leaves, a composite over shapes, or the use of a
definition (`x0k:architecture/value-shapes` §1):

- **Leaves:** `null`, `bool`, `int` with optional bounds, `float`, `text`,
  `bytes`, a value reference of a named format, a capability for a named
  interface, and `any`. A leaf may carry an annotation, a unit on a number
  or a format on text and bytes, which is part of the shape.
- **Composites:** `list` and `dict` of a shape, `maybe` (null or a shape),
  `struct` and `enum`.
- **Fields** are required, optional, or carry a default; a field may name
  the keys it was once known by (`was`).
- **Enums** spell their variants as bare text, as a single-entry map from
  the variant's name to its payload (`keyed`), or with the name under a tag
  key inside the variant's own map (`inline`).
- A struct or enum states whether it is open, or leaves that to where the
  shape is used.

<a name="chunk-shape-language"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-language`</sub>

```rust {#shape-language}
/// A shape: which values a reader takes.
#[derive(Clone, Debug, PartialEq)]
pub enum Shape {
    Null,
    Bool,
    Int { min: Option<Integer>, max: Option<Integer>, unit: Option<String> },
    Float { unit: Option<String> },
    Text { format: Option<String> },
    Bytes { format: Option<String> },
    /// A value reference of the named format.
    Value { format: String },
    /// A capability for the named interface.
    Capability { interface: String },
    Any,
    List(Box<Shape>),
    Dict(Box<Shape>),
    Maybe(Box<Shape>),
    /// `open` is `None` where the shape leaves it to its use.
    Struct { fields: BTreeMap<Key, Field>, open: Option<bool> },
    Enum { variants: BTreeMap<Key, Variant>, spelling: Spelling, open: Option<bool> },
    /// The definition labelled so.
    Use(String),
}

/// One field of a struct.
#[derive(Clone, Debug, PartialEq)]
pub struct Field {
    pub shape: Shape,
    pub presence: Presence,
    /// The keys this field was once known by, which a reader still takes.
    pub was: Vec<Key>,
}

/// Whether a value must carry a field. Absent, null and the default are
/// three different things; a default is the reader's, and no checked byte
/// ever holds it.
#[derive(Clone, Debug, PartialEq)]
pub enum Presence {
    Required,
    Optional,
    Default(Datum),
}

/// One variant of an enum.
#[derive(Clone, Debug, PartialEq)]
pub struct Variant {
    pub payload: Option<Shape>,
    pub was: Vec<Key>,
}

/// How an enum spells its variant.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Spelling {
    /// A bare name.
    Text,
    /// A single-entry map from the name to the payload.
    Keyed,
    /// The name under this tag key, inside the variant's own map.
    Inline(Key),
}

/// A shape and the definitions it names.
#[derive(Clone, Debug, PartialEq)]
pub struct Shaped {
    pub root: Shape,
    pub defs: BTreeMap<String, Shape>,
}

/// Where a shape is read, which decides the openness it leaves unsaid
/// (`x0k:architecture/value-shapes` §1).
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Use {
    /// An operation's argument: closed unless declared open.
    Argument,
    /// An operation's answer: structs open, enums closed, unless declared.
    Answer,
    /// A stored or synced value: open unless declared closed.
    Stored,
}

impl Use {
    fn struct_open(self) -> bool {
        !matches!(self, Use::Argument)
    }

    fn enum_open(self) -> bool {
        matches!(self, Use::Stored)
    }
}
```

## Its spelling, under a closed metaschema

A shape is itself a value: a map whose `kind` names what it is, with the
keys that kind takes. Every part may carry a `doc`, and the root may carry
`defs`, a map from labels to shapes. A field is a map with its `shape`, its
`presence` (`required` when unsaid), its `default` when the presence is
`default`, and its `was`. A variant is a map with an optional `payload` and
its `was`.

The metaschema is closed. A kind the language does not know, or a key a
kind does not take, refuses the whole shape: a checker that skipped a
feature it did not understand would check less than its author meant.

<a name="chunk-shape-fault"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-fault`</sub>

```rust {#shape-fault}
/// Why a spelling is not a shape, and where.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ShapeFault {
    pub at: String,
    pub why: String,
}

impl fmt::Display for ShapeFault {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}: {}", self.at, self.why)
    }
}

impl std::error::Error for ShapeFault {}

fn fault(at: &str, why: impl Into<String>) -> ShapeFault {
    ShapeFault { at: at.to_string(), why: why.into() }
}
```

<a name="chunk-shape-read"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-read`</sub>

```rust {#shape-read}
impl Shaped {
    /// The shape `spelling` spells, or why it spells none.
    pub fn read(spelling: &Datum) -> Result<Shaped, ShapeFault> {
        let map = map_of(spelling, "$")?;
        let defs = match map.get("defs") {
            None => BTreeMap::new(),
            Some(defs) => map_of(defs, "$.defs")?
                .iter()
                .map(|(label, shape)| Ok((label.clone(), read_shape(shape, &format!("$.defs.{label}"), false)?)))
                .collect::<Result<_, ShapeFault>>()?,
        };
        Ok(Shaped { root: read_shape(spelling, "$", true)?, defs })
    }
}

fn map_of<'a>(spelling: &'a Datum, at: &str) -> Result<&'a BTreeMap<String, Datum>, ShapeFault> {
    match spelling {
        Datum::Map(map) => Ok(map),
        _ => Err(fault(at, "is not a map")),
    }
}

fn text_field<'a>(map: &'a BTreeMap<String, Datum>, key: &str, at: &str) -> Result<Option<&'a str>, ShapeFault> {
    match map.get(key) {
        None => Ok(None),
        Some(Datum::Text(text)) => Ok(Some(text)),
        Some(_) => Err(fault(&format!("{at}.{key}"), "is not text")),
    }
}

fn key_of(name: &str, at: &str) -> Result<Key, ShapeFault> {
    Key::new(name).map_err(|bad| fault(at, bad.0))
}

fn keys_of(map: &BTreeMap<String, Datum>, at: &str) -> Result<Vec<Key>, ShapeFault> {
    match map.get("was") {
        None => Ok(Vec::new()),
        Some(Datum::List(names)) => names.iter().enumerate().map(|(index, name)| match name {
            Datum::Text(name) => key_of(name, &format!("{at}.was[{index}]")),
            _ => Err(fault(&format!("{at}.was[{index}]"), "is not text")),
        }).collect(),
        Some(_) => Err(fault(&format!("{at}.was"), "is not a list")),
    }
}

/// Refuse any key of `map` that `takes` does not name.
fn closed(map: &BTreeMap<String, Datum>, at: &str, what: &str, takes: &[&str]) -> Result<(), ShapeFault> {
    match map.keys().find(|key| !takes.contains(&key.as_str())) {
        Some(key) => Err(fault(at, format!("{key:?} is not part of {what}"))),
        None => Ok(()),
    }
}

fn read_shape(spelling: &Datum, at: &str, root: bool) -> Result<Shape, ShapeFault> {
    let map = map_of(spelling, at)?;
    let kind = text_field(map, "kind", at)?.ok_or_else(|| fault(at, "names no kind"))?;
    let takes: &[&str] = match kind {
        "null" | "bool" | "any" => &[],
        "int" => &["min", "max", "unit"],
        "float" => &["unit"],
        "text" | "bytes" | "value" => &["format"],
        "capability" => &["interface"],
        "list" | "dict" | "maybe" => &["of"],
        "struct" => &["fields", "open"],
        "enum" => &["variants", "spelling", "tag", "open"],
        "use" => &["def"],
        other => return Err(fault(at, format!("the kind {other:?} is not one this language reads"))),
    };
    let common: &[&str] = if root { &["kind", "doc", "defs"] } else { &["kind", "doc"] };
    if let Some(key) = map.keys().find(|key| !takes.contains(&key.as_str()) && !common.contains(&key.as_str())) {
        return Err(fault(at, format!("{key:?} is not part of a {kind} shape")));
    }
    let text = |key: &str| text_field(map, key, at).map(|text| text.map(str::to_string));
    let of = || map.get("of").ok_or_else(|| fault(at, format!("a {kind} shape names what it holds in \"of\"")))
        .and_then(|inner| read_shape(inner, &format!("{at}.of"), false));
    let open = match map.get("open") {
        None => None,
        Some(Datum::Bool(open)) => Some(*open),
        Some(_) => return Err(fault(&format!("{at}.open"), "is not a bool")),
    };
    Ok(match kind {
        "null" => Shape::Null,
        "bool" => Shape::Bool,
        "any" => Shape::Any,
        "int" => Shape::Int { min: int_bound(map, "min", at)?, max: int_bound(map, "max", at)?, unit: text("unit")? },
        "float" => Shape::Float { unit: text("unit")? },
        "text" => Shape::Text { format: text("format")? },
        "bytes" => Shape::Bytes { format: text("format")? },
        "value" => Shape::Value { format: text("format")?.ok_or_else(|| fault(at, "a value reference names its format"))? },
        "capability" => Shape::Capability {
            interface: text("interface")?.ok_or_else(|| fault(at, "a capability names its interface"))?,
        },
        "list" => Shape::List(Box::new(of()?)),
        "dict" => Shape::Dict(Box::new(of()?)),
        "maybe" => Shape::Maybe(Box::new(of()?)),
        "struct" => Shape::Struct { fields: read_fields(map, at)?, open },
        "enum" => {
            let spelling = match (text("spelling")?.as_deref(), text("tag")?) {
                (Some("text"), None) => Spelling::Text,
                (Some("keyed"), None) => Spelling::Keyed,
                (Some("inline"), Some(tag)) => Spelling::Inline(key_of(&tag, &format!("{at}.tag"))?),
                (Some("inline"), None) => return Err(fault(at, "an inline enum names its tag")),
                (Some(_), Some(_)) => return Err(fault(at, "only an inline enum names a tag")),
                (Some(other), None) => return Err(fault(&format!("{at}.spelling"), format!("{other:?} is not a spelling"))),
                (None, _) => return Err(fault(at, "an enum states its spelling")),
            };
            Shape::Enum { variants: read_variants(map, at)?, spelling, open }
        }
        "use" => Shape::Use(text("def")?.ok_or_else(|| fault(at, "a use names its definition"))?),
        _ => unreachable!("every kind the match above takes is spelled"),
    })
}

fn int_bound(map: &BTreeMap<String, Datum>, key: &str, at: &str) -> Result<Option<Integer>, ShapeFault> {
    match map.get(key) {
        None => Ok(None),
        Some(Datum::Integer(bound)) => Ok(Some(bound.clone())),
        Some(_) => Err(fault(&format!("{at}.{key}"), "is not an integer")),
    }
}

fn read_fields(map: &BTreeMap<String, Datum>, at: &str) -> Result<BTreeMap<Key, Field>, ShapeFault> {
    let Some(fields) = map.get("fields") else { return Ok(BTreeMap::new()) };
    map_of(fields, &format!("{at}.fields"))?.iter().map(|(name, field)| {
        let at = format!("{at}.fields.{name}");
        let key = key_of(name, &at)?;
        let spelled = map_of(field, &at)?;
        closed(spelled, &at, "a field", &["shape", "presence", "default", "was", "doc"])?;
        let shape = spelled.get("shape").ok_or_else(|| fault(&at, "a field names its shape"))
            .and_then(|shape| read_shape(shape, &format!("{at}.shape"), false))?;
        let presence = match (text_field(spelled, "presence", &at)?, spelled.get("default")) {
            (None | Some("required"), None) => Presence::Required,
            (Some("optional"), None) => Presence::Optional,
            (Some("default"), Some(default)) => Presence::Default(default.clone()),
            (Some("default"), None) => return Err(fault(&at, "a defaulted field states its default")),
            (_, Some(_)) => return Err(fault(&at, "only a field whose presence is default states one")),
            (Some(other), None) => return Err(fault(&format!("{at}.presence"), format!("{other:?} is not a presence"))),
        };
        Ok((key, Field { shape, presence, was: keys_of(spelled, &at)? }))
    }).collect()
}

fn read_variants(map: &BTreeMap<String, Datum>, at: &str) -> Result<BTreeMap<Key, Variant>, ShapeFault> {
    let Some(variants) = map.get("variants") else { return Ok(BTreeMap::new()) };
    map_of(variants, &format!("{at}.variants"))?.iter().map(|(name, variant)| {
        let at = format!("{at}.variants.{name}");
        let key = key_of(name, &at)?;
        let spelled = map_of(variant, &at)?;
        closed(spelled, &at, "a variant", &["payload", "was", "doc"])?;
        let payload = spelled.get("payload").map(|payload| read_shape(payload, &format!("{at}.payload"), false)).transpose()?;
        Ok((key, Variant { payload, was: keys_of(spelled, &at)? }))
    }).collect()
}
```

## Compiled once, for one use

A shape is compiled once for the use it is read in, into a flat table of
nodes: each definition becomes one node however often it is used, so a
shape that contains itself is a table whose nodes point back into it. The
openness a struct or enum leaves unsaid is decided now, from the use: an
argument is closed, an answer's structs are open and its enums closed, and
a stored or synced value is open throughout.

Compiling is where the shape is held to the rest of the language:

- every definition a shape uses exists, and none stands for itself without
  a struct, enum, list, dictionary or maybe in between;
- a bound's minimum is not above its maximum;
- a text enum's variants carry no payload, and an inline enum's payloads
  are structs that do not name the tag;
- a former key is no other field's or variant's key or former key;
- a declared default fits its field's shape.

<a name="chunk-shape-compiled"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-compiled`</sub>

```rust {#shape-compiled}
/// A shape compiled for one use: a flat table of nodes, walked once per
/// value.
#[derive(Clone, Debug, PartialEq)]
pub struct Compiled {
    nodes: Vec<Node>,
    root: usize,
    /// The nodes definitions compiled to, the only ones the canonical form
    /// numbers.
    entries: BTreeSet<usize>,
}

#[derive(Clone, Debug, PartialEq)]
enum Node {
    Null,
    Bool,
    Int { min: Option<Integer>, max: Option<Integer>, unit: Option<String> },
    Float { unit: Option<String> },
    Text { format: Option<String> },
    Bytes { format: Option<String> },
    Value { format: String },
    Capability { interface: String },
    Any,
    List(usize),
    Dict(usize),
    Maybe(usize),
    Struct { fields: BTreeMap<Key, Slot>, former: BTreeMap<Key, Key>, open: bool },
    Enum { variants: BTreeMap<Key, Option<usize>>, was: BTreeMap<Key, Vec<Key>>, former: BTreeMap<Key, Key>, spelling: Spelling, open: bool },
    /// A place a definition's node is filled in, while it is compiled.
    Pending,
}

#[derive(Clone, Debug, PartialEq)]
struct Slot {
    node: usize,
    presence: Presence,
    was: Vec<Key>,
}
```

<a name="chunk-shape-compile"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-compile`</sub>

```rust {#shape-compile}
impl Shaped {
    /// This shape compiled for `use_`, or why it cannot be.
    pub fn compile(&self, use_: Use) -> Result<Compiled, ShapeFault> {
        let mut compiler = Compiler { shaped: self, use_, nodes: Vec::new(), defs: BTreeMap::new() };
        let root = compiler.node(&self.root, "$", &mut Vec::new())?;
        let entries = compiler.defs.values().copied().collect();
        let compiled = Compiled { nodes: compiler.nodes, root, entries };
        compiled.hold_defaults()?;
        Ok(compiled)
    }
}

struct Compiler<'s> {
    shaped: &'s Shaped,
    use_: Use,
    nodes: Vec<Node>,
    defs: BTreeMap<String, usize>,
}

impl Compiler<'_> {
    fn push(&mut self, node: Node) -> usize {
        self.nodes.push(node);
        self.nodes.len() - 1
    }

    /// The node `shape` compiles to. `using` is the chain of definitions
    /// entered through nothing but uses, which may not close on itself.
    fn node(&mut self, shape: &Shape, at: &str, using: &mut Vec<String>) -> Result<usize, ShapeFault> {
        let node = match shape {
            Shape::Use(label) => return self.def(label, at, using),
            Shape::Null => Node::Null,
            Shape::Bool => Node::Bool,
            Shape::Any => Node::Any,
            Shape::Int { min, max, unit } => {
                if let (Some(min), Some(max)) = (min, max) {
                    if numeric(min, max) == Ordering::Greater {
                        return Err(fault(at, format!("its minimum {} is above its maximum {}", min.as_decimal(), max.as_decimal())));
                    }
                }
                Node::Int { min: min.clone(), max: max.clone(), unit: unit.clone() }
            }
            Shape::Float { unit } => Node::Float { unit: unit.clone() },
            Shape::Text { format } => Node::Text { format: format.clone() },
            Shape::Bytes { format } => Node::Bytes { format: format.clone() },
            Shape::Value { format } => Node::Value { format: format.clone() },
            Shape::Capability { interface } => Node::Capability { interface: interface.clone() },
            Shape::List(of) => Node::List(self.node(of, &format!("{at}[]"), &mut Vec::new())?),
            Shape::Dict(of) => Node::Dict(self.node(of, &format!("{at}{{}}"), &mut Vec::new())?),
            Shape::Maybe(of) => Node::Maybe(self.node(of, at, &mut Vec::new())?),
            Shape::Struct { fields, open } => {
                let mut slots = BTreeMap::new();
                for (key, field) in fields {
                    let node = self.node(&field.shape, &format!("{at}.{key}"), &mut Vec::new())?;
                    slots.insert(key.clone(), Slot { node, presence: field.presence.clone(), was: field.was.clone() });
                }
                let former = formers(fields.iter().map(|(key, field)| (key, &field.was)), at)?;
                Node::Struct { fields: slots, former, open: open.unwrap_or(self.use_.struct_open()) }
            }
            Shape::Enum { variants, spelling, open } => {
                let mut payloads = BTreeMap::new();
                for (key, variant) in variants {
                    let at = format!("{at}.{key}");
                    let payload = match (&variant.payload, spelling) {
                        (Some(_), Spelling::Text) => return Err(fault(&at, "a text enum's variant carries no payload")),
                        (Some(payload), _) => Some(self.node(payload, &at, &mut Vec::new())?),
                        (None, _) => None,
                    };
                    payloads.insert(key.clone(), payload);
                }
                let former = formers(variants.iter().map(|(key, variant)| (key, &variant.was)), at)?;
                let was = variants.iter().map(|(key, variant)| (key.clone(), variant.was.clone())).collect();
                Node::Enum { variants: payloads, was, former, spelling: spelling.clone(), open: open.unwrap_or(self.use_.enum_open()) }
            }
        };
        let index = self.push(node);
        if let Node::Enum { variants, spelling: Spelling::Inline(tag), .. } = &self.nodes[index] {
            for (name, payload) in variants.clone() {
                if let Some(payload) = payload {
                    self.inline_payload(payload, tag.clone(), &format!("{at}.{name}"))?;
                }
            }
        }
        Ok(index)
    }

    /// The node the definition `label` compiles to, compiled once.
    fn def(&mut self, label: &str, at: &str, using: &mut Vec<String>) -> Result<usize, ShapeFault> {
        if let Some(index) = self.defs.get(label) {
            return Ok(*index);
        }
        if using.iter().any(|entered| entered == label) {
            return Err(fault(at, format!("the definition {label:?} stands for itself")));
        }
        let shape = self.shaped.defs.get(label).ok_or_else(|| fault(at, format!("no definition is labelled {label:?}")))?;
        if let Shape::Use(_) = shape {
            using.push(label.to_string());
            let index = self.node(shape, at, using)?;
            using.pop();
            self.defs.insert(label.to_string(), index);
            return Ok(index);
        }
        let index = self.push(Node::Pending);
        self.defs.insert(label.to_string(), index);
        let compiled = self.node(shape, &format!("$.defs.{label}"), &mut Vec::new())?;
        self.nodes[index] = self.nodes[compiled].clone();
        Ok(index)
    }

    /// An inline enum's payload is a struct that does not name its tag.
    fn inline_payload(&self, payload: usize, tag: Key, at: &str) -> Result<(), ShapeFault> {
        match &self.nodes[payload] {
            Node::Struct { fields, former, .. } if fields.contains_key(&tag) || former.contains_key(&tag) => {
                Err(fault(at, format!("an inline variant's struct names its enum's tag {:?}", tag.as_str())))
            }
            Node::Struct { .. } | Node::Pending => Ok(()),
            _ => Err(fault(at, "an inline variant's payload is a struct")),
        }
    }
}

/// Each former key and the key it now reads as; a former key that is any
/// other name of the struct or enum is refused.
fn formers<'a>(names: impl Iterator<Item = (&'a Key, &'a Vec<Key>)> + Clone, at: &str) -> Result<BTreeMap<Key, Key>, ShapeFault> {
    let current: BTreeSet<&Key> = names.clone().map(|(key, _)| key).collect();
    let mut former = BTreeMap::new();
    for (key, was) in names {
        for old in was {
            if current.contains(old) || former.insert(old.clone(), key.clone()).is_some() {
                return Err(fault(&format!("{at}.{key}"), format!("its former key {:?} is another name of this shape", old.as_str())));
            }
        }
    }
    Ok(former)
}

/// `a` against `b`, as the integers they spell.
fn numeric(a: &Integer, b: &Integer) -> Ordering {
    match (a.is_negative(), b.is_negative()) {
        (true, false) => Ordering::Less,
        (false, true) => Ordering::Greater,
        (negative, _) => {
            let (a, b) = (a.as_decimal().trim_start_matches('-'), b.as_decimal().trim_start_matches('-'));
            let magnitude = a.len().cmp(&b.len()).then_with(|| a.cmp(b));
            if negative { magnitude.reverse() } else { magnitude }
        }
    }
}
```

A declared default is held to its field's shape once the whole shape is
compiled, so a default that would itself be refused is caught when the
shape is built, not when a reader first applies it.

<a name="chunk-shape-defaults"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-defaults`</sub>

```rust {#shape-defaults}
impl Compiled {
    fn hold_defaults(&self) -> Result<(), ShapeFault> {
        for node in &self.nodes {
            let Node::Struct { fields, .. } = node else { continue };
            for (key, slot) in fields {
                if let Presence::Default(default) = &slot.presence {
                    self.walk(slot.node, default, &mut Vec::new()).map_err(|misfit| {
                        fault(&format!("the field {key}"), format!("its default does not fit its shape: {misfit}"))
                    })?;
                }
            }
        }
        Ok(())
    }
}
```

## One walk

A value is checked in one walk over its nodes. The place a value fails is
named as a path, `$.items[2].name`, and nothing outside the failing place
is reinterpreted to absorb it:

- a struct field the value carries under its key, or under one former key,
  is checked; a value that carries both the key and a former key, or two
  former keys, misfits at that field;
- a required field the value does not carry misfits; an optional or
  defaulted one does not, since a default is the reader's;
- a closed struct refuses a key it does not name, and an open one passes it;
- a text enum takes a variant's name or former name; a keyed one takes a
  single-entry map from a name to its payload; an inline one takes a map
  holding the name under its tag, whose other keys are the payload's.

<a name="chunk-shape-check"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-check`</sub>

```rust {#shape-check}
/// Where a value fails its shape, and how.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Misfit {
    pub at: String,
    pub fails: String,
}

impl fmt::Display for Misfit {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} {}", self.at, self.fails)
    }
}

impl std::error::Error for Misfit {}

/// One step of the path to a place.
#[derive(Clone, Debug)]
enum Step<'v> {
    Key(&'v str),
    Index(usize),
}

fn misfit(at: &[Step<'_>], fails: impl Into<String>) -> Misfit {
    let mut path = String::from("$");
    for step in at {
        match step {
            Step::Key(key) => {
                path.push('.');
                path.push_str(key);
            }
            Step::Index(index) => path.push_str(&format!("[{index}]")),
        }
    }
    Misfit { at: path, fails: fails.into() }
}

/// A misfit at the field `key` below `at`, which the value may not carry.
fn misfit_at(at: &[Step<'_>], key: &Key, fails: impl Into<String>) -> Misfit {
    let mut refused = misfit(at, fails);
    refused.at.push('.');
    refused.at.push_str(key.as_str());
    refused
}

impl Compiled {
    /// Whether `value` fits; the value itself is never changed.
    pub fn check(&self, value: &Datum) -> Result<(), Misfit> {
        self.walk(self.root, value, &mut Vec::new())
    }

    fn walk<'v>(&self, node: usize, value: &'v Datum, at: &mut Vec<Step<'v>>) -> Result<(), Misfit> {
        match (&self.nodes[node], value) {
            (Node::Any, _) | (Node::Null, Datum::Null) | (Node::Bool, Datum::Bool(_)) => Ok(()),
            (Node::Int { min, max, .. }, Datum::Integer(n)) => {
                if min.as_ref().is_some_and(|min| numeric(n, min) == Ordering::Less) {
                    return Err(misfit(at, "is below its minimum"));
                }
                if max.as_ref().is_some_and(|max| numeric(n, max) == Ordering::Greater) {
                    return Err(misfit(at, "is above its maximum"));
                }
                Ok(())
            }
            (Node::Float { .. }, Datum::Float(_)) | (Node::Text { .. }, Datum::Text(_)) | (Node::Bytes { .. }, Datum::Bytes(_)) => Ok(()),
            (Node::Value { format }, Datum::Reference(Reference::Value { format: held, .. })) if held == format => Ok(()),
            (Node::Capability { .. }, Datum::Reference(Reference::Capability(_))) => Ok(()),
            (Node::Maybe(_), Datum::Null) => Ok(()),
            (Node::Maybe(of), _) => self.walk(*of, value, at),
            (Node::List(of), Datum::List(items)) => {
                for (index, item) in items.iter().enumerate() {
                    at.push(Step::Index(index));
                    self.walk(*of, item, at)?;
                    at.pop();
                }
                Ok(())
            }
            (Node::Dict(of), Datum::Map(entries)) => {
                for (key, item) in entries {
                    at.push(Step::Key(key));
                    self.walk(*of, item, at)?;
                    at.pop();
                }
                Ok(())
            }
            (Node::Struct { .. }, Datum::Map(entries)) => self.fields(node, entries, None, at),
            (Node::Enum { .. }, _) => self.variant(node, value, at),
            (expected, _) => Err(misfit(at, format!("is not {}", expected.noun()))),
        }
    }

    /// The fields of the struct `node` against `entries`, which may hold
    /// an inline enum's `tag` beside them.
    fn fields<'v>(&self, node: usize, entries: &'v BTreeMap<String, Datum>, tag: Option<&Key>, at: &mut Vec<Step<'v>>)
        -> Result<(), Misfit> {
        let Node::Struct { fields, former, open } = &self.nodes[node] else { unreachable!("fields of a struct node") };
        for (key, slot) in fields {
            let mut carried = std::iter::once(key).chain(&slot.was).filter_map(|name| entries.get_key_value(name.as_str()));
            match (carried.next(), carried.next()) {
                (None, _) if slot.presence == Presence::Required => return Err(misfit_at(at, key, "is required")),
                (None, _) => {}
                (Some((name, item)), None) => {
                    at.push(Step::Key(name));
                    self.walk(slot.node, item, at)?;
                    at.pop();
                }
                (Some((first, _)), Some((second, _))) => {
                    return Err(misfit_at(at, key, format!("is carried as both {first} and {second}")));
                }
            }
        }
        if !open {
            let named = |name: &String| {
                fields.contains_key(name.as_str())
                    || former.contains_key(name.as_str())
                    || tag.is_some_and(|tag| tag.as_str() == name)
            };
            if let Some(name) = entries.keys().find(|name| !named(name)) {
                at.push(Step::Key(name));
                let refused = misfit(at, "is not a field this shape names");
                at.pop();
                return Err(refused);
            }
        }
        Ok(())
    }

    /// The variant of the enum `node` that `value` spells.
    fn variant<'v>(&self, node: usize, value: &'v Datum, at: &mut Vec<Step<'v>>) -> Result<(), Misfit> {
        let Node::Enum { variants, former, spelling, open, .. } = &self.nodes[node] else { unreachable!("variant of an enum node") };
        let named = |name: &str| -> Option<&Option<usize>> {
            variants.get(name).or_else(|| former.get(name).and_then(|now| variants.get(now)))
        };
        let unknown = |at: &[Step<'_>], name: &str| {
            if *open { Ok(()) } else { Err(misfit(at, format!("names {name:?}, which is not a variant this shape names"))) }
        };
        match (spelling, value) {
            (Spelling::Text, Datum::Text(name)) => match named(name) {
                Some(_) => Ok(()),
                None => unknown(at, name),
            },
            (Spelling::Keyed, Datum::Map(entries)) if entries.len() == 1 => {
                let (name, payload) = entries.iter().next().expect("one entry");
                match named(name) {
                    Some(Some(of)) => {
                        at.push(Step::Key(name));
                        self.walk(*of, payload, at)?;
                        at.pop();
                        Ok(())
                    }
                    Some(None) if matches!(payload, Datum::Null) => Ok(()),
                    Some(None) => Err(misfit(at, format!("variant {name:?} carries no payload"))),
                    None => unknown(at, name),
                }
            }
            (Spelling::Inline(tag), Datum::Map(entries)) => match entries.get(tag.as_str()) {
                Some(Datum::Text(name)) => match named(name) {
                    Some(Some(of)) => self.fields(*of, entries, Some(tag), at),
                    Some(None) => Ok(()),
                    None => unknown(at, name),
                },
                Some(_) => Err(misfit(at, format!("its {tag} is not a variant name"))),
                None => Err(misfit(at, format!("has no {tag}"))),
            },
            (Spelling::Text, _) => Err(misfit(at, "is not a variant name")),
            (Spelling::Keyed, _) => Err(misfit(at, "is not a single-entry map naming a variant")),
            (Spelling::Inline(tag), _) => Err(misfit(at, format!("is not a map holding its variant under {tag}"))),
        }
    }
}

impl Node {
    /// What a value of this node is, for a misfit.
    fn noun(&self) -> &'static str {
        match self {
            Node::Null => "null",
            Node::Bool => "a bool",
            Node::Int { .. } => "an integer",
            Node::Float { .. } => "a float",
            Node::Text { .. } => "text",
            Node::Bytes { .. } => "bytes",
            Node::Value { .. } => "a value reference of its format",
            Node::Capability { .. } => "a capability",
            Node::Any => "anything",
            Node::List(_) => "a list",
            Node::Dict(_) | Node::Struct { .. } => "a map",
            Node::Maybe(_) => "null or its shape",
            Node::Enum { .. } => "a variant",
            Node::Pending => "a compiled shape",
        }
    }
}
```

## The canonical form, and the fingerprint

A shape's identity is its **fingerprint**: the pin of its canonical form
(`x0k:architecture/value-shapes` §5). The canonical form is the compiled
shape spelled back as a value:

- documentation is dropped; defaults, annotations and former keys are kept,
  former keys sorted;
- openness and an enum's spelling are always stated;
- a definition that does not contain itself is written in place, so
  renaming one, extracting one or writing one in place moves nothing;
- a definition that contains itself is numbered by the order it is first
  reached, walking fields and variants in key order, and written under
  `defs` by its number;
- a definition nothing reaches is not there at all.

Equal fingerprints mean the same shape. Unequal ones mean only that the
two must be resolved against each other: two spellings of one recursive
shape may differ.

The pin is the PLAN pin, which this crate does not compute: the machine
here is language-neutral and holds a fingerprint as it holds an interface
pin, as an opaque name. So the fingerprint is asked of a `Pinner`, which
the adapter that knows the pin supplies (`x0k:implementation/platform/runtime-plan`).

<a name="chunk-shape-canonical"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-canonical`</sub>

```rust {#shape-canonical}
/// What pins a value: the adapter that knows the pin implements it.
pub trait Pinner {
    fn pin(&self, value: &Datum) -> Result<String, Unpinnable>;
}

/// A value its pinner cannot pin, and why.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Unpinnable(pub String);

impl fmt::Display for Unpinnable {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "the value cannot be pinned: {}", self.0)
    }
}

impl std::error::Error for Unpinnable {}

/// A shape's identity: the pin of its canonical form.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Fingerprint(pub String);

impl Compiled {
    /// This shape's fingerprint, pinned by `pinner`.
    pub fn fingerprint(&self, pinner: &dyn Pinner) -> Result<Fingerprint, Unpinnable> {
        pinner.pin(&self.canonical()).map(Fingerprint)
    }

    /// This shape spelled canonically.
    pub fn canonical(&self) -> Datum {
        let recursive = self.recursive();
        let mut numbers = BTreeMap::new();
        let mut queue = Vec::new();
        let root = self.spell(self.root, &recursive, &mut numbers, &mut queue);
        let mut defs = BTreeMap::new();
        while let Some(node) = queue.pop() {
            let number = numbers[&node];
            let body = self.spell_body(node, &recursive, &mut numbers, &mut queue);
            defs.insert(number.to_string(), body);
        }
        let Datum::Map(mut root) = root else { unreachable!("every spelled shape is a map") };
        if !defs.is_empty() {
            root.insert("defs".into(), Datum::Map(defs));
        }
        Datum::Map(root)
    }

    /// The definitions that reach themselves.
    fn recursive(&self) -> BTreeSet<usize> {
        self.entries.iter().copied().filter(|start| {
            let mut seen = BTreeSet::new();
            let mut stack = self.children(*start);
            while let Some(node) = stack.pop() {
                if node == *start {
                    return true;
                }
                if seen.insert(node) {
                    stack.extend(self.children(node));
                }
            }
            false
        }).collect()
    }

    fn children(&self, node: usize) -> Vec<usize> {
        match &self.nodes[node] {
            Node::List(of) | Node::Dict(of) | Node::Maybe(of) => vec![*of],
            Node::Struct { fields, .. } => fields.values().map(|slot| slot.node).collect(),
            Node::Enum { variants, .. } => variants.values().flatten().copied().collect(),
            _ => Vec::new(),
        }
    }

    /// `node` as a use of its number when it reaches itself, in place
    /// otherwise.
    fn spell(&self, node: usize, recursive: &BTreeSet<usize>, numbers: &mut BTreeMap<usize, usize>, queue: &mut Vec<usize>) -> Datum {
        if recursive.contains(&node) {
            let next = numbers.len();
            let number = *numbers.entry(node).or_insert_with(|| {
                queue.insert(0, node);
                next
            });
            return Datum::Map(BTreeMap::from([
                ("kind".to_string(), text_datum("use")),
                ("def".to_string(), text_datum(&number.to_string())),
            ]));
        }
        self.spell_body(node, recursive, numbers, queue)
    }

    fn spell_body(&self, node: usize, recursive: &BTreeSet<usize>, numbers: &mut BTreeMap<usize, usize>, queue: &mut Vec<usize>) -> Datum {
        let mut spelled = BTreeMap::new();
        let mut put = |key: &str, value: Datum| {
            spelled.insert(key.to_string(), value);
        };
        let annotation = |value: &Option<String>| value.as_deref().map(text_datum);
        match &self.nodes[node] {
            Node::Null => put("kind", text_datum("null")),
            Node::Bool => put("kind", text_datum("bool")),
            Node::Any => put("kind", text_datum("any")),
            Node::Int { min, max, unit } => {
                put("kind", text_datum("int"));
                if let Some(min) = min { put("min", Datum::Integer(min.clone())) }
                if let Some(max) = max { put("max", Datum::Integer(max.clone())) }
                if let Some(unit) = annotation(unit) { put("unit", unit) }
            }
            Node::Float { unit } => {
                put("kind", text_datum("float"));
                if let Some(unit) = annotation(unit) { put("unit", unit) }
            }
            Node::Text { format } | Node::Bytes { format } => {
                put("kind", text_datum(if matches!(self.nodes[node], Node::Text { .. }) { "text" } else { "bytes" }));
                if let Some(format) = annotation(format) { put("format", format) }
            }
            Node::Value { format } => {
                put("kind", text_datum("value"));
                put("format", text_datum(format));
            }
            Node::Capability { interface } => {
                put("kind", text_datum("capability"));
                put("interface", text_datum(interface));
            }
            Node::List(of) | Node::Dict(of) | Node::Maybe(of) => {
                let kind = match self.nodes[node] { Node::List(_) => "list", Node::Dict(_) => "dict", _ => "maybe" };
                put("kind", text_datum(kind));
                put("of", self.spell(*of, recursive, numbers, queue));
            }
            Node::Struct { fields, open, .. } => {
                put("kind", text_datum("struct"));
                put("open", Datum::Bool(*open));
                let fields = fields.iter().map(|(key, slot)| {
                    let mut field = BTreeMap::from([("shape".to_string(), self.spell(slot.node, recursive, numbers, queue))]);
                    let presence = match &slot.presence {
                        Presence::Required => "required",
                        Presence::Optional => "optional",
                        Presence::Default(default) => {
                            field.insert("default".into(), default.clone());
                            "default"
                        }
                    };
                    field.insert("presence".into(), text_datum(presence));
                    if !slot.was.is_empty() {
                        field.insert("was".into(), sorted(&slot.was));
                    }
                    (key.as_str().to_string(), Datum::Map(field))
                }).collect();
                put("fields", Datum::Map(fields));
            }
            Node::Enum { variants, was, spelling, open, .. } => {
                put("kind", text_datum("enum"));
                put("open", Datum::Bool(*open));
                match spelling {
                    Spelling::Text => put("spelling", text_datum("text")),
                    Spelling::Keyed => put("spelling", text_datum("keyed")),
                    Spelling::Inline(tag) => {
                        put("spelling", text_datum("inline"));
                        put("tag", text_datum(tag.as_str()));
                    }
                }
                let variants = variants.iter().map(|(key, payload)| {
                    let mut variant = BTreeMap::new();
                    if let Some(payload) = payload {
                        variant.insert("payload".to_string(), self.spell(*payload, recursive, numbers, queue));
                    }
                    if let Some(former) = was.get(key).filter(|former| !former.is_empty()) {
                        variant.insert("was".to_string(), sorted(former));
                    }
                    (key.as_str().to_string(), Datum::Map(variant))
                }).collect();
                put("variants", Datum::Map(variants));
            }
            Node::Pending => unreachable!("a compiled shape holds no pending node"),
        }
        Datum::Map(spelled)
    }
}

fn text_datum(value: &str) -> Datum {
    Datum::Text(value.to_string())
}

fn sorted(keys: &[Key]) -> Datum {
    let mut keys: Vec<&Key> = keys.iter().collect();
    keys.sort();
    keys.dedup();
    Datum::List(keys.into_iter().map(|key| text_datum(key.as_str())).collect())
}
```

The checker's claims are data, so another implementation runs the same
ones: what a shape takes, what it refuses and the place a misfit names
are `vectors/shape-check.json`, and the shapes the language refuses to
build are `vectors/shape-read.json`
(`x0k:implementation/platform/datum` § The conformance vectors). The
tests below pin what the vectors do not: a key's rules through its
constructor, and the canonical form a fingerprint pins.

<a name="chunk-shape-tests"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-tests`</sub>

```rust {#shape-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use serde_json::json;

    fn shaped(spelling: serde_json::Value) -> Shaped {
        Shaped::read(&Datum::from_json(&spelling)).expect("a shape")
    }

    fn compiled(spelling: serde_json::Value, use_: Use) -> Compiled {
        shaped(spelling).compile(use_).expect("compiles")
    }

    struct Bytes;
    impl Pinner for Bytes {
        fn pin(&self, value: &Datum) -> Result<String, Unpinnable> {
            Ok(value.to_cbor().iter().map(|byte| format!("{byte:02x}")).collect())
        }
    }

    #[test]
    fn a_key_is_nfc_and_namer_qualified() {
        assert!(Key::new("caf\u{e9}").is_ok());
        assert!(Key::new("cafe\u{301}").is_err_and(|bad| bad.0.contains("is not NFC")), "the same word, decomposed");
        assert!(Key::new("acme/rating").is_ok());
        for bad in ["/rating", "acme/", "a/b/c"] {
            assert!(Key::new(bad).is_err(), "{bad}");
        }
    }

    #[test]
    fn the_canonical_form_ignores_labels_docs_and_extraction() {
        let inline = compiled(json!({ "kind": "struct", "doc": "a pair", "fields": {
            "left": { "shape": { "kind": "int", "unit": "ms" } }, "right": { "shape": { "kind": "int", "unit": "ms" } } } }), Use::Argument);
        let extracted = compiled(json!({ "kind": "struct", "fields": {
            "left": { "shape": { "kind": "use", "def": "duration" } }, "right": { "shape": { "kind": "use", "def": "span" } } },
            "defs": { "duration": { "kind": "int", "unit": "ms" }, "span": { "kind": "use", "def": "duration" }, "unused": { "kind": "bool" } } }), Use::Argument);
        assert_eq!(inline.canonical(), extracted.canonical(), "writing a definition in place or extracting it moves nothing");
        assert_eq!(inline.fingerprint(&Bytes), extracted.fingerprint(&Bytes));
        let seconds = compiled(json!({ "kind": "struct", "fields": {
            "left": { "shape": { "kind": "int", "unit": "s" } }, "right": { "shape": { "kind": "int", "unit": "ms" } } } }), Use::Argument);
        assert_ne!(inline.fingerprint(&Bytes), seconds.fingerprint(&Bytes), "a unit is part of the shape");
        let stored = compiled(json!({ "kind": "struct", "fields": {
            "left": { "shape": { "kind": "int", "unit": "ms" } }, "right": { "shape": { "kind": "int", "unit": "ms" } } } }), Use::Stored);
        assert_ne!(inline.canonical(), stored.canonical(), "openness is stated, and a use decides what is unsaid");
    }

    #[test]
    fn a_recursive_shape_is_numbered_by_where_it_is_first_reached() {
        let tree = |label: &str| json!({ "kind": "use", "def": label, "defs": { label: { "kind": "struct", "fields": {
            "children": { "shape": { "kind": "list", "of": { "kind": "use", "def": label } } } } } } });
        let canonical = compiled(tree("node"), Use::Stored).canonical();
        assert_eq!(canonical, compiled(tree("branch"), Use::Stored).canonical(), "renaming a recursive definition moves nothing");
        let Datum::Map(spelled) = &canonical else { panic!("a map") };
        assert_eq!(spelled.get("def"), Some(&text_datum("0")));
        let Some(Datum::Map(defs)) = spelled.get("defs") else { panic!("its definitions") };
        assert_eq!(defs.keys().collect::<Vec<_>>(), ["0"]);
    }
}
```

## Resolving a writer against a reader

Two sides of an interface each hold a shape: the one that writes a value
and the one that reads it. `resolve` says, before any value crosses,
whether what the writer may send is something the reader takes
(`x0k:architecture/value-shapes` §3). It answers **Total** when every
value the writer may send fits, **Partial** with the places where some of
them will be refused, and **Disjoint** with the place where none can fit.

Take a program that sends `{"prompt": text, "n": int 1..16}` to a handler
that reads `{"prompt": text, "n": int 1..8}`. The kinds agree, and the
bounds overlap without the writer's lying inside the reader's, so the
answer is Partial at `$.n`: a call with `n` of 3 passes, one with `n` of 12
is refused when it crosses. Had the handler read `n` as text, no call could
fit and the answer would be Disjoint at `$.n`.

**What must hold.** `resolve` is a pure function of the two compiled shapes
and `RULES_VERSION`: no clock, no order of arrival, nothing read from
outside. Total is sound: if it answers Total, no value that fits the
writer misfits the reader. A shape resolves Total against itself.

The rules, each over a pair of nodes at one place:

- A reader that takes anything takes it. A writer that may send anything,
  or null where the reader takes no null, is Partial there against a
  stricter reader.
- Different kinds are Disjoint, and nothing converts: an integer is never
  read as a float, nor text as bytes. So are different units, formats,
  reference formats, capability interfaces and enum spellings.
- Integer bounds compare as sets: contained is Total, overlapping is
  Partial, apart is Disjoint.
- A list or a dictionary whose members cannot fit is Partial, not Disjoint:
  the empty one still crosses.
- A field the reader requires and the writer never names is Disjoint. One
  the writer may leave out (optional, or defaulted on its own side) and the
  reader requires is Partial.
- A field the writer names and a closed reader lacks is Partial, and
  Disjoint when the writer always sends it. An open writer against a closed
  reader is Partial at the struct: it may carry a field neither names.
- A reader's former keys (`was`) answer for a writer's old key. A writer
  that names both a key and one of its former keys is Disjoint there.
- A field the writer always sends whose value cannot fit is Disjoint; one
  it may leave out is Partial.
- A variant a closed reader lacks, or whose payload cannot fit, is Partial.
  Enums none of whose variants can cross are Disjoint.
- Recursive shapes resolve co-inductively: a pair already under comparison
  is taken to hold.

<a name="chunk-shape-resolve"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-resolve`</sub>

```rust {#shape-resolve}
/// The rules `resolve` answers under. A recorded verdict names it, so a
/// later resolution under other rules can say why it differs.
pub const RULES_VERSION: u32 = 1;

/// Whether the values one shape writes fit another that reads them.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Verdict {
    /// Every value the writer may send fits.
    Total,
    /// Some values will be refused, at these places, in order.
    Partial(Vec<String>),
    /// No value can fit, at this place.
    Disjoint(String),
}

impl Verdict {
    /// Whether what `writer` may send is what `reader` takes.
    pub fn resolve(writer: &Compiled, reader: &Compiled) -> Verdict {
        let mut resolving = Resolving { writer, reader, held: BTreeSet::new(), partial: BTreeSet::new() };
        match resolving.pair(writer.root, reader.root, "$") {
            Err(Nowhere(place)) => Verdict::Disjoint(place),
            Ok(()) if resolving.partial.is_empty() => Verdict::Total,
            Ok(()) => Verdict::Partial(resolving.partial.into_iter().collect()),
        }
    }
}

/// The place where no value the writer may send can fit.
struct Nowhere(String);

struct Resolving<'s> {
    writer: &'s Compiled,
    reader: &'s Compiled,
    /// The pairs of nodes under comparison or compared.
    held: BTreeSet<(usize, usize)>,
    partial: BTreeSet<String>,
}

impl Resolving<'_> {
    /// Compare the writer's node `w` with the reader's `r` at `at`: `Err`
    /// with the place where no value can fit.
    fn pair(&mut self, w: usize, r: usize, at: &str) -> Result<(), Nowhere> {
        if !self.held.insert((w, r)) {
            return Ok(());
        }
        let (writer, reader) = (self.writer, self.reader);
        let same = |a: &Option<String>, b: &Option<String>| if a == b { Ok(()) } else { Err(Nowhere(at.to_string())) };
        match (&writer.nodes[w], &reader.nodes[r]) {
            (_, Node::Any) => Ok(()),
            (Node::Any, Node::Maybe(taken)) => self.pair(w, *taken, at),
            (Node::Any, _) => {
                self.partial.insert(at.to_string());
                Ok(())
            }
            (Node::Maybe(inner), Node::Maybe(taken)) => self.pair(*inner, *taken, at),
            (Node::Maybe(inner), _) => {
                self.partial.insert(at.to_string());
                self.pair(*inner, r, at)
            }
            (Node::Null, Node::Maybe(_)) => Ok(()),
            (_, Node::Maybe(taken)) => self.pair(w, *taken, at),
            (Node::Null, Node::Null) | (Node::Bool, Node::Bool) => Ok(()),
            (Node::Int { min, max, unit }, Node::Int { min: low, max: high, unit: read }) => {
                same(unit, read)?;
                let below = |a: &Option<Integer>, b: &Option<Integer>| matches!((a, b), (Some(a), Some(b)) if numeric(a, b) == Ordering::Less);
                if below(max, low) || below(high, min) {
                    return Err(Nowhere(at.to_string()));
                }
                let escapes_low = low.as_ref().is_some_and(|low| min.as_ref().is_none_or(|min| numeric(min, low) == Ordering::Less));
                let escapes_high = high.as_ref().is_some_and(|high| max.as_ref().is_none_or(|max| numeric(max, high) == Ordering::Greater));
                if escapes_low || escapes_high {
                    self.partial.insert(at.to_string());
                }
                Ok(())
            }
            (Node::Float { unit }, Node::Float { unit: read }) => same(unit, read),
            (Node::Text { format }, Node::Text { format: read }) | (Node::Bytes { format }, Node::Bytes { format: read }) => same(format, read),
            (Node::Value { format }, Node::Value { format: read }) => if format == read { Ok(()) } else { Err(Nowhere(at.to_string())) },
            (Node::Capability { interface }, Node::Capability { interface: read }) => {
                if interface == read { Ok(()) } else { Err(Nowhere(at.to_string())) }
            }
            (Node::List(item), Node::List(taken)) => self.member(*item, *taken, &format!("{at}[]")),
            (Node::Dict(item), Node::Dict(taken)) => self.member(*item, *taken, &format!("{at}.*")),
            (Node::Struct { fields, open, .. }, Node::Struct { fields: read, former, open: takes_more }) => {
                let mut answered = BTreeSet::new();
                for (key, slot) in fields {
                    let place = format!("{at}.{key}");
                    let always = slot.presence == Presence::Required;
                    let Some(name) = read.contains_key(key).then_some(key).or_else(|| former.get(key)) else {
                        match (*takes_more, always) {
                            (true, _) => {}
                            (false, true) => return Err(Nowhere(place)),
                            (false, false) => {
                                self.partial.insert(place);
                            }
                        }
                        continue;
                    };
                    if !answered.insert(name) {
                        return Err(Nowhere(place));
                    }
                    let taken = &read[name];
                    match self.pair(slot.node, taken.node, &format!("{at}.{name}")) {
                        Ok(()) => {}
                        Err(nowhere) if always => return Err(nowhere),
                        Err(nowhere) => {
                            self.partial.insert(nowhere.0);
                        }
                    }
                    if !always && taken.presence == Presence::Required {
                        self.partial.insert(format!("{at}.{name}"));
                    }
                }
                if let Some((name, _)) = read.iter().find(|(name, taken)| taken.presence == Presence::Required && !answered.contains(name)) {
                    return Err(Nowhere(format!("{at}.{name}")));
                }
                if *open && !*takes_more {
                    self.partial.insert(at.to_string());
                }
                Ok(())
            }
            (Node::Enum { variants, spelling, open, .. }, Node::Enum { variants: read, former, spelling: spelled, open: takes_more, .. }) => {
                if spelling != spelled {
                    return Err(Nowhere(at.to_string()));
                }
                let (mut answered, mut crossing) = (BTreeSet::new(), false);
                for (key, payload) in variants {
                    let place = format!("{at}.{key}");
                    let Some(name) = read.contains_key(key).then_some(key).or_else(|| former.get(key)) else {
                        if *takes_more {
                            crossing = true;
                        } else {
                            self.partial.insert(place);
                        }
                        continue;
                    };
                    if !answered.insert(name) {
                        return Err(Nowhere(place));
                    }
                    let fits = match (payload, &read[name]) {
                        (None, None) => true,
                        (Some(payload), Some(taken)) => match self.pair(*payload, *taken, &format!("{at}.{name}")) {
                            Ok(()) => true,
                            Err(nowhere) => {
                                self.partial.insert(nowhere.0);
                                false
                            }
                        },
                        _ => {
                            self.partial.insert(place);
                            false
                        }
                    };
                    crossing |= fits;
                }
                if !(crossing || *open && *takes_more) {
                    return Err(Nowhere(at.to_string()));
                }
                if *open && !*takes_more {
                    self.partial.insert(at.to_string());
                }
                Ok(())
            }
            _ => Err(Nowhere(at.to_string())),
        }
    }

    /// Compare what a list or a dictionary holds: members that cannot fit
    /// leave the empty one, which still crosses.
    fn member(&mut self, w: usize, r: usize, at: &str) -> Result<(), Nowhere> {
        if let Err(nowhere) = self.pair(w, r, at) {
            self.partial.insert(nowhere.0);
        }
        Ok(())
    }
}

#[cfg(test)]
mod resolving {
    use super::*;
    use serde_json::json;

    /// The verdict of `writer` written as an argument against `reader` read as one.
    fn verdict(writer: serde_json::Value, reader: serde_json::Value) -> Verdict {
        verdict_as(writer, Use::Argument, reader, Use::Argument)
    }

    fn verdict_as(writer: serde_json::Value, wrote: Use, reader: serde_json::Value, reads: Use) -> Verdict {
        let compile = |spelling: serde_json::Value, use_| {
            Shaped::read(&Datum::from_json(&spelling)).expect("a shape").compile(use_).expect("compiles")
        };
        Verdict::resolve(&compile(writer, wrote), &compile(reader, reads))
    }

    fn partial(places: &[&str]) -> Verdict {
        Verdict::Partial(places.iter().map(|place| place.to_string()).collect())
    }

    fn disjoint(place: &str) -> Verdict {
        Verdict::Disjoint(place.to_string())
    }

    fn record(fields: serde_json::Value) -> serde_json::Value {
        json!({ "kind": "struct", "fields": fields })
    }

    #[test]
    fn kinds_and_annotations_agree_or_nothing_fits() {
        assert_eq!(verdict(json!({ "kind": "int" }), json!({ "kind": "int" })), Verdict::Total);
        assert_eq!(verdict(json!({ "kind": "int" }), json!({ "kind": "float" })), disjoint("$"), "nothing converts");
        assert_eq!(verdict(json!({ "kind": "text" }), json!({ "kind": "bytes" })), disjoint("$"));
        assert_eq!(verdict(json!({ "kind": "int", "unit": "ms" }), json!({ "kind": "int", "unit": "s" })), disjoint("$"));
        assert_eq!(verdict(json!({ "kind": "int", "unit": "ms" }), json!({ "kind": "int" })), disjoint("$"), "a unit against none");
        assert_eq!(verdict(json!({ "kind": "text", "format": "date" }), json!({ "kind": "text", "format": "uri" })), disjoint("$"));
        assert_eq!(verdict(json!({ "kind": "text" }), json!({ "kind": "any" })), Verdict::Total);
    }

    #[test]
    fn integer_bounds_compare_as_sets() {
        let int = |min: i64, max: i64| json!({ "kind": "int", "min": min, "max": max });
        assert_eq!(verdict(int(2, 5), int(1, 8)), Verdict::Total, "contained");
        assert_eq!(verdict(int(1, 16), int(1, 8)), partial(&["$"]), "overlapping");
        assert_eq!(verdict(int(9, 16), int(1, 8)), disjoint("$"), "apart");
        assert_eq!(verdict(json!({ "kind": "int" }), int(1, 8)), partial(&["$"]), "unbounded against bounded");
        assert_eq!(verdict(int(1, 8), json!({ "kind": "int" })), Verdict::Total);
    }

    #[test]
    fn a_writer_that_may_send_more_than_the_reader_takes_is_partial() {
        let text = json!({ "kind": "text" });
        assert_eq!(verdict(json!({ "kind": "any" }), text.clone()), partial(&["$"]));
        assert_eq!(verdict(json!({ "kind": "maybe", "of": text }), text.clone()), partial(&["$"]));
        assert_eq!(verdict(text.clone(), json!({ "kind": "maybe", "of": text })), Verdict::Total);
        assert_eq!(verdict(json!({ "kind": "any" }), json!({ "kind": "maybe", "of": { "kind": "any" } })), Verdict::Total,
            "a reader that takes null or anything takes anything");
        assert_eq!(verdict(json!({ "kind": "any" }), json!({ "kind": "maybe", "of": text })), partial(&["$"]));
        assert_eq!(verdict(json!({ "kind": "maybe", "of": { "kind": "int" } }), text.clone()), disjoint("$"), "neither null nor an integer is text");
        assert_eq!(verdict(json!({ "kind": "list", "of": { "kind": "int" } }), json!({ "kind": "list", "of": text })), partial(&["$[]"]),
            "the empty list still crosses");
    }

    #[test]
    fn fields_are_required_left_out_or_unknown() {
        let (text, int) = (json!({ "shape": { "kind": "text" } }), json!({ "shape": { "kind": "int" } }));
        let optional = json!({ "shape": { "kind": "int" }, "presence": "optional" });
        let defaulted = json!({ "shape": { "kind": "int" }, "presence": "default", "default": 1 });
        let reads = record(json!({ "prompt": text, "n": int }));
        assert_eq!(verdict(record(json!({ "prompt": text, "n": int })), reads.clone()), Verdict::Total);
        assert_eq!(verdict(record(json!({ "prompt": text })), reads.clone()), disjoint("$.n"), "required and never provided");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": optional })), reads.clone()), partial(&["$.n"]), "the writer may leave it out");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": defaulted })), reads.clone()), partial(&["$.n"]), "a default is the writer's own");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": int, "seed": optional })), reads.clone()), partial(&["$.seed"]),
            "a closed reader lacks a field the writer may send");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": int, "seed": int })), reads.clone()), disjoint("$.seed"),
            "and one it always sends");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": text })), reads.clone()), disjoint("$.n"), "always sent, never fitting");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": int, "seed": int })),
            json!({ "kind": "struct", "open": true, "fields": { "prompt": text, "n": int } })), Verdict::Total, "an open reader takes more");
        assert_eq!(verdict_as(reads.clone(), Use::Answer, reads.clone(), Use::Argument), partial(&["$"]),
            "an open writer may carry a field a closed reader refuses");
        assert_eq!(verdict(record(json!({ "prompt": text, "n": int })), record(json!({ "prompt": text, "n": optional }))), Verdict::Total);
    }

    #[test]
    fn a_readers_former_key_answers_for_a_writers_old_one() {
        let text = json!({ "shape": { "kind": "text" } });
        let renamed = record(json!({ "title": { "shape": { "kind": "text" }, "was": ["name"] } }));
        assert_eq!(verdict(record(json!({ "name": text })), renamed.clone()), Verdict::Total);
        assert_eq!(verdict(record(json!({ "title": text })), renamed.clone()), Verdict::Total);
        assert_eq!(verdict(record(json!({ "title": text, "name": text })), renamed), disjoint("$.title"),
            "a writer naming both a key and its former key");
    }

    #[test]
    fn variants_cross_are_refused_or_none_can() {
        let named = |names: &[&str]| json!({ "kind": "enum", "spelling": "text",
            "variants": names.iter().map(|name| (name.to_string(), json!({}))).collect::<serde_json::Map<_, _>>() });
        assert_eq!(verdict(named(&["on", "off"]), named(&["on", "off", "auto"])), Verdict::Total);
        assert_eq!(verdict(named(&["on", "off", "auto"]), named(&["on", "off"])), partial(&["$.auto"]));
        assert_eq!(verdict(named(&["hot"]), named(&["on", "off"])), disjoint("$"), "no variant in common");
        let keyed = json!({ "kind": "enum", "spelling": "keyed", "variants": { "on": {} } });
        assert_eq!(verdict(named(&["on"]), keyed), disjoint("$"), "a different spelling");
    }

    #[test]
    fn a_shape_that_contains_itself_resolves_against_itself() {
        let tree = json!({ "kind": "use", "def": "node", "defs": { "node": { "kind": "struct", "fields": {
            "name": { "shape": { "kind": "text" } },
            "children": { "shape": { "kind": "list", "of": { "kind": "use", "def": "node" } } } } } } });
        assert_eq!(verdict(tree.clone(), tree), Verdict::Total);
    }
}
```

## The least shape covering two

Where one shape must cover several writers, it is their `join`: the least
shape every value of either fits (`x0k:architecture/value-shapes` §3). Two
journals written under `{"name": text}` and `{"name": text, "size": int}`
are read together under `{"name": text, "size": int, optional}`: `name`
stays required because both require it, and `size` becomes optional
because one never wrote it.

The rules:

- Fields and variants are unioned. A field is required only if both
  require it; one that only one side names is optional. A default is kept,
  and two different defaults for one field are a conflict.
- Either side open makes the result open.
- Integer bounds union to the interval covering both.
- Former keys union.
- Null joined with a shape is a maybe of it, and a maybe joined with a
  shape is a maybe of their join.
- Everything else must agree: kinds, units, formats, reference formats,
  capability interfaces, enum spellings, and whether a variant carries a
  payload. Where they do not, the join fails and names the place. A shape
  widens to `any` only where an author wrote `any` on both sides: joining
  `any` with an integer is a conflict, not `any`.

**What must hold.** `join` is commutative, associative and idempotent, a
failure counting as a result: joining in any order and any grouping gives
the same shape or fails alike, so the shape built never depends on the
order its inputs arrived in. That is why `any` does not absorb: if it did,
`int`, `text`, `any` would fail joined left to right and give `any` joined
right to left. And a join covers its inputs: each resolves Total against
it.

Both shapes are compiled for the same use, and the join is a compiled
shape, spelled by its canonical form.

<a name="chunk-shape-join"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-join`</sub>

```rust {#shape-join}
/// Why two shapes have no join, and where.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct JoinConflict {
    pub at: String,
    pub why: String,
}

impl fmt::Display for JoinConflict {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}: {}", self.at, self.why)
    }
}

impl std::error::Error for JoinConflict {}

impl Compiled {
    /// The least shape every value of this one or of `other` fits, both
    /// compiled for one use; or where they conflict.
    pub fn join(&self, other: &Compiled) -> Result<Compiled, JoinConflict> {
        let mut joining = Joining { left: self, right: other, nodes: Vec::new(), made: BTreeMap::new(), entries: BTreeSet::new() };
        let root = joining.node(Some(self.root), Some(other.root), "$")?;
        Ok(Compiled { nodes: joining.nodes, root, entries: joining.entries })
    }
}

struct Joining<'s> {
    left: &'s Compiled,
    right: &'s Compiled,
    nodes: Vec<Node>,
    /// The node each pair, or each node of one side alone, joined to.
    made: BTreeMap<(Option<usize>, Option<usize>), usize>,
    entries: BTreeSet<usize>,
}

/// The presence of a field both sides name, or `None` where their
/// defaults differ.
fn presence_of_both(a: &Presence, b: &Presence) -> Option<Presence> {
    match (a, b) {
        (Presence::Default(mine), Presence::Default(theirs)) => (mine == theirs).then(|| a.clone()),
        (Presence::Default(_), _) => Some(a.clone()),
        (_, Presence::Default(_)) => Some(b.clone()),
        (Presence::Required, Presence::Required) => Some(Presence::Required),
        _ => Some(Presence::Optional),
    }
}

/// The former keys of both, sorted and once each.
fn was_of_both(a: &[Key], b: &[Key]) -> Vec<Key> {
    a.iter().chain(b).cloned().collect::<BTreeSet<_>>().into_iter().collect()
}

impl Joining<'_> {
    /// The node `a` of the left and `b` of the right join to, or the copy
    /// of the one that is given alone.
    fn node(&mut self, a: Option<usize>, b: Option<usize>, at: &str) -> Result<usize, JoinConflict> {
        if let Some(made) = self.made.get(&(a, b)) {
            return Ok(*made);
        }
        let index = self.nodes.len();
        self.nodes.push(Node::Pending);
        self.made.insert((a, b), index);
        let (left, right) = (self.left, self.right);
        if a.is_some_and(|a| left.entries.contains(&a)) || b.is_some_and(|b| right.entries.contains(&b)) {
            self.entries.insert(index);
        }
        let joined = match (a.map(|a| &left.nodes[a]), b.map(|b| &right.nodes[b])) {
            (Some(node), None) => self.alone(node, true, at)?,
            (None, Some(node)) => self.alone(node, false, at)?,
            (Some(mine), Some(theirs)) => self.both(mine, theirs, a, b, at)?,
            (None, None) => Node::Pending,
        };
        self.nodes[index] = joined;
        Ok(index)
    }

    /// A copy of `node`, which only the left side (or only the right) has.
    fn alone(&mut self, node: &Node, of_left: bool, at: &str) -> Result<Node, JoinConflict> {
        let child = |joining: &mut Self, child: usize| {
            if of_left { joining.node(Some(child), None, at) } else { joining.node(None, Some(child), at) }
        };
        Ok(match node {
            Node::List(item) => Node::List(child(self, *item)?),
            Node::Dict(item) => Node::Dict(child(self, *item)?),
            Node::Maybe(inner) => Node::Maybe(child(self, *inner)?),
            Node::Struct { fields, former, open } => {
                let fields = fields.iter().map(|(key, slot)| {
                    Ok((key.clone(), Slot { node: child(self, slot.node)?, presence: slot.presence.clone(), was: slot.was.clone() }))
                }).collect::<Result<_, JoinConflict>>()?;
                Node::Struct { fields, former: former.clone(), open: *open }
            }
            Node::Enum { variants, was, former, spelling, open } => {
                let variants = variants.iter().map(|(key, payload)| {
                    Ok((key.clone(), payload.map(|payload| child(self, payload)).transpose()?))
                }).collect::<Result<_, JoinConflict>>()?;
                Node::Enum { variants, was: was.clone(), former: former.clone(), spelling: spelling.clone(), open: *open }
            }
            leaf => leaf.clone(),
        })
    }

    /// The join of `mine` and `theirs`, the nodes `a` and `b`.
    fn both(&mut self, mine: &Node, theirs: &Node, a: Option<usize>, b: Option<usize>, at: &str) -> Result<Node, JoinConflict> {
        let conflict = |why: String| JoinConflict { at: at.to_string(), why };
        let agreeing = |what: &str, mine: &Option<String>, theirs: &Option<String>| {
            if mine == theirs { Ok(mine.clone()) } else { Err(conflict(format!("its {what} is {mine:?} on one side and {theirs:?} on the other"))) }
        };
        Ok(match (mine, theirs) {
            (Node::Maybe(inner), Node::Maybe(other)) => Node::Maybe(self.node(Some(*inner), Some(*other), at)?),
            (Node::Maybe(inner), Node::Null) => Node::Maybe(self.node(Some(*inner), None, at)?),
            (Node::Null, Node::Maybe(other)) => Node::Maybe(self.node(None, Some(*other), at)?),
            (Node::Maybe(inner), _) => Node::Maybe(self.node(Some(*inner), b, at)?),
            (_, Node::Maybe(other)) => Node::Maybe(self.node(a, Some(*other), at)?),
            (Node::Null, Node::Null) => Node::Null,
            (Node::Null, _) => Node::Maybe(self.node(None, b, at)?),
            (_, Node::Null) => Node::Maybe(self.node(a, None, at)?),
            (Node::Bool, Node::Bool) => Node::Bool,
            (Node::Any, Node::Any) => Node::Any,
            (Node::Int { min, max, unit }, Node::Int { min: low, max: high, unit: other }) => {
                let outer = |mine: &Option<Integer>, theirs: &Option<Integer>, keep: Ordering| match (mine, theirs) {
                    (Some(mine), Some(theirs)) => Some(if numeric(mine, theirs) == keep { mine.clone() } else { theirs.clone() }),
                    _ => None,
                };
                Node::Int { min: outer(min, low, Ordering::Less), max: outer(max, high, Ordering::Greater), unit: agreeing("unit", unit, other)? }
            }
            (Node::Float { unit }, Node::Float { unit: other }) => Node::Float { unit: agreeing("unit", unit, other)? },
            (Node::Text { format }, Node::Text { format: other }) => Node::Text { format: agreeing("format", format, other)? },
            (Node::Bytes { format }, Node::Bytes { format: other }) => Node::Bytes { format: agreeing("format", format, other)? },
            (Node::Value { format }, Node::Value { format: other }) if format == other => Node::Value { format: format.clone() },
            (Node::Capability { interface }, Node::Capability { interface: other }) if interface == other => {
                Node::Capability { interface: interface.clone() }
            }
            (Node::List(item), Node::List(other)) => Node::List(self.node(Some(*item), Some(*other), &format!("{at}[]"))?),
            (Node::Dict(item), Node::Dict(other)) => Node::Dict(self.node(Some(*item), Some(*other), &format!("{at}.*"))?),
            (Node::Struct { fields, open, .. }, Node::Struct { fields: others, open: other_open, .. }) => {
                let mut joined = BTreeMap::new();
                for key in fields.keys().chain(others.keys()).collect::<BTreeSet<_>>() {
                    let place = format!("{at}.{key}");
                    let slot = match (fields.get(key), others.get(key)) {
                        (Some(mine), Some(theirs)) => Slot {
                            node: self.node(Some(mine.node), Some(theirs.node), &place)?,
                            presence: presence_of_both(&mine.presence, &theirs.presence)
                                .ok_or_else(|| JoinConflict { at: place.clone(), why: "its default differs between the two".into() })?,
                            was: was_of_both(&mine.was, &theirs.was),
                        },
                        (one, other) => {
                            let (only, of_left) = match (one, other) {
                                (Some(only), _) => (only, true),
                                (_, Some(only)) => (only, false),
                                (None, None) => continue,
                            };
                            let node = if of_left { self.node(Some(only.node), None, &place)? } else { self.node(None, Some(only.node), &place)? };
                            let presence = match &only.presence {
                                Presence::Required => Presence::Optional,
                                kept => kept.clone(),
                            };
                            Slot { node, presence, was: only.was.clone() }
                        }
                    };
                    joined.insert(key.clone(), slot);
                }
                let former = formers(joined.iter().map(|(key, slot)| (key, &slot.was)), at)
                    .map_err(|fault| JoinConflict { at: fault.at, why: fault.why })?;
                Node::Struct { fields: joined, former, open: *open || *other_open }
            }
            (Node::Enum { variants, was, spelling, open, .. }, Node::Enum { variants: others, was: other_was, spelling: other_spelling, open: other_open, .. }) => {
                if spelling != other_spelling {
                    return Err(conflict("its variants are spelled differently on the two sides".into()));
                }
                let (mut joined, mut joined_was) = (BTreeMap::new(), BTreeMap::new());
                let none = Vec::new();
                for key in variants.keys().chain(others.keys()).collect::<BTreeSet<_>>() {
                    let place = format!("{at}.{key}");
                    let payload = match (variants.get(key), others.get(key)) {
                        (Some(Some(mine)), Some(Some(theirs))) => Some(self.node(Some(*mine), Some(*theirs), &place)?),
                        (Some(None), Some(None)) => None,
                        (Some(_), Some(_)) => return Err(JoinConflict { at: place, why: "it carries a payload on one side only".into() }),
                        (Some(Some(mine)), None) => Some(self.node(Some(*mine), None, &place)?),
                        (None, Some(Some(theirs))) => Some(self.node(None, Some(*theirs), &place)?),
                        _ => None,
                    };
                    joined.insert(key.clone(), payload);
                    joined_was.insert(key.clone(), was_of_both(was.get(key).unwrap_or(&none), other_was.get(key).unwrap_or(&none)));
                }
                let former = formers(joined_was.iter(), at).map_err(|fault| JoinConflict { at: fault.at, why: fault.why })?;
                Node::Enum { variants: joined, was: joined_was, former, spelling: spelling.clone(), open: *open || *other_open }
            }
            _ => return Err(conflict(format!("{} on one side and {} on the other", mine.noun(), theirs.noun()))),
        })
    }
}

#[cfg(test)]
mod joining {
    use super::*;
    use serde_json::json;

    fn compiled_for(spelling: serde_json::Value, use_: Use) -> Compiled {
        Shaped::read(&Datum::from_json(&spelling)).expect("a shape").compile(use_).expect("compiles")
    }

    /// The join's canonical spelling, or the place it conflicts.
    fn joined(a: &Compiled, b: &Compiled) -> Result<Datum, String> {
        a.join(b).map(|joined| joined.canonical()).map_err(|conflict| conflict.at)
    }

    fn family() -> Vec<serde_json::Value> {
        let field = |kind: &str| json!({ "shape": { "kind": kind } });
        let tree = |label: &str| json!({ "kind": "use", "def": label, "defs": { label: { "kind": "struct", "fields": {
            "name": { "shape": { "kind": "text" } },
            "children": { "shape": { "kind": "list", "of": { "kind": "use", "def": label } } } } } } });
        vec![
            json!({ "kind": "null" }),
            json!({ "kind": "any" }),
            json!({ "kind": "text" }),
            json!({ "kind": "int", "min": 1, "max": 8 }),
            json!({ "kind": "int", "min": 4, "max": 16 }),
            json!({ "kind": "int", "unit": "ms" }),
            json!({ "kind": "maybe", "of": { "kind": "text" } }),
            json!({ "kind": "list", "of": { "kind": "int", "min": 0 } }),
            json!({ "kind": "struct", "fields": { "name": field("text") } }),
            json!({ "kind": "struct", "open": true, "fields": { "name": field("text"), "size": field("int") } }),
            json!({ "kind": "struct", "fields": { "name": field("text"),
                "size": { "shape": { "kind": "int" }, "presence": "default", "default": 1 } } }),
            json!({ "kind": "struct", "fields": { "name": field("text"),
                "size": { "shape": { "kind": "int" }, "presence": "default", "default": 2 } } }),
            json!({ "kind": "struct", "fields": { "title": { "shape": { "kind": "text" }, "was": ["label"] } } }),
            json!({ "kind": "enum", "spelling": "text", "variants": { "on": {}, "off": {} } }),
            json!({ "kind": "enum", "spelling": "text", "open": true, "variants": { "on": {}, "auto": {} } }),
            json!({ "kind": "enum", "spelling": "keyed", "variants": { "on": { "payload": { "kind": "int" } } } }),
            tree("node"),
        ]
    }

    #[test]
    fn join_is_commutative_associative_and_idempotent_a_failure_counting_as_a_result() {
        for use_ in [Use::Argument, Use::Answer, Use::Stored] {
            let shapes: Vec<Compiled> = family().into_iter().map(|spelling| compiled_for(spelling, use_)).collect();
            let mut joins = 0;
            for a in &shapes {
                assert_eq!(joined(a, a), Ok(a.canonical()), "idempotent");
                for b in &shapes {
                    assert_eq!(joined(a, b), joined(b, a), "commutative");
                    for c in &shapes {
                        let left = a.join(b).map_err(|conflict| conflict.at).and_then(|ab| joined(&ab, c));
                        let right = b.join(c).map_err(|conflict| conflict.at).and_then(|bc| joined(a, &bc));
                        assert_eq!(left.is_ok(), right.is_ok(), "a grouping fails alone: {left:?} {right:?}");
                        if let (Ok(left), Ok(right)) = (left, right) {
                            assert_eq!(left, right, "associative");
                            joins += 1;
                        }
                    }
                }
            }
            assert!(joins > 100, "{joins} triples joined");
        }
    }

    #[test]
    fn a_join_covers_both_its_inputs() {
        for use_ in [Use::Argument, Use::Answer, Use::Stored] {
            let shapes: Vec<Compiled> = family().into_iter().map(|spelling| compiled_for(spelling, use_)).collect();
            let mut covered = 0;
            for a in &shapes {
                for b in &shapes {
                    let Ok(join) = a.join(b) else { continue };
                    assert_eq!(Verdict::resolve(a, &join), Verdict::Total, "{:?} against {:?}", a.canonical(), join.canonical());
                    assert_eq!(Verdict::resolve(b, &join), Verdict::Total);
                    covered += 1;
                }
            }
            assert!(covered > 40, "{covered} pairs joined");
        }
    }

    #[test]
    fn fields_bounds_and_former_keys_union_and_a_conflict_names_its_place() {
        let argument = |spelling: serde_json::Value| compiled_for(spelling, Use::Argument);
        let field = |kind: &str| json!({ "shape": { "kind": kind } });
        let both = argument(json!({ "kind": "struct", "fields": { "name": field("text") } }))
            .join(&argument(json!({ "kind": "struct", "fields": { "name": field("text"), "size": field("int") } }))).expect("joins");
        assert_eq!(both.canonical(), argument(json!({ "kind": "struct", "fields": { "name": field("text"),
            "size": { "shape": { "kind": "int" }, "presence": "optional" } } })).canonical(),
            "required only where both require it");
        let bounds = argument(json!({ "kind": "int", "min": 1, "max": 8 })).join(&argument(json!({ "kind": "int", "min": 4, "max": 16 })));
        assert_eq!(bounds.expect("joins").canonical(), argument(json!({ "kind": "int", "min": 1, "max": 16 })).canonical());
        let unbounded = argument(json!({ "kind": "int", "min": 1, "max": 8 })).join(&argument(json!({ "kind": "int", "min": 4 })));
        assert_eq!(unbounded.expect("joins").canonical(), argument(json!({ "kind": "int", "min": 1 })).canonical());
        let renamed = argument(json!({ "kind": "struct", "fields": { "title": { "shape": { "kind": "text" }, "was": ["label"] } } }))
            .join(&argument(json!({ "kind": "struct", "fields": { "title": { "shape": { "kind": "text" }, "was": ["name"] } } })));
        assert_eq!(renamed.expect("joins").canonical(), argument(json!({ "kind": "struct", "fields": {
            "title": { "shape": { "kind": "text" }, "was": ["label", "name"] } } })).canonical());
        let nullable = argument(json!({ "kind": "null" })).join(&argument(json!({ "kind": "text" }))).expect("joins");
        assert_eq!(nullable.canonical(), argument(json!({ "kind": "maybe", "of": { "kind": "text" } })).canonical());
        let open = argument(json!({ "kind": "struct", "fields": {} })).join(&argument(json!({ "kind": "struct", "open": true, "fields": {} })));
        assert_eq!(open.expect("joins").canonical(), argument(json!({ "kind": "struct", "open": true, "fields": {} })).canonical());

        let conflict = |a: serde_json::Value, b: serde_json::Value| argument(a).join(&argument(b)).expect_err("conflicts").to_string();
        assert_eq!(conflict(json!({ "kind": "int" }), json!({ "kind": "text" })), "$: an integer on one side and text on the other");
        assert_eq!(conflict(json!({ "kind": "any" }), json!({ "kind": "int" })), "$: anything on one side and an integer on the other",
            "any only where both say any");
        assert!(conflict(json!({ "kind": "int", "unit": "ms" }), json!({ "kind": "int", "unit": "s" })).starts_with("$: its unit is"));
        let defaulted = |default: u64| json!({ "kind": "struct", "fields": {
            "size": { "shape": { "kind": "int" }, "presence": "default", "default": default } } });
        assert_eq!(conflict(defaulted(1), defaulted(2)), "$.size: its default differs between the two");
        assert_eq!(conflict(json!({ "kind": "struct", "fields": { "n": field("int") } }), json!({ "kind": "struct", "fields": { "n": field("text") } })),
            "$.n: an integer on one side and text on the other");
        assert!(conflict(json!({ "kind": "enum", "spelling": "text", "variants": { "on": {} } }),
            json!({ "kind": "enum", "spelling": "keyed", "variants": { "on": {} } })).contains("spelled differently"));
        assert_eq!(conflict(json!({ "kind": "enum", "spelling": "keyed", "variants": { "on": {} } }),
            json!({ "kind": "enum", "spelling": "keyed", "variants": { "on": { "payload": { "kind": "int" } } } })),
            "$.on: it carries a payload on one side only");
    }
}
```

## What a handler declares

An edge says which values each of its operations takes and gives
(`Dispatcher::shape_of`), each as a shape's spelling. An install records
them beside it as evidence (`x0k:implementation/platform/runtime-adapters`,
"install-shape"), and the machine holds crossing values to them.

An edge that writes its answers from a Rust type also says which type: the
spelling that type derives (`derived_answer`). Only `DeclaredShapes::typed`
states it, beside the answer it declares, and each answer the edge writes
through `EffectResult::typed` carries the same spelling. Where that spelling
resolves Total against every reader of the answer, the machine records the
derivation and does not walk an answer that carries it
(`x0k:architecture/value-shapes` §2).

<a name="chunk-shape-declared"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-declared`</sub>

```rust {#shape-declared}
/// The shapes a handler declares for one operation, each as its spelling.
/// One it does not declare is absent, and nothing is held to it.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct DeclaredShapes {
    pub arg: Option<Datum>,
    pub answer: Option<Datum>,
    /// The spelling of the Rust type the handler writes its answers from,
    /// when it writes them from one.
    pub derived_answer: Option<Datum>,
}

impl DeclaredShapes {
    pub fn is_empty(&self) -> bool {
        self.arg.is_none() && self.answer.is_none() && self.derived_answer.is_none()
    }

    /// What an operation that reads an `A` and answers an `R`, each
    /// crossing through the bridge, declares: both spellings, and `R`'s as
    /// the type its answers are written from.
    pub fn typed<A: TypeShape, R: TypeShape>() -> DeclaredShapes {
        DeclaredShapes { arg: Some(A::spelling()), answer: Some(R::spelling()), derived_answer: Some(R::spelling()) }
    }
}
```

## A Rust type's shape

An edge that reads its requests with serde already holds a description of
what it takes: the type. `TypeShape` is that description as a shape's spelling.
`#[derive(Shape)]` writes it from the type and its serde attributes
(`x0k:implementation/platform/shape-derive`), and the impls below are the
leaves and containers serde spells one way every time:
- text for a `String`, and for a path, which serde writes as text;
- `int{min 0}` for an unsigned integer, `int` for a signed one;
- a maybe for an `Option`, a list for a `Vec`, a dict for a map keyed by
  text;
- any for a JSON value or a Datum.

An integer is spelled without a maximum. A Datum's integer has no bound, so
a value a Rust type cannot hold is refused when it is read back, not where
it is checked.

`spell` builds a spelling the way the metaschema reads one ("Its spelling,
under a closed metaschema"). The derive writes calls to it, and a shape
spelled by hand is written with it too, so the two read alike.

A type's shape also says in which order serde must be given a map's keys
for it to read what the bridge reads: the decoded order, a `BTreeMap`'s, in
which `bridge::from_datum` gives them, or any. That is `KEY_ORDER`, and it
is what lets `bridge::from_cbor` read a type straight from canonical bytes,
whose keys stand shortest first
(`x0k:implementation/platform/datum-cbor` § Straight into a type). Serde's
derive assigns a struct's fields by key name, so most types read alike in
any order; three of serde's forms do not, an adjacently tagged enum, a
flattened field and an alias. Only this module and `#[derive(Shape)]` say
any:
- a leaf (text, a path, a flag, a number) and a Datum, which serde reads
  into a `BTreeMap`, say any; a JSON value keeps the decoded order, since
  its map may keep the order its keys came in;
- a box, a reference, an `Option`, a list, a set and a map keyed by text
  say what their element says; a `HashMap` keeps the decoded order, which
  costs nothing and claims nothing about the order it iterates in;
- the derive says any for a type that is not adjacently tagged (it refuses
  flatten and aliases outright) and every part of which says any: each
  field it reads, each variant's payload, and the type it reads through.

Saying any vouches for the type's `Deserialize`, so it is said only where
the reading is known. The derive reads serde's attributes as serde's
derive reads them, so like the spelling it describes a type whose
`Deserialize` is serde's derive; a type that derives `Shape` beside a
hand-written `Deserialize` is spelled, and ordered, by hand instead. A
hand-written `TypeShape` keeps the decoded order by default. Nothing in the
language stops it from saying any, by naming another type's order or the
derive's hidden word, and one that does vouches for a reading nothing
checks; none does. A type that holds itself, or two that hold each other,
cannot be asked for its order: the constant would be its own part, and
rustc refuses the cycle where it is asked.

<a name="chunk-shape-rust"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-rust`</sub>

```rust {#shape-rust}
/// A Rust type's shape: the spelling of the values serde writes for it and
/// reads back. `#[derive(Shape)]` writes one from the type and its serde
/// attributes. (`Shape` itself is the language's value of a shape.)
pub trait TypeShape {
    fn spelling() -> Datum;

    /// The order of a map's keys serde must be given to read this type as
    /// the bridge reads it: the decoded one unless the derive or this
    /// module says any.
    const KEY_ORDER: KeyOrder = KeyOrder::DECODED;
}

/// The order of a map's keys a type is read in: the decoded one, a
/// `BTreeMap`'s, as `bridge::from_datum` gives it, or any. Any vouches for
/// the type's `Deserialize`: only this module and `#[derive(Shape)]`, for a
/// type whose `Deserialize` is serde's derive, say it.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct KeyOrder {
    any: bool,
}

impl KeyOrder {
    /// The keys in the order a decoded `Datum` gives them.
    pub const DECODED: KeyOrder = KeyOrder { any: false };
    const ANY: KeyOrder = KeyOrder { any: true };

    /// Whether the keys may come in any order.
    pub const fn is_any(self) -> bool {
        self.any
    }

    /// The derive's word alone: any order when every one of `parts` says
    /// so. A hand-written impl does not call it; it cannot see what serde's
    /// derive does with the type.
    #[doc(hidden)]
    pub const fn __shape_derive_only(parts: &[KeyOrder]) -> KeyOrder {
        let mut at = 0;
        while at < parts.len() {
            if !parts[at].any {
                return KeyOrder::DECODED;
            }
            at += 1;
        }
        KeyOrder::ANY
    }
}

pub use x0k_datum_derive::Shape;

/// Shape spellings, built as the metaschema reads them.
pub mod spell {
    use std::collections::BTreeMap;

    use crate::Datum;

    fn kind(kind: &str) -> BTreeMap<String, Datum> {
        BTreeMap::from([("kind".to_string(), Datum::Text(kind.into()))])
    }

    fn of(name: &str, of: Datum) -> Datum {
        let mut spelled = kind(name);
        spelled.insert("of".into(), of);
        Datum::Map(spelled)
    }

    pub fn null() -> Datum {
        Datum::Map(kind("null"))
    }

    pub fn text() -> Datum {
        Datum::Map(kind("text"))
    }

    pub fn flag() -> Datum {
        Datum::Map(kind("bool"))
    }

    pub fn any() -> Datum {
        Datum::Map(kind("any"))
    }

    pub fn float() -> Datum {
        Datum::Map(kind("float"))
    }

    /// An integer.
    pub fn int() -> Datum {
        Datum::Map(kind("int"))
    }

    /// An integer that is never negative.
    pub fn count() -> Datum {
        let mut spelled = kind("int");
        spelled.insert("min".into(), Datum::Integer(0u64.into()));
        Datum::Map(spelled)
    }

    pub fn list(element: Datum) -> Datum {
        of("list", element)
    }

    pub fn dict(value: Datum) -> Datum {
        of("dict", value)
    }

    /// A value or null.
    pub fn maybe(value: Datum) -> Datum {
        of("maybe", value)
    }

    /// One field of a struct: its name, its shape, and whether it may be
    /// absent.
    pub struct Field {
        pub name: String,
        pub shape: Datum,
        pub optional: bool,
    }

    /// A struct of `fields`, closed when `closed`: a field it does not name
    /// is refused rather than ignored.
    pub fn record(fields: Vec<Field>, closed: bool) -> Datum {
        let fields = fields.into_iter().map(|field| {
            let mut spelled = BTreeMap::from([("shape".to_string(), field.shape)]);
            if field.optional {
                spelled.insert("presence".into(), Datum::Text("optional".into()));
            }
            (field.name, Datum::Map(spelled))
        }).collect();
        let mut spelled = kind("struct");
        spelled.insert("fields".into(), Datum::Map(fields));
        spelled.insert("open".into(), Datum::Bool(!closed));
        Datum::Map(spelled)
    }

    /// `struct_spelling` with one more field, optional: one a value carries
    /// beside a type's own.
    pub fn with_optional(struct_spelling: Datum, name: &str, shape: Datum) -> Datum {
        let Datum::Map(mut spelled) = struct_spelling else { return struct_spelling };
        if let Some(Datum::Map(fields)) = spelled.get_mut("fields") {
            fields.insert(name.to_string(), Datum::Map(BTreeMap::from([
                ("shape".to_string(), shape),
                ("presence".to_string(), Datum::Text("optional".into())),
            ])));
        }
        Datum::Map(spelled)
    }

    fn enumerated(spelling: &str, tag: Option<&str>, variants: Vec<(String, Option<Datum>)>) -> Datum {
        let variants = variants.into_iter().map(|(name, payload)| {
            let spelled = payload.map(|payload| BTreeMap::from([("payload".to_string(), payload)])).unwrap_or_default();
            (name, Datum::Map(spelled))
        }).collect();
        let mut spelled = kind("enum");
        spelled.insert("spelling".into(), Datum::Text(spelling.into()));
        if let Some(tag) = tag {
            spelled.insert("tag".into(), Datum::Text(tag.into()));
        }
        spelled.insert("variants".into(), Datum::Map(variants));
        Datum::Map(spelled)
    }

    /// An enum spelled `{variant: payload}`, as serde writes an externally
    /// tagged one.
    pub fn keyed(variants: Vec<(String, Option<Datum>)>) -> Datum {
        enumerated("keyed", None, variants)
    }

    /// An enum spelled with its variant's name under `tag`, beside its
    /// fields.
    pub fn inline(tag: &str, variants: Vec<(String, Option<Datum>)>) -> Datum {
        enumerated("inline", Some(tag), variants)
    }

    /// An enum of names only, spelled as text.
    pub fn named(variants: Vec<(String, Option<Datum>)>) -> Datum {
        enumerated("text", None, variants)
    }
}

macro_rules! leaves {
    ($spelled:expr, $order:expr; $($ty:ty),*) => {
        $(impl TypeShape for $ty {
            fn spelling() -> Datum {
                $spelled
            }
            const KEY_ORDER: KeyOrder = $order;
        })*
    };
}

leaves!(spell::text(), KeyOrder::ANY; String, str, std::path::PathBuf, std::path::Path);
leaves!(spell::flag(), KeyOrder::ANY; bool);
leaves!(spell::count(), KeyOrder::ANY; u8, u16, u32, u64, u128, usize);
leaves!(spell::int(), KeyOrder::ANY; i8, i16, i32, i64, i128, isize);
leaves!(spell::float(), KeyOrder::ANY; f32, f64);
leaves!(spell::any(), KeyOrder::ANY; Datum);
leaves!(spell::any(), KeyOrder::DECODED; serde_json::Value);

impl<T: TypeShape + ?Sized> TypeShape for Box<T> {
    fn spelling() -> Datum {
        T::spelling()
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape + ?Sized> TypeShape for &T {
    fn spelling() -> Datum {
        T::spelling()
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape> TypeShape for Option<T> {
    fn spelling() -> Datum {
        spell::maybe(T::spelling())
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape> TypeShape for Vec<T> {
    fn spelling() -> Datum {
        spell::list(T::spelling())
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape> TypeShape for [T] {
    fn spelling() -> Datum {
        spell::list(T::spelling())
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape> TypeShape for BTreeSet<T> {
    fn spelling() -> Datum {
        spell::list(T::spelling())
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape> TypeShape for BTreeMap<String, T> {
    fn spelling() -> Datum {
        spell::dict(T::spelling())
    }
    const KEY_ORDER: KeyOrder = T::KEY_ORDER;
}

impl<T: TypeShape, S> TypeShape for std::collections::HashMap<String, T, S> {
    fn spelling() -> Datum {
        spell::dict(T::spelling())
    }
}
```

A derived shape says what serde reads. These tests derive each form the
derive spells and check the shape against values serde writes and reads,
and against values it refuses, and check which of them say any key order.

<a name="chunk-shape-derive-tests"></a><sub>[`tests/suite/shape_derive.rs`](../../crates/x0k-datum/tests/suite/shape_derive.rs) · `#shape-derive-tests`</sub>

```rust {#shape-derive-tests file="tests/suite/shape_derive.rs"}
//! `#[derive(Shape)]`: each form it spells, held to what serde reads.
use serde::{Deserialize, Serialize};
use serde_json::{json, Value};
use x0k_datum::shape::{Shape, Shaped, TypeShape, Use};
use x0k_datum::Datum;

/// Whether `value` fits `T`'s shape, read for an argument.
fn fits<T: TypeShape>(value: Value) -> bool {
    Shaped::read(&T::spelling()).expect("a shape").compile(Use::Argument).expect("compiles")
        .check(&Datum::from_json(&value)).is_ok()
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
struct Ask {
    query_text: String,
    #[serde(default)]
    limit: u32,
    cursor: Option<String>,
    #[serde(rename = "tags")]
    labels: Vec<String>,
    #[serde(skip)]
    #[allow(dead_code)]
    local: u8,
}

#[derive(Deserialize, Shape)]
struct Loose {
    name: String,
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(rename_all = "lowercase")]
enum Write {
    Append(Ask),
    Retract { id: String },
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
enum Event {
    Opened { by: String },
    ClosedDown,
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
enum Level {
    LowPower,
    High,
}

#[derive(Serialize, Deserialize, Shape)]
struct Wrapped(Vec<i64>);

#[derive(Serialize, Deserialize, Shape)]
#[serde(deny_unknown_fields)]
struct Closed {
    at: u64,
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(tag = "outcome", rename_all = "snake_case")]
enum Outcome {
    Done(Closed),
    Pending { id: String },
}

#[derive(Serialize, Deserialize, Shape)]
#[serde(tag = "kind", content = "hosts", rename_all = "snake_case")]
enum Reach {
    Sealed,
    Allow(Vec<String>),
}

#[derive(Clone, Serialize, Deserialize, Shape)]
#[serde(try_from = "String", into = "String")]
struct Host(String);

impl TryFrom<String> for Host {
    type Error = String;
    fn try_from(name: String) -> Result<Host, String> {
        Ok(Host(name))
    }
}

impl From<Host> for String {
    fn from(host: Host) -> String {
        host.0
    }
}

#[derive(Deserialize, Shape)]
#[serde(deny_unknown_fields)]
struct Parts {
    first: String,
    #[serde(default)]
    second: Option<String>,
}

#[derive(Deserialize, Shape)]
#[serde(from = "Parts")]
struct Whole {
    #[allow(dead_code)]
    joined: String,
}

impl From<Parts> for Whole {
    fn from(parts: Parts) -> Whole {
        Whole { joined: parts.first + &parts.second.unwrap_or_default() }
    }
}

#[test]
fn a_struct_is_what_serde_reads_renamed_optional_and_closed() {
    let ask = json!({"queryText": "hi", "limit": 3, "cursor": null, "tags": ["a"]});
    assert!(fits::<Ask>(ask.clone()) && serde_json::from_value::<Ask>(ask).is_ok());
    let bare = json!({"queryText": "hi", "tags": []});
    assert!(fits::<Ask>(bare.clone()) && serde_json::from_value::<Ask>(bare).is_ok(), "default and Option fields may be absent");
    for refused in [
        json!({"query_text": "hi", "tags": []}),
        json!({"queryText": "hi", "tags": [], "local": 1}),
        json!({"queryText": "hi", "tags": [], "limit": -1}),
        json!({"queryText": "hi"}),
    ] {
        assert!(!fits::<Ask>(refused.clone()), "{refused} is refused");
        assert!(serde_json::from_value::<Ask>(refused.clone()).is_err(), "serde refuses {refused} too");
    }
    let open = json!({"name": "x", "more": 1});
    assert!(fits::<Loose>(open.clone()), "a struct without deny_unknown_fields is open");
    assert!(serde_json::from_value::<Loose>(open).is_ok_and(|loose| loose.name == "x"), "and serde reads it so");
}

#[test]
fn an_enum_is_spelled_as_serde_writes_it() {
    for value in [json!({"append": {"queryText": "q", "tags": []}}), json!({"retract": {"id": "7"}})] {
        assert!(fits::<Write>(value.clone()) && serde_json::from_value::<Write>(value.clone()).is_ok(), "{value}");
    }
    assert!(!fits::<Write>(json!({"apend": {"id": "7"}})), "a keyed enum names its variants");
    for value in [json!({"kind": "opened", "by": "ann"}), json!({"kind": "closed_down"})] {
        assert!(fits::<Event>(value.clone()) && serde_json::from_value::<Event>(value.clone()).is_ok(), "{value}");
    }
    assert!(!fits::<Event>(json!({"kind": "opened"})), "an inline variant's fields are required");
    for value in [json!("LOW_POWER"), json!("HIGH")] {
        assert!(fits::<Level>(value.clone()) && serde_json::from_value::<Level>(value.clone()).is_ok(), "{value}");
    }
    assert!(!fits::<Level>(json!("LowPower")));
    assert!(fits::<Wrapped>(json!([1, -2])) && !fits::<Wrapped>(json!([1.5])), "a newtype is its one value");
    assert_eq!(serde_json::to_value(Level::LowPower).expect("writes"), json!("LOW_POWER"), "the rename is serde's own");
}

#[test]
fn an_inline_newtype_an_adjacent_tag_and_a_read_through_type_are_spelled_as_serde_reads_them() {
    for value in [json!({"outcome": "done", "at": 3}), json!({"outcome": "pending", "id": "c1"})] {
        assert!(fits::<Outcome>(value.clone()) && serde_json::from_value::<Outcome>(value.clone()).is_ok(), "{value}");
    }
    let stray = json!({"outcome": "done", "at": 3, "more": 1});
    assert!(!fits::<Outcome>(stray.clone()) && serde_json::from_value::<Outcome>(stray).is_err(),
        "a newtype variant's struct is the one beside the tag, closed as it is");
    for value in [json!({"kind": "sealed"}), json!({"kind": "allow", "hosts": ["a.example"]})] {
        assert!(fits::<Reach>(value.clone()) && serde_json::from_value::<Reach>(value.clone()).is_ok(), "{value}");
    }
    let flat = json!({"kind": "allow", "a.example": true});
    assert!(!fits::<Reach>(flat.clone()) && serde_json::from_value::<Reach>(flat).is_err(), "the content stands under its field");
    assert!(fits::<Host>(json!("a.example")) && !fits::<Host>(json!({"0": "a"})), "read as the type serde reads it through");
    let parts = json!({"first": "a", "second": "b"});
    assert!(fits::<Whole>(parts.clone()) && serde_json::from_value::<Whole>(parts).is_ok(), "a whole is read as its parts");
    let joined = json!({"joined": "ab"});
    assert!(!fits::<Whole>(joined.clone()) && serde_json::from_value::<Whole>(joined).is_err(),
        "a whole's own fields are not what serde reads");
}

#[derive(Deserialize, Shape)]
struct HoldsReach {
    #[allow(dead_code)]
    reach: Option<Vec<Reach>>,
}

#[derive(Deserialize, Shape)]
struct HoldsJson {
    #[allow(dead_code)]
    value: Value,
}

#[derive(Deserialize, Shape)]
struct HoldsHashMap {
    #[allow(dead_code)]
    counts: std::collections::HashMap<String, u8>,
}

#[derive(Deserialize, Shape)]
struct SkipsReach {
    #[allow(dead_code)]
    name: String,
    #[serde(skip)]
    #[allow(dead_code)]
    reach: Option<Reach>,
}

/// A type spelled by hand.
struct ByHand;

impl TypeShape for ByHand {
    fn spelling() -> Datum {
        x0k_datum::shape::spell::text()
    }
}

/// The derive says a type reads alike in any key order exactly where serde
/// reads it by key name: every form it spells but an adjacently tagged
/// enum, and only when every part it reads says so too. A JSON value, a
/// `HashMap` and a hand-written shape keep the decoded order, and so does
/// whatever holds one; a skipped field is not read, so it does not count.
#[test]
fn the_derive_says_any_key_order_only_where_serde_reads_by_name() {
    let any = [
        ("Ask", Ask::KEY_ORDER), ("Loose", Loose::KEY_ORDER), ("Write", Write::KEY_ORDER), ("Event", Event::KEY_ORDER),
        ("Level", Level::KEY_ORDER), ("Wrapped", Wrapped::KEY_ORDER), ("Closed", Closed::KEY_ORDER),
        ("Outcome", Outcome::KEY_ORDER), ("Host", Host::KEY_ORDER), ("Parts", Parts::KEY_ORDER), ("Whole", Whole::KEY_ORDER),
        ("SkipsReach", SkipsReach::KEY_ORDER), ("Datum", Datum::KEY_ORDER),
    ];
    for (name, order) in any {
        assert!(order.is_any(), "{name} reads alike in any key order");
    }
    let decoded = [
        ("Reach, adjacently tagged", Reach::KEY_ORDER), ("HoldsReach", HoldsReach::KEY_ORDER),
        ("HoldsJson", HoldsJson::KEY_ORDER), ("HoldsHashMap", HoldsHashMap::KEY_ORDER), ("ByHand", ByHand::KEY_ORDER),
    ];
    for (name, order) in decoded {
        assert!(!order.is_any(), "{name} keeps the decoded key order");
    }
}
```

## A Rust value crossing to and from a Datum

A typed edge reads a request into its Rust type and writes its answer from
one. `bridge` carries a value between the two through serde, with no JSON
in between. A Datum's integer has no bound, and JSON's does, so a detour
through JSON would lose an integer past 64 bits.

The bridge follows two rules (`x0k:architecture/value-shapes` §8,
"Fields and variants a reader does not know survive an editor's round
trip"; "the journal holds exactly the bytes sent").

- **It never re-spells a value it is handed.** Reading a value into a type
  leaves the value as it was, so the journal keeps the bytes that crossed.
  - An integer a Rust type cannot hold is refused at its place, never
    wrapped or rounded.
  - A reference, which has no serde form, is refused where it stands.
  - A place is the path of keys and indices from the value's root, a keyed
    variant's name among the keys. Inside an enum serde buffers first (an
    internally tagged, untagged or flattened one) the path stops at the
    enum's own place.
- **An editor keeps what it does not know.** `edit` reads a value into a
  type, applies a change, and writes it back.
  - A field the type does not name is put back where it was.
  - A field the type filled with a default, and the change left alone, is
    left out again, so an absent field stays absent.
  - What the edit cannot keep, it refuses rather than drops: an unknown
    field under one the change removed or reshaped, or a variant the type
    cannot read.

<a name="chunk-shape-bridge"></a><sub>[`src/shape.rs`](../../crates/x0k-datum/src/shape.rs) · `#shape-bridge`</sub>

```rust {#shape-bridge}
/// A Rust value crossing to and from a Datum through serde: `to_datum`,
/// `from_datum`, and `edit`, which keeps what the type does not know.
pub mod bridge {
    use std::collections::BTreeMap;
    use std::fmt;

    use serde::de::{self, DeserializeOwned, Visitor};
    use serde::ser::{self, Serialize};

    use crate::{Datum, Integer};

    /// Why a value did not cross: where, and what failed there.
    #[derive(Clone, Debug, PartialEq, Eq)]
    pub struct Uncrossed {
        /// The keys and indices from the root to the failure, outermost
        /// first, a keyed variant's name among the keys; inside an enum
        /// serde buffers first, the path stops at the enum's place.
        pub at: Vec<String>,
        pub why: String,
    }

    impl Uncrossed {
        fn new(why: impl Into<String>) -> Uncrossed {
            Uncrossed { at: Vec::new(), why: why.into() }
        }

        /// This failure, found under `step`: out of line, so the readers
        /// each type instantiates carry only a call to it.
        #[cold]
        #[inline(never)]
        pub(crate) fn under(mut self, step: impl Into<String>) -> Uncrossed {
            self.at.insert(0, step.into());
            self
        }

        /// A map's value written before any key.
        pub(crate) fn unkeyed() -> Uncrossed {
            Uncrossed::new("a map's value came with no key")
        }
    }

    /// The text a map's key is written as: a text key as it is, an
    /// integer key as its decimal, as JSON writes one; any other key does
    /// not cross.
    pub(crate) fn key_text(key: Datum) -> Result<String, Uncrossed> {
        match key {
            Datum::Text(key) => Ok(key),
            Datum::Integer(key) => Ok(key.as_decimal().to_string()),
            other => Err(Uncrossed::new(format!("a map's key is text or an integer, not {other:?}"))),
        }
    }

    impl fmt::Display for Uncrossed {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            write!(f, "$")?;
            for step in &self.at {
                write!(f, ".{step}")?;
            }
            write!(f, ": {}", self.why)
        }
    }

    impl std::error::Error for Uncrossed {}

    impl ser::Error for Uncrossed {
        fn custom<T: fmt::Display>(why: T) -> Uncrossed {
            Uncrossed::new(why.to_string())
        }
    }

    impl de::Error for Uncrossed {
        fn custom<T: fmt::Display>(why: T) -> Uncrossed {
            Uncrossed::new(why.to_string())
        }
    }

    /// `value` as a Datum.
    pub fn to_datum<T: Serialize + ?Sized>(value: &T) -> Result<Datum, Uncrossed> {
        value.serialize(Writer)
    }

    /// The Rust value `datum` is, read as `T`.
    pub fn from_datum<T: DeserializeOwned>(datum: &Datum) -> Result<T, Uncrossed> {
        T::deserialize(Reader(datum))
    }

    /// The Rust value `datum` is, read as `T`, once it also fits `T`'s
    /// shape compiled for an answer: what a pinned interface's reader runs
    /// (the document tree, the primitive IR). A refusal names its place,
    /// serde's first, then the shape's.
    pub fn from_datum_fitting<T: DeserializeOwned + super::TypeShape>(datum: &Datum) -> Result<T, Uncrossed> {
        let read = from_datum(datum)?;
        super::Shaped::read(&T::spelling())
            .and_then(|shaped| shaped.compile(super::Use::Answer))
            .map_err(|fault| Uncrossed::new(format!("the type's own spelling does not compile: {fault}")))?
            .check(datum)
            .map_err(|misfit| Uncrossed { at: vec![misfit.at], why: misfit.fails })?;
        Ok(read)
    }

    /// Why canonical bytes did not read as a Rust type: they are not one
    /// canonical value, or the value they are did not cross.
    #[derive(Clone, Debug, PartialEq, Eq)]
    pub enum BytesUncrossed {
        Malformed(crate::cbor::Malformed),
        Uncrossed(Uncrossed),
    }

    impl fmt::Display for BytesUncrossed {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            match self {
                BytesUncrossed::Malformed(malformed) => write!(f, "{malformed}"),
                BytesUncrossed::Uncrossed(uncrossed) => write!(f, "{uncrossed}"),
            }
        }
    }

    impl std::error::Error for BytesUncrossed {}

    /// The Rust value canonical `bytes` encode, read as `T`: what
    /// `from_datum` reads from `Datum::from_cbor(bytes)`, its refusal
    /// included. Where `T`'s shape says it reads alike in any key order and
    /// the typed read answers, it is read straight from the bytes
    /// (`x0k:implementation/platform/datum-cbor` § Straight into a type), so
    /// a part `T` keeps typed builds no `Datum`; otherwise by the reference.
    pub fn from_cbor<T: DeserializeOwned + super::TypeShape>(bytes: &[u8]) -> Result<T, BytesUncrossed> {
        if let Some(read) = crate::cbor::read_typed(bytes) {
            return Ok(read);
        }
        let datum = Datum::from_cbor(bytes).map_err(BytesUncrossed::Malformed)?;
        from_datum(&datum).map_err(BytesUncrossed::Uncrossed)
    }

    /// `value` read as `T`, changed by `change`, and written back with
    /// everything `T` does not know kept where it was, and every default
    /// `T` filled that `change` left alone left out again. Refused when
    /// keeping it is not possible.
    pub fn edit<T: Serialize + DeserializeOwned>(value: &Datum, change: impl FnOnce(&mut T)) -> Result<Datum, Uncrossed> {
        let mut typed: T = from_datum(value)?;
        let known = to_datum(&typed)?;
        change(&mut typed);
        let edited = to_datum(&typed)?;
        kept(value, &known, edited)
    }

    /// `edited`, with what `original` holds and `known` (what the type
    /// read of it) lacks put back, and what `known` added and the edit kept
    /// taken out.
    fn kept(original: &Datum, known: &Datum, edited: Datum) -> Result<Datum, Uncrossed> {
        match (original, known, edited) {
            (Datum::Map(original), Datum::Map(known), Datum::Map(mut edited)) => {
                for (name, filled) in known.iter().filter(|(name, _)| !original.contains_key(*name)) {
                    if edited.get(name) == Some(filled) {
                        edited.remove(name);
                    }
                }
                for (name, held) in original {
                    match (known.get(name), edited.remove(name)) {
                        (None, _) => {
                            edited.insert(name.clone(), held.clone());
                        }
                        (Some(read), Some(now)) => {
                            edited.insert(name.clone(), kept(held, read, now).map_err(|refused| refused.under(name.as_str()))?);
                        }
                        (Some(read), None) if unknown_within(held, read) => {
                            return Err(Uncrossed::new("the edit removed it, and it holds what the type does not know")
                                .under(name.as_str()));
                        }
                        (Some(_), None) => {}
                    }
                }
                Ok(Datum::Map(edited))
            }
            (Datum::List(original), Datum::List(known), Datum::List(edited)) if original.len() == known.len() => {
                if edited.len() != original.len() {
                    return match original.iter().zip(known).any(|(held, read)| unknown_within(held, read)) {
                        true => Err(Uncrossed::new("the edit changed this list's length, and its items hold what the type does not know")),
                        false => Ok(Datum::List(edited)),
                    };
                }
                original.iter().zip(known).zip(edited).enumerate()
                    .map(|(at, ((held, read), now))| kept(held, read, now).map_err(|refused| refused.under(at.to_string())))
                    .collect::<Result<Vec<_>, _>>().map(Datum::List)
            }
            (original, known, edited) => match unknown_within(original, known) {
                true => Err(Uncrossed::new("the edit reshaped this value, and it holds what the type does not know")),
                false => Ok(edited),
            },
        }
    }

    /// Whether `original` holds anything `known`, what the type read of it,
    /// lacks.
    fn unknown_within(original: &Datum, known: &Datum) -> bool {
        match (original, known) {
            (Datum::Map(original), Datum::Map(known)) => original.iter().any(|(name, held)| match known.get(name) {
                None => true,
                Some(read) => unknown_within(held, read),
            }),
            (Datum::List(original), Datum::List(known)) => original.len() != known.len()
                || original.iter().zip(known).any(|(held, read)| unknown_within(held, read)),
            (original, known) => original != known,
        }
    }

    /// A name read as a key or a variant's name.
    fn named(name: &str) -> de::value::BorrowedStrDeserializer<'_, Uncrossed> {
        de::value::BorrowedStrDeserializer::new(name)
    }

    fn int(n: impl ToString) -> Datum {
        Datum::Integer(Integer::parse(&n.to_string()).expect("a Rust integer is canonical decimal"))
    }

    /// Writes a Rust value as a Datum.
    struct Writer;

    /// A list being written.
    struct Items {
        items: Vec<Datum>,
        /// The variant it is the payload of, when it is one.
        variant: Option<&'static str>,
    }

    /// A map or struct being written.
    struct Fields {
        fields: BTreeMap<String, Datum>,
        key: Option<String>,
        variant: Option<&'static str>,
    }

    /// `value` under `variant`, as serde writes an externally tagged one.
    fn tagged(variant: Option<&'static str>, value: Datum) -> Datum {
        match variant {
            Some(variant) => Datum::Map(BTreeMap::from([(variant.to_string(), value)])),
            None => value,
        }
    }

    impl ser::Serializer for Writer {
        type Ok = Datum;
        type Error = Uncrossed;
        type SerializeSeq = Items;
        type SerializeTuple = Items;
        type SerializeTupleStruct = Items;
        type SerializeTupleVariant = Items;
        type SerializeMap = Fields;
        type SerializeStruct = Fields;
        type SerializeStructVariant = Fields;

        fn serialize_bool(self, v: bool) -> Result<Datum, Uncrossed> { Ok(Datum::Bool(v)) }
        fn serialize_i8(self, v: i8) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_i16(self, v: i16) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_i32(self, v: i32) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_i64(self, v: i64) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_i128(self, v: i128) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_u8(self, v: u8) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_u16(self, v: u16) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_u32(self, v: u32) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_u64(self, v: u64) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_u128(self, v: u128) -> Result<Datum, Uncrossed> { Ok(int(v)) }
        fn serialize_f32(self, v: f32) -> Result<Datum, Uncrossed> { Ok(Datum::Float(f64::from(v))) }
        fn serialize_f64(self, v: f64) -> Result<Datum, Uncrossed> { Ok(Datum::Float(v)) }
        fn serialize_char(self, v: char) -> Result<Datum, Uncrossed> { Ok(Datum::Text(v.to_string())) }
        fn serialize_str(self, v: &str) -> Result<Datum, Uncrossed> { Ok(Datum::Text(v.to_string())) }
        fn serialize_bytes(self, v: &[u8]) -> Result<Datum, Uncrossed> { Ok(Datum::Bytes(v.to_vec())) }
        fn serialize_none(self) -> Result<Datum, Uncrossed> { Ok(Datum::Null) }
        fn serialize_some<T: Serialize + ?Sized>(self, value: &T) -> Result<Datum, Uncrossed> { value.serialize(self) }
        fn serialize_unit(self) -> Result<Datum, Uncrossed> { Ok(Datum::Null) }
        fn serialize_unit_struct(self, _: &'static str) -> Result<Datum, Uncrossed> { Ok(Datum::Null) }

        fn serialize_unit_variant(self, _: &'static str, _: u32, variant: &'static str) -> Result<Datum, Uncrossed> {
            Ok(Datum::Text(variant.to_string()))
        }

        fn serialize_newtype_struct<T: Serialize + ?Sized>(self, _: &'static str, value: &T) -> Result<Datum, Uncrossed> {
            value.serialize(self)
        }

        fn serialize_newtype_variant<T: Serialize + ?Sized>(self, _: &'static str, _: u32, variant: &'static str, value: &T)
            -> Result<Datum, Uncrossed> {
            Ok(tagged(Some(variant), value.serialize(self)?))
        }

        fn serialize_seq(self, len: Option<usize>) -> Result<Items, Uncrossed> {
            Ok(Items { items: Vec::with_capacity(len.unwrap_or(0)), variant: None })
        }

        fn serialize_tuple(self, len: usize) -> Result<Items, Uncrossed> {
            self.serialize_seq(Some(len))
        }

        fn serialize_tuple_struct(self, _: &'static str, len: usize) -> Result<Items, Uncrossed> {
            self.serialize_seq(Some(len))
        }

        fn serialize_tuple_variant(self, _: &'static str, _: u32, variant: &'static str, len: usize) -> Result<Items, Uncrossed> {
            Ok(Items { items: Vec::with_capacity(len), variant: Some(variant) })
        }

        fn serialize_map(self, _: Option<usize>) -> Result<Fields, Uncrossed> {
            Ok(Fields { fields: BTreeMap::new(), key: None, variant: None })
        }

        fn serialize_struct(self, _: &'static str, _: usize) -> Result<Fields, Uncrossed> {
            self.serialize_map(None)
        }

        fn serialize_struct_variant(self, _: &'static str, _: u32, variant: &'static str, _: usize) -> Result<Fields, Uncrossed> {
            Ok(Fields { fields: BTreeMap::new(), key: None, variant: Some(variant) })
        }
    }

    impl Items {
        fn push<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> {
            let at = self.items.len();
            self.items.push(value.serialize(Writer).map_err(|failed| failed.under(at.to_string()))?);
            Ok(())
        }

        fn done(self) -> Datum {
            tagged(self.variant, Datum::List(self.items))
        }
    }

    impl ser::SerializeSeq for Items {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_element<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl ser::SerializeTuple for Items {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_element<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl ser::SerializeTupleStruct for Items {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_field<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl ser::SerializeTupleVariant for Items {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_field<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl Fields {
        fn put<T: Serialize + ?Sized>(&mut self, name: String, value: &T) -> Result<(), Uncrossed> {
            let written = value.serialize(Writer).map_err(|failed| failed.under(name.as_str()))?;
            self.fields.insert(name, written);
            Ok(())
        }

        fn done(self) -> Datum {
            tagged(self.variant, Datum::Map(self.fields))
        }
    }

    impl ser::SerializeMap for Fields {
        type Ok = Datum;
        type Error = Uncrossed;

        /// A key is text (`key_text`).
        fn serialize_key<T: Serialize + ?Sized>(&mut self, key: &T) -> Result<(), Uncrossed> {
            self.key = Some(key_text(key.serialize(Writer)?)?);
            Ok(())
        }

        fn serialize_value<T: Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> {
            let key = self.key.take().ok_or_else(Uncrossed::unkeyed)?;
            self.put(key, value)
        }

        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl ser::SerializeStruct for Fields {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_field<T: Serialize + ?Sized>(&mut self, name: &'static str, value: &T) -> Result<(), Uncrossed> {
            self.put(name.to_string(), value)
        }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    impl ser::SerializeStructVariant for Fields {
        type Ok = Datum;
        type Error = Uncrossed;
        fn serialize_field<T: Serialize + ?Sized>(&mut self, name: &'static str, value: &T) -> Result<(), Uncrossed> {
            self.put(name.to_string(), value)
        }
        fn end(self) -> Result<Datum, Uncrossed> { Ok(self.done()) }
    }

    /// Reads a Rust value from a Datum it borrows.
    struct Reader<'a>(&'a Datum);

    impl<'de> de::Deserializer<'de> for Reader<'de> {
        type Error = Uncrossed;

        /// Out of line: every field of every struct reads through it, and
        /// one copy per visitor is all the readers need.
        #[inline(never)]
        fn deserialize_any<V: Visitor<'de>>(self, visitor: V) -> Result<V::Value, Uncrossed> {
            match self.0 {
                Datum::Null => visitor.visit_unit(),
                Datum::Bool(b) => visitor.visit_bool(*b),
                Datum::Integer(n) => {
                    if let Some(n) = n.to_u64() {
                        visitor.visit_u64(n)
                    } else if let Some(n) = n.to_i64() {
                        visitor.visit_i64(n)
                    } else if let Ok(n) = n.as_decimal().parse::<u128>() {
                        visitor.visit_u128(n)
                    } else if let Ok(n) = n.as_decimal().parse::<i128>() {
                        visitor.visit_i128(n)
                    } else {
                        Err(Uncrossed::new(format!("the integer {} is past what a Rust integer holds", n.as_decimal())))
                    }
                }
                Datum::Float(n) => visitor.visit_f64(*n),
                Datum::Text(text) => visitor.visit_borrowed_str(text),
                Datum::Bytes(bytes) => visitor.visit_borrowed_bytes(bytes),
                Datum::Reference(_) => Err(Uncrossed::new("a reference has no serde form; it is read as a Datum, not into a Rust type")),
                Datum::List(items) => visitor.visit_seq(ItemsRead { items: items.iter().enumerate() }),
                Datum::Map(fields) => visitor.visit_map(FieldsRead { fields: fields.iter(), value: None }),
            }
        }

        fn deserialize_option<V: Visitor<'de>>(self, visitor: V) -> Result<V::Value, Uncrossed> {
            match self.0 {
                Datum::Null => visitor.visit_none(),
                _ => visitor.visit_some(self),
            }
        }

        fn deserialize_newtype_struct<V: Visitor<'de>>(self, _: &'static str, visitor: V) -> Result<V::Value, Uncrossed> {
            visitor.visit_newtype_struct(self)
        }

        fn deserialize_enum<V: Visitor<'de>>(self, _: &'static str, _: &'static [&'static str], visitor: V)
            -> Result<V::Value, Uncrossed> {
            match self.0 {
                Datum::Text(variant) => visitor.visit_enum(named(variant)),
                Datum::Map(fields) if fields.len() == 1 => {
                    let (variant, payload) = fields.iter().next().expect("one field");
                    visitor.visit_enum(VariantRead { variant, payload })
                }
                other => Err(Uncrossed::new(format!("an enum is a variant's name or a map of one variant, not {other:?}"))),
            }
        }

        /// A struct reads from a map only: a struct's shape is a record,
        /// and the Writer writes one as a map. Anything else, a list of its
        /// fields among it, is refused out of line in serde's words, so the
        /// reader each struct instantiates carries its map form alone.
        fn deserialize_struct<V: Visitor<'de>>(self, _: &'static str, _: &'static [&'static str], visitor: V)
            -> Result<V::Value, Uncrossed> {
            match self.0 {
                Datum::Map(fields) => visitor.visit_map(FieldsRead { fields: fields.iter(), value: None }),
                other => Err(not_read_as(other, &visitor)),
            }
        }

        fn deserialize_ignored_any<V: Visitor<'de>>(self, visitor: V) -> Result<V::Value, Uncrossed> {
            visitor.visit_unit()
        }

        serde::forward_to_deserialize_any! {
            bool i8 i16 i32 i64 i128 u8 u16 u32 u64 u128 f32 f64 char str string bytes byte_buf
            unit unit_struct seq tuple tuple_struct map identifier
        }
    }

    /// Why `datum`, which is no map, is not what `expected` reads: the
    /// words `deserialize_any` gives a visitor that takes no such value.
    #[cold]
    #[inline(never)]
    fn not_read_as(datum: &Datum, expected: &dyn de::Expected) -> Uncrossed {
        let unexpected = match datum {
            Datum::Null => de::Unexpected::Unit,
            Datum::Bool(b) => de::Unexpected::Bool(*b),
            Datum::Integer(n) => match (n.to_u64(), n.to_i64()) {
                (Some(n), _) => de::Unexpected::Unsigned(n),
                (None, Some(n)) => de::Unexpected::Signed(n),
                _ => de::Unexpected::Other("an integer past 64 bits"),
            },
            Datum::Float(n) => de::Unexpected::Float(*n),
            Datum::Text(text) => de::Unexpected::Str(text),
            Datum::Bytes(bytes) => de::Unexpected::Bytes(bytes),
            Datum::Reference(_) => return Uncrossed::new("a reference has no serde form; it is read as a Datum, not into a Rust type"),
            Datum::List(_) => de::Unexpected::Seq,
            Datum::Map(_) => de::Unexpected::Map,
        };
        de::Error::invalid_type(unexpected, expected)
    }

    struct ItemsRead<'a> {
        items: std::iter::Enumerate<std::slice::Iter<'a, Datum>>,
    }

    impl<'de> de::SeqAccess<'de> for ItemsRead<'de> {
        type Error = Uncrossed;

        fn next_element_seed<T: de::DeserializeSeed<'de>>(&mut self, seed: T) -> Result<Option<T::Value>, Uncrossed> {
            match self.items.next() {
                Some((at, item)) => seed.deserialize(Reader(item)).map(Some).map_err(|failed| failed.under(at.to_string())),
                None => Ok(None),
            }
        }
    }

    struct FieldsRead<'a> {
        fields: std::collections::btree_map::Iter<'a, String, Datum>,
        value: Option<(&'a String, &'a Datum)>,
    }

    impl<'de> de::MapAccess<'de> for FieldsRead<'de> {
        type Error = Uncrossed;

        fn next_key_seed<K: de::DeserializeSeed<'de>>(&mut self, seed: K) -> Result<Option<K::Value>, Uncrossed> {
            match self.fields.next() {
                Some((name, value)) => {
                    self.value = Some((name, value));
                    seed.deserialize(named(name)).map(Some)
                }
                None => Ok(None),
            }
        }

        fn next_value_seed<V: de::DeserializeSeed<'de>>(&mut self, seed: V) -> Result<V::Value, Uncrossed> {
            let (name, value) = self.value.take().ok_or_else(|| Uncrossed::new("a value was asked for before its key"))?;
            seed.deserialize(Reader(value)).map_err(|failed| failed.under(name.as_str()))
        }
    }

    /// A keyed variant: its name, and the payload under it. The payload is
    /// read where it stands, under the variant's name, so a refusal inside
    /// it names that key as a refusal inside a map's value names the map's.
    struct VariantRead<'a> {
        variant: &'a String,
        payload: &'a Datum,
    }

    impl<'de> de::EnumAccess<'de> for VariantRead<'de> {
        type Error = Uncrossed;
        type Variant = VariantRead<'de>;

        fn variant_seed<V: de::DeserializeSeed<'de>>(self, seed: V) -> Result<(V::Value, VariantRead<'de>), Uncrossed> {
            let variant = seed.deserialize(named(self.variant))?;
            Ok((variant, self))
        }
    }

    impl<'de> de::VariantAccess<'de> for VariantRead<'de> {
        type Error = Uncrossed;

        fn unit_variant(self) -> Result<(), Uncrossed> {
            match self.payload {
                Datum::Null => Ok(()),
                other => Err(Uncrossed::new(format!("a unit variant carries nothing, not {other:?}")).under(self.variant.as_str())),
            }
        }

        fn newtype_variant_seed<T: de::DeserializeSeed<'de>>(self, seed: T) -> Result<T::Value, Uncrossed> {
            seed.deserialize(Reader(self.payload)).map_err(|failed| failed.under(self.variant.as_str()))
        }

        fn tuple_variant<V: Visitor<'de>>(self, _: usize, visitor: V) -> Result<V::Value, Uncrossed> {
            de::Deserializer::deserialize_any(Reader(self.payload), visitor).map_err(|failed| failed.under(self.variant.as_str()))
        }

        /// A struct variant reads from a map only, as a struct does: the
        /// Writer writes one as a map under its name.
        fn struct_variant<V: Visitor<'de>>(self, _: &'static [&'static str], visitor: V) -> Result<V::Value, Uncrossed> {
            de::Deserializer::deserialize_struct(Reader(self.payload), "", &[], visitor)
                .map_err(|failed| failed.under(self.variant.as_str()))
        }
    }

    /// A Datum inside a Rust type, the open part of a shape (`spell::any`),
    /// crosses as itself: written as the value it is and read back as the
    /// value it was, with no other data model in between. Its serde form is
    /// the bridge's; a reference, which has none, is refused where it
    /// stands, and so is an integer past 128 bits.
    impl Serialize for Datum {
        fn serialize<S: ser::Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            match self {
                Datum::Null => out.serialize_unit(),
                Datum::Bool(b) => out.serialize_bool(*b),
                Datum::Integer(n) => match (n.to_u64(), n.to_i64()) {
                    (Some(n), _) => out.serialize_u64(n),
                    (_, Some(n)) => out.serialize_i64(n),
                    _ => match (n.as_decimal().parse::<u128>(), n.as_decimal().parse::<i128>()) {
                        (Ok(n), _) => out.serialize_u128(n),
                        (_, Ok(n)) => out.serialize_i128(n),
                        _ => Err(ser::Error::custom(format!("the integer {} is past what serde carries", n.as_decimal()))),
                    },
                },
                Datum::Float(x) => out.serialize_f64(*x),
                Datum::Text(text) => out.serialize_str(text),
                Datum::Bytes(bytes) => out.serialize_bytes(bytes),
                Datum::Reference(_) => Err(ser::Error::custom("a reference has no serde form; it is read as a Datum, not into a Rust type")),
                Datum::List(items) => out.collect_seq(items),
                Datum::Map(fields) => out.collect_map(fields),
            }
        }
    }

    impl<'de> de::Deserialize<'de> for Datum {
        fn deserialize<D: de::Deserializer<'de>>(from: D) -> Result<Datum, D::Error> {
            from.deserialize_any(DatumRead)
        }
    }

    /// Reads whatever value a deserializer holds as the Datum it is.
    struct DatumRead;

    impl<'de> Visitor<'de> for DatumRead {
        type Value = Datum;

        fn expecting(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            write!(f, "any value")
        }

        fn visit_unit<E: de::Error>(self) -> Result<Datum, E> { Ok(Datum::Null) }
        fn visit_none<E: de::Error>(self) -> Result<Datum, E> { Ok(Datum::Null) }
        fn visit_some<D: de::Deserializer<'de>>(self, from: D) -> Result<Datum, D::Error> { from.deserialize_any(DatumRead) }
        fn visit_bool<E: de::Error>(self, v: bool) -> Result<Datum, E> { Ok(Datum::Bool(v)) }
        fn visit_u64<E: de::Error>(self, v: u64) -> Result<Datum, E> { Ok(Datum::Integer(v.into())) }
        fn visit_i64<E: de::Error>(self, v: i64) -> Result<Datum, E> { Ok(Datum::Integer(v.into())) }
        fn visit_u128<E: de::Error>(self, v: u128) -> Result<Datum, E> { Ok(int(v)) }
        fn visit_i128<E: de::Error>(self, v: i128) -> Result<Datum, E> { Ok(int(v)) }
        fn visit_f64<E: de::Error>(self, v: f64) -> Result<Datum, E> { Ok(Datum::Float(v)) }
        fn visit_str<E: de::Error>(self, v: &str) -> Result<Datum, E> { Ok(Datum::Text(v.to_string())) }
        fn visit_string<E: de::Error>(self, v: String) -> Result<Datum, E> { Ok(Datum::Text(v)) }
        fn visit_bytes<E: de::Error>(self, v: &[u8]) -> Result<Datum, E> { Ok(Datum::Bytes(v.to_vec())) }
        fn visit_byte_buf<E: de::Error>(self, v: Vec<u8>) -> Result<Datum, E> { Ok(Datum::Bytes(v)) }

        fn visit_seq<A: de::SeqAccess<'de>>(self, mut items: A) -> Result<Datum, A::Error> {
            let mut list = Vec::with_capacity(items.size_hint().unwrap_or(0));
            while let Some(item) = items.next_element()? {
                list.push(item);
            }
            Ok(Datum::List(list))
        }

        fn visit_map<A: de::MapAccess<'de>>(self, mut fields: A) -> Result<Datum, A::Error> {
            let mut map = BTreeMap::new();
            while let Some((name, value)) = fields.next_entry::<String, Datum>()? {
                map.insert(name, value);
            }
            Ok(Datum::Map(map))
        }
    }
}
```

The bridge is held to what it promises: a value crosses and comes back as
it was, an integer outside a type's range is refused where it stands, a
struct and a keyed enum's struct variant read from a map only and refuse
anything else in the words serde gives (a list of their fields too, by
`from_datum` and by `from_cbor` alike), an editor keeps what its type does
not know or refuses the edit, and a Datum held inside a type crosses as
itself. An internally tagged or untagged enum is read by serde from what it
buffers, not through these readers, and is not held to the map-only rule.
A refusal inside a keyed variant's payload names the variant's key on its
path, as a refusal inside a map's value names the map's key; an unknown
variant is refused at the enum's own place.
`from_datum_fitting` reads what fits its type and refuses what does not,
at its place.
`from_cbor` reads every input of the CBOR conformance vectors as the
reference does, refusal included, as open values and as records whose
shapes say any key order; the typed read answers every one of those values
it can hold. The three forms whose reading turns on key order keep the
decoded order and are read by the reference, and an input with two faults
is refused for the one the reference finds first.

<a name="chunk-shape-bridge-tests"></a><sub>[`tests/suite/shape_bridge.rs`](../../crates/x0k-datum/tests/suite/shape_bridge.rs) · `#shape-bridge-tests`</sub>

```rust {#shape-bridge-tests file="tests/suite/shape_bridge.rs"}
//! The bridge between a Rust value and a Datum, held to the round trip,
//! to integers' ranges, and to an editor's keeping what it does not know.
use serde::{Deserialize, Serialize};
use serde_json::json;
use x0k_datum::cbor::read_typed;
use x0k_datum::shape::bridge::{edit, from_cbor, from_datum, from_datum_fitting, to_datum, BytesUncrossed, Uncrossed};
use x0k_datum::shape::{spell, Shape, TypeShape};
use x0k_datum::{Datum, Integer, Reference};

fn datum(value: serde_json::Value) -> Datum {
    Datum::from_json(&value)
}

fn int(decimal: &str) -> Datum {
    Datum::Integer(Integer::parse(decimal).expect("canonical"))
}

#[derive(Deserialize, Shape, Debug, PartialEq)]
struct Count {
    n: u8,
}

#[test]
fn a_fitting_read_reads_what_fits_and_refuses_at_its_place() {
    assert_eq!(from_datum_fitting::<Count>(&datum(json!({"n": 3}))), Ok(Count { n: 3 }));
    let refused = from_datum_fitting::<Count>(&datum(json!({"n": "three"}))).expect_err("a text is no count");
    assert_eq!(refused.at, vec!["n".to_string()]);
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
#[serde(rename_all = "snake_case")]
enum Step {
    Wait,
    Say(String),
    Move { to: u64 },
    Pair(u8, u8),
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct Plan {
    steps: Vec<Step>,
    budget: u64,
    floor: i128,
    note: Option<String>,
}

#[test]
fn a_value_crosses_to_a_datum_and_back_as_it_was() {
    let plan = Plan {
        steps: vec![Step::Wait, Step::Say("hi".into()), Step::Move { to: 3 }, Step::Pair(1, 2)],
        budget: u64::MAX,
        floor: -170_141_183_460_469_231_731_687_303_715_884_105_728,
        note: None,
    };
    let crossed = to_datum(&plan).expect("writes");
    let expected = Datum::Map([
        ("steps".to_string(), Datum::List(vec![
            datum(json!("wait")), datum(json!({"say": "hi"})), datum(json!({"move": {"to": 3}})), datum(json!({"pair": [1, 2]})),
        ])),
        ("budget".to_string(), int("18446744073709551615")),
        ("floor".to_string(), int("-170141183460469231731687303715884105728")),
        ("note".to_string(), Datum::Null),
    ].into_iter().collect());
    assert_eq!(crossed, expected, "an integer past 64 bits crosses whole, as no JSON detour would");
    assert_eq!(from_datum::<Plan>(&crossed).expect("reads"), plan);
}

#[derive(Deserialize, Debug)]
#[allow(dead_code)]
struct Small {
    n: u8,
}

#[test]
fn an_integer_a_type_cannot_hold_is_refused_where_it_stands() {
    let refused: Uncrossed = from_datum::<Small>(&datum(json!({"n": 300}))).expect_err("past a u8");
    assert_eq!(refused.at, ["n"], "{refused}");
    assert!(from_datum::<u64>(&int("-1")).is_err(), "a negative is no u64");
    assert_eq!(from_datum::<u64>(&int("18446744073709551615")).expect("the largest u64"), u64::MAX);
    assert!(from_datum::<i64>(&int("9223372036854775808")).is_err(), "one past i64::MAX is no i64");
    let huge = int("340282366920938463463374607431768211456");
    assert!(from_datum::<u128>(&huge).expect_err("past 128 bits").to_string().contains("past what a Rust integer holds"));
    let referenced = Datum::Map([("n".to_string(), Datum::Reference(Reference::Capability(2)))].into_iter().collect());
    let refused = from_datum::<Small>(&referenced).expect_err("a reference has no serde form");
    assert_eq!(refused.at, ["n"], "{refused}");
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct Task {
    title: String,
    #[serde(default)]
    done: bool,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    inner: Option<Inner>,
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct Inner {
    n: u64,
}

#[test]
fn an_edit_keeps_what_its_type_does_not_know_and_fills_no_default() {
    let held = datum(json!({"title": "a", "inner": {"n": 1, "later": "x"}, "tag": "keep"}));
    let renamed = edit(&held, |task: &mut Task| task.title = "b".into()).expect("edits");
    let expected = datum(json!({"title": "b", "inner": {"n": 1, "later": "x"}, "tag": "keep"}));
    assert_eq!(renamed, expected, "unknown fields kept where they were, and `done`, which the type defaulted, still absent");
    assert_eq!(renamed.to_cbor(), expected.to_cbor(), "byte for byte");
    assert_eq!(edit(&held, |_: &mut Task| {}).expect("edits"), held, "an edit that changes nothing writes the value as it was");

    let finished = edit(&held, |task: &mut Task| task.done = true).expect("edits");
    assert_eq!(finished, datum(json!({"title": "a", "done": true, "inner": {"n": 1, "later": "x"}, "tag": "keep"})),
        "a default the edit set is written");

    let refused = edit(&held, |task: &mut Task| task.inner = None).expect_err("the removed field held what Task does not know");
    assert_eq!(refused.at, ["inner"], "{refused}");
    let plain = datum(json!({"title": "a", "inner": {"n": 1}}));
    assert_eq!(edit(&plain, |task: &mut Task| task.inner = None).expect("edits"), datum(json!({"title": "a"})),
        "a field holding nothing unknown may be removed");
    assert!(edit(&datum(json!({"steps": [{"fly": 1}], "budget": 1, "floor": 0, "note": null})), |_: &mut Plan| {}).is_err(),
        "a variant the type cannot read is refused, not dropped");
}

#[test]
fn a_struct_reads_from_a_map_only_and_refuses_anything_else() {
    #[derive(Debug, PartialEq, Deserialize)]
    struct Pair {
        a: i64,
        b: String,
    }
    let pair = Pair { a: 1, b: "x".to_owned() };
    assert_eq!(from_datum::<Pair>(&datum(json!({"a": 1, "b": "x"}))), Ok(pair), "a struct reads from a map");
    let refused = from_datum::<Pair>(&datum(json!([1, "x"]))).expect_err("a list of its fields in order is no struct");
    assert_eq!(refused.why, "invalid type: sequence, expected struct Pair", "{refused}");
    let listed = datum(json!([2, "y"])).to_cbor();
    assert_eq!(read_typed::<Closed>(&listed), None, "the typed read takes no list for a struct");
    let Err(BytesUncrossed::Uncrossed(refused)) = from_cbor::<Closed>(&listed) else {
        panic!("from_cbor reads a list of a struct's fields as a struct");
    };
    assert_eq!(refused.why, "invalid type: sequence, expected struct Closed", "{refused}");
    let refused = from_datum::<Vec<Pair>>(&datum(json!([{"a": 1, "b": "x"}, "x"]))).expect_err("text is no struct");
    assert_eq!(refused.at, ["1"], "{refused}");
    assert_eq!(refused.why, "invalid type: string \"x\", expected struct Pair", "{refused}");
    let refused = from_datum::<Pair>(&datum(json!(7))).expect_err("a number is no struct");
    assert_eq!(refused.why, "invalid type: integer `7`, expected struct Pair", "{refused}");
}

#[test]
fn a_struct_variant_reads_from_a_map_only_and_refuses_anything_else() {
    assert_eq!(from_datum::<Step>(&datum(json!({"move": {"to": 3}}))), Ok(Step::Move { to: 3 }), "a struct variant reads from a map");
    let refused = from_datum::<Step>(&datum(json!({"move": [3]}))).expect_err("a list of its fields in order is no struct variant");
    assert_eq!(refused.why, "invalid type: sequence, expected struct variant Step::Move", "{refused}");
    let listed = datum(json!({"moves": [], "marks": [{"at": [1.5, -0.5]}], "pace": "slow", "budget": 1, "floor": 0})).to_cbor();
    assert_eq!(read_typed::<Route>(&listed), None, "the typed read takes no list for a struct variant");
    let Err(BytesUncrossed::Uncrossed(refused)) = from_cbor::<Route>(&listed) else {
        panic!("from_cbor reads a list of a struct variant's fields as the variant");
    };
    assert_eq!(refused.why, "invalid type: sequence, expected struct variant Keyed::At", "{refused}");
    let refused = from_datum::<Step>(&datum(json!({"move": "far"}))).expect_err("text is no struct variant");
    assert_eq!(refused.why, "invalid type: string \"far\", expected struct variant Step::Move", "{refused}");
}

#[test]
fn a_refusal_inside_a_keyed_variant_names_the_variant_on_its_path() {
    let plan = |step: serde_json::Value| datum(json!({"steps": ["wait", step], "budget": 1, "floor": 0, "note": null}));
    let cases = [
        ("a text where a struct variant's number stands", json!({"move": {"to": "far"}}), vec!["steps", "1", "move", "to"]),
        ("a list where a struct variant stands", json!({"move": [3]}), vec!["steps", "1", "move"]),
        ("a number where a newtype variant's text stands", json!({"say": 5}), vec!["steps", "1", "say"]),
        ("a text where a tuple variant's number stands", json!({"pair": [1, "x"]}), vec!["steps", "1", "pair", "1"]),
        ("a payload under a unit variant", json!({"wait": 5}), vec!["steps", "1", "wait"]),
    ];
    for (what, step, at) in cases {
        let refused = from_datum::<Plan>(&plan(step)).expect_err(what);
        assert_eq!(refused.at, at, "{what}: {refused}");
    }
    let refused = from_datum::<Plan>(&plan(json!({"run": 1}))).expect_err("a variant Step does not name");
    assert_eq!(refused.at, ["steps", "1"], "an unknown variant is refused at the enum's own place: {refused}");
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct Holder {
    name: String,
    open: Datum,
}

#[test]
fn a_datum_inside_a_type_crosses_as_itself() {
    let open = Datum::Map([
        ("bytes".to_string(), Datum::Bytes(vec![0, 255])),
        ("big".to_string(), int("-170141183460469231731687303715884105728")),
        ("list".to_string(), Datum::List(vec![Datum::Null, Datum::Bool(true), Datum::Float(1.5), Datum::Text("x".into())])),
        ("tag".to_string(), datum(json!({"$int": "7"}))),
    ].into_iter().collect());
    let held = Datum::Map([("name".to_string(), Datum::Text("a".into())), ("open".to_string(), open.clone())].into_iter().collect());
    let read: Holder = from_datum(&held).expect("reads");
    assert_eq!(read.open, open, "the open part is the value it was");
    assert_eq!(to_datum(&read).expect("writes"), held, "and is written back as it was");
    let referenced = Datum::Reference(Reference::Capability(3));
    let refused = to_datum(&Holder { name: "a".into(), open: referenced }).expect_err("a reference has no serde form");
    assert_eq!(refused.at, ["open"], "{refused}");
}

/// What `from_cbor` must equal: the bytes decoded whole, then read.
fn reference<T: serde::de::DeserializeOwned>(bytes: &[u8]) -> Result<T, BytesUncrossed> {
    let datum = Datum::from_cbor(bytes).map_err(BytesUncrossed::Malformed)?;
    from_datum(&datum).map_err(BytesUncrossed::Uncrossed)
}

/// `from_cbor` reads `bytes` as the reference does, refusal included, and
/// the typed read alone, where it answers, answers the same. `Ok(true)`
/// when the typed read answered.
fn reads_as_the_reference<T>(bytes: &[u8]) -> Result<bool, String>
where
    T: serde::de::DeserializeOwned + TypeShape + PartialEq + std::fmt::Debug,
{
    let hex: String = bytes.iter().map(|b| format!("{b:02x}")).collect();
    let wanted = reference::<T>(bytes);
    let read = from_cbor::<T>(bytes);
    if read != wanted {
        return Err(format!("{hex} as {}: from_cbor {read:?}, the reference {wanted:?}", std::any::type_name::<T>()));
    }
    match (read_typed::<T>(bytes), &wanted) {
        (Some(typed), Ok(wanted)) if typed != *wanted => Err(format!("{hex}: the typed read {typed:?}, the reference {wanted:?}")),
        (Some(typed), Err(refused)) => Err(format!("{hex}: the typed read {typed:?} where the reference refuses {refused}")),
        (typed, _) => Ok(typed.is_some()),
    }
}

/// Whether the typed read can hold `value`: no integer past 64 bits and no
/// reference, which canonical bytes hold under a tag or past an `i64`.
fn streamable(value: &Datum) -> bool {
    match value {
        Datum::Integer(n) => n.to_u64().is_some() || n.to_i64().is_some(),
        Datum::Reference(_) => false,
        Datum::List(items) => items.iter().all(streamable),
        Datum::Map(fields) => fields.values().all(streamable),
        _ => true,
    }
}

#[derive(Serialize, Deserialize, Debug, PartialEq, Shape)]
#[serde(tag = "kind", rename_all = "snake_case")]
enum Move {
    Wait,
    Say { text: String },
    Go { to: u64, by: Option<i64> },
}

#[derive(Serialize, Deserialize, Debug, PartialEq, Shape)]
#[serde(rename_all = "snake_case")]
enum Keyed {
    Note(String),
    At { x: f64, y: f64 },
}

#[derive(Serialize, Deserialize, Debug, PartialEq, Shape)]
#[serde(rename_all = "snake_case")]
enum Pace {
    Slow,
    QuickStep,
}

/// A record of every form the derive spells and serde reads by name.
#[derive(Serialize, Deserialize, Debug, PartialEq, Shape)]
#[serde(deny_unknown_fields)]
struct Route {
    moves: Vec<Move>,
    #[serde(default)]
    marks: Vec<Keyed>,
    pace: Pace,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    note: Option<String>,
    #[serde(default)]
    open: std::collections::BTreeMap<String, Vec<Datum>>,
    budget: u64,
    floor: i64,
}

#[derive(Deserialize, Debug, PartialEq, Shape)]
#[serde(deny_unknown_fields)]
struct Closed {
    b: u64,
    aa: String,
    #[serde(default)]
    ccc: Option<Vec<f64>>,
}

/// Each input of the conformance vectors that carries bytes, read as open
/// values and as typed records whose shapes say any key order: from_cbor
/// reads each as the reference does, refusal included, and the typed read
/// answers every value it can hold.
#[test]
fn from_cbor_reads_every_conformance_input_as_the_reference_does() {
    let root = std::path::PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets the manifest directory")).join("vectors");
    let mut inputs: Vec<Vec<u8>> = Vec::new();
    for name in ["cbor-values.json", "cbor-refusals.json"] {
        let file: serde_json::Value = serde_json::from_str(&std::fs::read_to_string(root.join(name)).expect("a vector file")).expect("JSON");
        for vector in file["vectors"].as_array().expect("vectors") {
            let hex = vector["input"]["bytes"].as_str().expect("bytes");
            inputs.push((0..hex.len()).step_by(2).map(|i| u8::from_str_radix(&hex[i..i + 2], 16).expect("hex")).collect());
        }
    }
    let route = Route {
        moves: vec![Move::Wait, Move::Say { text: "hi".into() }, Move::Go { to: 3, by: Some(-2) }, Move::Go { to: 0, by: None }],
        marks: vec![Keyed::Note("n".into()), Keyed::At { x: 1.5, y: -0.0 }],
        pace: Pace::QuickStep,
        note: Some("a".into()),
        open: [("aa".to_string(), vec![Datum::Null, datum(json!({"b": [1, "x"]}))]), ("b".to_string(), vec![])].into_iter().collect(),
        budget: u64::MAX,
        floor: i64::MIN,
    };
    let routed = to_datum(&route).expect("writes").to_cbor();
    inputs.push(routed.clone());
    inputs.push(datum(json!({"moves": [{"kind": "wait"}], "pace": "slow", "budget": 1, "floor": 0, "later": true})).to_cbor());
    inputs.push(datum(json!({"b": 1, "aa": "x", "ccc": [1.5, 2]})).to_cbor());
    inputs.push(datum(json!([2, "y"])).to_cbor());
    inputs.push(datum(json!({"moves": [], "marks": [{"at": [1.5, -0.5]}], "pace": "slow", "budget": 1, "floor": 0})).to_cbor());
    assert!(inputs.len() > 60, "the vectors are read: {}", inputs.len());
    let mut failed = Vec::new();
    let mut answered = 0;
    for bytes in &inputs {
        for checked in [
            reads_as_the_reference::<Datum>(bytes),
            reads_as_the_reference::<Option<Vec<f64>>>(bytes),
            reads_as_the_reference::<std::collections::BTreeMap<String, Datum>>(bytes),
            reads_as_the_reference::<Vec<u64>>(bytes),
            reads_as_the_reference::<String>(bytes),
            reads_as_the_reference::<Route>(bytes),
            reads_as_the_reference::<Closed>(bytes),
        ] {
            match checked {
                Ok(typed) => answered += usize::from(typed),
                Err(differs) => failed.push(differs),
            }
        }
        if let Ok(value) = Datum::from_cbor(bytes) {
            if streamable(&value) != read_typed::<Datum>(bytes).is_some() {
                failed.push(format!("{bytes:02x?}: the typed read answers {}, holding {value:?}", read_typed::<Datum>(bytes).is_some()));
            }
        }
    }
    assert!(failed.is_empty(), "{} reads differ:\n{}", failed.len(), failed.join("\n"));
    assert!(answered >= 30, "the typed read answered {answered} reads");
    assert_eq!(read_typed::<Route>(&routed), Some(route), "the typed read answers for every form");
}

#[derive(Deserialize, Debug, PartialEq, Shape)]
struct Unit;

/// Adjacently tagged with its tag sorting first and written second: serde
/// buffers the content when the content key comes first, and reads it
/// directly when the tag does.
#[derive(Deserialize, Debug, PartialEq, Shape)]
#[serde(tag = "aa", content = "b")]
enum Adjacent {
    V(Unit),
}

#[derive(Deserialize, Debug, PartialEq)]
enum Named {
    #[serde(rename = "b")]
    B(u8),
    #[serde(rename = "aa")]
    Aa(u8),
}

/// A flattened enum takes the first key that names one of its variants.
/// The derive refuses `flatten`, so its shape is spelled by hand.
#[derive(Deserialize, Debug, PartialEq)]
struct Flattened {
    #[serde(flatten)]
    named: Named,
}

impl TypeShape for Flattened {
    fn spelling() -> Datum {
        spell::any()
    }
}

/// Two spellings of one key: a map keeps the one read last. The derive
/// refuses aliases, so the map's shape is spelled by hand.
#[derive(Deserialize, Debug, PartialEq, Eq, PartialOrd, Ord)]
enum Aliased {
    #[serde(rename = "b", alias = "aa")]
    B,
}

#[derive(Deserialize, Debug, PartialEq)]
#[serde(transparent)]
struct AliasedKeys(std::collections::BTreeMap<Aliased, u8>);

impl TypeShape for AliasedKeys {
    fn spelling() -> Datum {
        spell::dict(spell::count())
    }
}

/// The three forms whose reading turns on the order of a map's keys: an
/// adjacently tagged enum whose content the bytes hold first, a flattened
/// enum, and two keys that alias. Their shapes keep the decoded order, so
/// the typed read leaves them alone and from_cbor reads them as the
/// reference does.
#[test]
fn from_cbor_reads_a_type_whose_reading_turns_on_key_order_by_the_reference() {
    let hex = |text: &str| -> Vec<u8> { (0..text.len()).step_by(2).map(|i| u8::from_str_radix(&text[i..i + 2], 16).expect("hex")).collect() };
    let content_first = hex("a26162806261616156");
    let flattened = hex("a261620262616101");
    let aliased = hex("a261620162616102");
    assert!(reference::<Adjacent>(&content_first).is_err(), "the reference reads the tag first and refuses [] as a unit struct");
    assert_eq!(reference::<Flattened>(&flattened).expect("reads"), Flattened { named: Named::Aa(1) }, "the reference meets `aa` first");
    assert_eq!(reference::<AliasedKeys>(&aliased).expect("reads").0[&Aliased::B], 1, "the reference keeps `b`, read last");
    assert!(!Adjacent::KEY_ORDER.is_any() && !Flattened::KEY_ORDER.is_any() && !AliasedKeys::KEY_ORDER.is_any());
    let mut failed = Vec::new();
    for read in [
        reads_as_the_reference::<Adjacent>(&content_first),
        reads_as_the_reference::<Flattened>(&flattened),
        reads_as_the_reference::<AliasedKeys>(&aliased),
    ] {
        match read {
            Ok(true) => failed.push("the typed read answered".to_string()),
            Ok(false) => {}
            Err(differs) => failed.push(differs),
        }
    }
    assert!(failed.is_empty(), "{} reads differ:\n{}", failed.len(), failed.join("\n"));
}

/// An input with more than one fault is refused for the fault the reference
/// finds first: a malformed byte before any shape, and of two shape faults
/// the one under the key a BTreeMap orders first, though the bytes hold the
/// other's key first.
#[test]
fn from_cbor_refuses_a_many_fault_input_for_the_fault_the_reference_finds_first() {
    let mut bad_tail = datum(json!({"b": "not a count", "aa": "x"})).to_cbor();
    bad_tail.extend([0x18, 0x01]);
    let refused = from_cbor::<Closed>(&bad_tail).expect_err("two faults");
    assert_eq!(refused, reference::<Closed>(&bad_tail).expect_err("two faults"));
    assert!(matches!(refused, BytesUncrossed::Malformed(_)), "the byte fault, though the shape fault comes first: {refused}");

    let nested_bad = [0xa2, 0x61, b'b', 0x61, b'x', 0x62, b'a', b'a', 0x18, 0x05];
    assert_eq!(from_cbor::<Closed>(&nested_bad), reference::<Closed>(&nested_bad), "a head longer than its count needs, after a shape fault");
    assert!(matches!(from_cbor::<Closed>(&nested_bad), Err(BytesUncrossed::Malformed(_))));

    let two_shapes = datum(json!({"b": "not a count", "aa": 5})).to_cbor();
    assert_eq!(two_shapes[1..3], [0x61, b'b'], "the bytes hold `b` first, being shorter");
    let BytesUncrossed::Uncrossed(refused) = from_cbor::<Closed>(&two_shapes).expect_err("two shape faults") else {
        panic!("a shape fault");
    };
    assert_eq!(refused.at, ["aa"], "the reference walks `aa` first: {refused}");
    assert_eq!(Err(BytesUncrossed::Uncrossed(refused)), reference::<Closed>(&two_shapes));
}
```
