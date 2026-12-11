# x0k-datum: the data model the boundaries carry

```turtle folio:document
implementation:platform\/datum a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-datum: the one data model every x0k boundary carries (JSON's, with integers of any size, bytes and references), its canonical spelling as deterministic CBOR, and the shape language a reader checks a value against, as one crate with no other x0k crate beneath it, which the host contract, the timeline, UI control and sync share." ;
    x0k:concerns "values", "canonical-encoding", "shapes", "publication" ;
    x0k:cites implementation:platform\/datum-cbor,
        implementation:platform\/value-shapes,
        implementation:platform\/runtime-contract ;
    x0k:constrainedBy architecture:operation-surface,
        architecture:timeline-public-surface,
        architecture:ui-control-channel ;
    x0k:implements architecture:value-shapes ;
    x0k:motivatedBy intent:a214befd-cf83-5386-10bb-14498af346fb,
        intent:6597aba3-de93-1ab7-89dc-b784793e2341 ;
    folio:tangleCrate "crates/x0k-datum" ;
    folio:tangleRoot "src/lib.rs" .
```

Three publications carry the same values: the timeline's record and its
ingest frames, UI control's endpoint frames, and sync's entries. Each
needs the data model, its one canonical spelling in bytes, and the shapes
a reader checks a value against, and none of them needs the host contract
those three were first written in, and every value crossing the surface
host and guest boundary takes the same canonical spelling (intent 6597aba3).
This crate holds exactly those three
and depends on no other x0k crate except the derive that writes a Rust
type's shape. The host contract (`x0k:implementation/platform/runtime-contract`)
re-exports all of it, so every host keeps the names it had.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-datum/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-datum"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The data model x0k's boundaries carry: Datum (JSON's model with integers of any size, bytes and references), its canonical spelling as deterministic CBOR, and the shape language a reader checks a value against."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
serde = { version = "1", default-features = false, features = ["derive", "alloc"] }
# JSON is one face's spelling of a value; bytes in it are base64.
serde_json = "1"
base64 = "0.22"
# A shape's keys are NFC when they are born.
unicode-normalization = "0.1"
# A Rust type derives its shape (`shape::TypeShape`), re-exported beside the trait.
x0k-datum-derive = { path = "../x0k-datum-derive", version = "0.1.0" }

[dev-dependencies]
# The conformance vectors write floats as JSON numbers, which only a
# correctly rounded parser reads back to the same `f64`.
serde_json = { version = "1", features = ["float_roundtrip"] }
```

## The values that cross

A request's argument and an answer's value are a `Datum`: JSON's data
model, with integers of any size, and two leaves JSON lacks. Bytes are
bytes. A reference names an identified value by its content identity and
format (a blob, a PLAN seed), or it names a capability by the handle the
machine gave the cog holding it.

No runtime's own representation crosses. A PLAN host translates its
value tables to and from this, a WASM host its memory. What a receiver
cannot represent it refuses: a PLAN adapter refuses a float or a
negative. Nothing is rounded.

JSON is one face's spelling of a value, and every value has one, so a
JSON face carries any value and gives it back with the same canonical
bytes. Null, booleans, text, lists and maps are themselves; an integer
that fits 64 bits and a finite float are JSON numbers, the float always
written with a fraction or exponent. Every other value is a one-entry
object whose key is a tag:

| Value | JSON |
|---|---|
| an integer past 64 bits | `{"$int": "<decimal>"}` |
| a float that is not finite | `{"$float": "NaN"}`, `"Infinity"` or `"-Infinity"` |
| bytes | `{"$bytes": "<base64>"}`, RFC 4648, padded |
| a value reference | `{"$reference": {"identity": ..., "format": ...}}` |
| a capability | `{"$capability": <handle>}` |
| a map whose JSON would read as one of the above | `{"$map": {<key>: <value>}}` |

The last row is the escape. A map is written inside `$map`, whose own
entries are read as keys, never as tags, exactly when its plain JSON
would read as a tag: one entry, keyed by a tag, holding what that tag
holds. Every other map is written as itself, `$` keys included. So any
JSON that holds no well-formed tag reads to a value that writes back to
the same JSON: a JSON Schema's `{"$ref": ...}` crosses unchanged, and an
identity hashed over a value's JSON is the one it was before tags
existed. The price is that a tag added later changes what a map that
already held it means, so a tag is added only with its vectors.

A reader takes more than a writer writes, and never refuses: every JSON
value is some value. A writer that cannot tell `3` from `3.0`, as
JavaScript cannot, may write `{"$float": 3}`, and one that cannot hold a
large integer exactly may write any integer as `{"$int": ...}`. A tagged
object whose content is not what its tag holds, such as bytes that are not
canonical base64 or a reference with a third field, is the map it spells,
as is a one-entry object whose key is no tag.

An integer is kept as its decimal text, so its size is not this crate's
to bound and no arithmetic library is a dependency of every guest that
only wants a class name.

<a name="chunk-datum-values"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#datum-values`</sub>

```rust {#datum-values}
/// An integer of any size, as canonical decimal text: an optional `-`,
/// then digits with no leading zero; zero is `0`, never `-0`.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Integer(String);

impl Integer {
    /// The integer `decimal` spells, or `None` when it is not canonical.
    pub fn parse(decimal: &str) -> Option<Integer> {
        let digits = decimal.strip_prefix('-').unwrap_or(decimal);
        let canonical = !digits.is_empty()
            && digits.bytes().all(|b| b.is_ascii_digit())
            && (digits == "0" || !digits.starts_with('0'))
            && decimal != "-0";
        canonical.then(|| Integer(decimal.to_string()))
    }

    pub fn as_decimal(&self) -> &str {
        &self.0
    }

    pub fn is_negative(&self) -> bool {
        self.0.starts_with('-')
    }

    /// This integer as a `u64`, when it is one.
    pub fn to_u64(&self) -> Option<u64> {
        self.0.parse().ok()
    }

    /// This integer as an `i64`, when it is one.
    pub fn to_i64(&self) -> Option<i64> {
        self.0.parse().ok()
    }
}

impl From<u64> for Integer {
    fn from(n: u64) -> Integer {
        Integer(n.to_string())
    }
}

impl From<i64> for Integer {
    fn from(n: i64) -> Integer {
        Integer(n.to_string())
    }
}

/// A value named, not carried.
#[derive(Clone, Debug, PartialEq, Eq, Hash)]
pub enum Reference {
    /// An identified value: its content identity and the format that
    /// identity is of (a blob, a PLAN seed).
    Value { identity: String, format: String },
    /// A capability, by the handle the machine gave the cog holding it: an
    /// index into that cog's table of installed handlers, which only the
    /// machine resolves and which means nothing outside the cog.
    Capability(u32),
}

/// A value of the contract's one data model. Two values are equal exactly
/// when their canonical bytes are, and hash alike when they are (`cbor`).
#[derive(Clone, Debug, Default)]
pub enum Datum {
    /// Also what a field left unset holds.
    #[default]
    Null,
    Bool(bool),
    Integer(Integer),
    Float(f64),
    Text(String),
    Bytes(Vec<u8>),
    Reference(Reference),
    List(Vec<Datum>),
    Map(BTreeMap<String, Datum>),
}

/// A value the receiver cannot represent, and why. Never rounded.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Unrepresentable(pub &'static str);

impl fmt::Display for Unrepresentable {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "the receiver cannot represent {}", self.0)
    }
}

impl std::error::Error for Unrepresentable {}

impl Datum {
    /// A map built from string-keyed pairs, in canonical key order.
    pub fn map<K: Into<String>>(entries: impl IntoIterator<Item = (K, Datum)>) -> Datum {
        Datum::Map(entries.into_iter().map(|(name, value)| (name.into(), value)).collect())
    }

    /// The value a JSON value is. Every JSON value is one: a one-entry
    /// object keyed by a tag reads as the value the tag spells when its
    /// content is well formed, and as the map it is otherwise.
    ///
    /// JSON is only the text a model, a tool or a face spells a value in
    /// (`x0k:architecture/servitor-as-cell` §10): read it here once, check
    /// the Datum against its shape (`shape::Compiled::check`), and pass
    /// the Datum on, never the `serde_json::Value`.
    pub fn from_json(json: &serde_json::Value) -> Datum {
        use serde_json::Value;
        match json {
            Value::Null => Datum::Null,
            Value::Bool(b) => Datum::Bool(*b),
            Value::Number(n) => match (n.as_u64(), n.as_i64(), n.as_f64()) {
                (Some(n), _, _) => Datum::Integer(n.into()),
                (_, Some(n), _) => Datum::Integer(n.into()),
                (_, _, Some(n)) => Datum::Float(n),
                // A number serde_json holds as none of the three is one it
                // parsed with arbitrary precision: its text is the integer.
                _ => Integer::parse(&n.to_string()).map_or(Datum::Null, Datum::Integer),
            },
            Value::String(s) => Datum::Text(s.clone()),
            Value::Array(items) => Datum::List(items.iter().map(Datum::from_json).collect()),
            Value::Object(fields) => fields
                .iter()
                .next()
                .filter(|_| fields.len() == 1)
                .and_then(|(tag, content)| tagged_from_json(tag, content))
                .unwrap_or_else(|| map_from_json(fields)),
        }
    }

    /// This value as JSON. Every value has a spelling, so this never
    /// refuses.
    pub fn to_json(&self) -> Result<serde_json::Value, Unrepresentable> {
        use serde_json::Value;
        let tagged = |tag: &str, content: Value| Value::Object([(tag.to_string(), content)].into_iter().collect());
        Ok(match self {
            Datum::Null => Value::Null,
            Datum::Bool(b) => Value::Bool(*b),
            Datum::Integer(n) => match (n.to_u64(), n.to_i64()) {
                (Some(n), _) => Value::from(n),
                (_, Some(n)) => Value::from(n),
                _ => tagged("$int", Value::String(n.as_decimal().to_string())),
            },
            Datum::Float(n) => match serde_json::Number::from_f64(*n) {
                Some(number) => Value::Number(number),
                None => tagged("$float", Value::String(float_word(*n).to_string())),
            },
            Datum::Text(s) => Value::String(s.clone()),
            Datum::Bytes(bytes) => tagged("$bytes", Value::String(BASE64.encode(bytes))),
            Datum::Reference(Reference::Value { identity, format }) => tagged(
                "$reference",
                serde_json::json!({ "identity": identity, "format": format }),
            ),
            Datum::Reference(Reference::Capability(handle)) => tagged("$capability", Value::from(*handle)),
            Datum::List(items) => Value::Array(items.iter().map(Datum::to_json).collect::<Result<_, _>>()?),
            Datum::Map(fields) => {
                let object = Value::Object(
                    fields
                        .iter()
                        .map(|(name, value)| Ok((name.clone(), value.to_json()?)))
                        .collect::<Result<_, Unrepresentable>>()?,
                );
                // Escaped exactly when its JSON would read as a tag.
                let reads_as_tag = match &object {
                    Value::Object(entries) if entries.len() == 1 => {
                        entries.iter().any(|(tag, content)| tagged_from_json(tag, content).is_some())
                    }
                    _ => false,
                };
                if reads_as_tag { tagged("$map", object) } else { object }
            }
        })
    }
}

/// Bytes in JSON: RFC 4648 base64, padded, with no bits set past the bytes,
/// so a run of bytes has one spelling.
const BASE64: base64::engine::GeneralPurpose = base64::engine::general_purpose::STANDARD;

fn float_word(n: f64) -> &'static str {
    if n.is_nan() {
        "NaN"
    } else if n > 0.0 {
        "Infinity"
    } else {
        "-Infinity"
    }
}

fn map_from_json(fields: &serde_json::Map<String, serde_json::Value>) -> Datum {
    Datum::Map(fields.iter().map(|(name, value)| (name.clone(), Datum::from_json(value))).collect())
}

/// The value the tag `tag` spells with `content`, or `None` when `tag` is no
/// tag or `content` is not what it holds.
fn tagged_from_json(tag: &str, content: &serde_json::Value) -> Option<Datum> {
    use serde_json::Value;
    Some(match (tag, content) {
        ("$int", Value::String(decimal)) => Datum::Integer(Integer::parse(decimal)?),
        ("$float", Value::String(word)) => Datum::Float(match word.as_str() {
            "NaN" => f64::NAN,
            "Infinity" => f64::INFINITY,
            "-Infinity" => f64::NEG_INFINITY,
            _ => return None,
        }),
        ("$float", Value::Number(n)) => Datum::Float(n.as_f64()?),
        ("$bytes", Value::String(text)) => Datum::Bytes(BASE64.decode(text).ok()?),
        ("$reference", Value::Object(parts)) if parts.len() == 2 => match (&content["identity"], &content["format"]) {
            (Value::String(identity), Value::String(format)) => {
                Datum::Reference(Reference::Value { identity: identity.clone(), format: format.clone() })
            }
            _ => return None,
        },
        ("$capability", Value::Number(handle)) => {
            Datum::Reference(Reference::Capability(u32::try_from(handle.as_u64()?).ok()?))
        }
        ("$map", Value::Object(fields)) => map_from_json(fields),
        _ => return None,
    })
}
```

A value has one canonical spelling in bytes, which its identity hashes,
a journal stores and a wire carries: deterministic CBOR, written and read
in its own chapter (`x0k:implementation/platform/datum-cbor`). JSON is a
view of a value for people and outside services, not its spelling.

<a name="chunk-datum-cbor-mod"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#datum-cbor-mod`</sub>

```rust {#datum-cbor-mod}
pub mod cbor;

pub mod arena;
```

A value crossing an interface is checked against its reader's shape, a
value of the same data model, in its own chapter
(`x0k:implementation/platform/value-shapes`).

<a name="chunk-datum-shape-mod"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#datum-shape-mod`</sub>

```rust {#datum-shape-mod}
pub mod shape;

/// The name the shape derive writes paths under, so a type of this crate
/// derives its shape as any other crate's does.
extern crate self as x0k_datum;
```

## The conformance vectors

A second implementation of this model, in TypeScript or anything else,
must write the same bytes and refuse the same input, or two machines
disagree on a value's identity. So the claims the two chapters pin are
also data: JSON files in `vectors/` that any implementation reads by
path, in the format of the timeline's and UI control's. Each file holds
the vectors for one check:

| File | Check | What it holds |
|---|---|---|
| `cbor-values.json` | `cbor.decode` | values with their exact canonical bytes |
| `cbor-refusals.json` | `cbor.decode` | input spelled one wrong way, and the byte refused |
| `shape-check.json` | `shape.check` | values a shape takes, and the place one misfits |
| `shape-read.json` | `shape.read` | shapes the language refuses to build, and where |
| `json-values.json` | `json.spell` | values with their JSON spelling, and JSON a reader takes |

A vector's value cannot be plain JSON, which has one number type, no
bytes and no references. So a value is spelled as a tagged JSON tree:
text, lists, `null` and booleans as themselves, and every other kind as
a one-entry object (`{"int": "18446744073709551616"}`, `{"float": 1.5}`,
`{"bytes": "00ff"}`, `{"map": {...}}`). A shape vector spells its shape
and value in the JSON view `Datum::from_json` reads, and gives a value
as its canonical bytes instead when the vector should not depend on that
view's tags. A JSON vector gives a value in the vectors' spelling and its
JSON beside it, or JSON alone and the value a reader takes it for. `vectors/README.md`
states both spellings for an implementer.

A float written as a JSON number reads back to the same `f64` only under a
correctly rounded parser. `serde_json`'s default parser is not one: it reads
`5.960464477539063e-8`, the smallest half-width subnormal, one bit off. So
the test takes `serde_json` with `float_roundtrip`, as a dev-dependency.

The crate's integration tests run as one binary, each file a module of it:
this chapter's binding below, and the value-shapes chapter's tests of the
derive and of the serde bridge. `cargo test -p x0k-datum --test suite
conformance` runs the vectors alone.

<a name="chunk-suite"></a><sub>[`tests/suite/main.rs`](../../crates/x0k-datum/tests/suite/main.rs) · `#suite`</sub>

```rust {#suite file="tests/suite/main.rs"}
//! x0k-datum's integration tests, as one binary: each file a module.
mod conformance;
mod shape_bridge;
mod shape_derive;
```

This test is x0k's binding. Its claims, stated so they can fail:
**every vector holds on this crate, in both directions for a value, and
every file in `vectors/` names a check the binding runs, so a file
nobody runs fails the suite.**

<a name="chunk-conformance"></a><sub>[`tests/suite/conformance.rs`](../../crates/x0k-datum/tests/suite/conformance.rs) · `#conformance` · assembles [conformance-spelling](#chunk-conformance-spelling) · [conformance-checks](#chunk-conformance-checks) · [conformance-json](#chunk-conformance-json) · [conformance-run](#chunk-conformance-run)</sub>

```rust {#conformance file="tests/suite/conformance.rs"}
//! The x0k-datum conformance vectors, run against this crate. See
//! `vectors/README.md` for the format.

use std::path::PathBuf;

use serde_json::{json, Value};
use x0k_datum::cbor::{decode_canonical, encode_canonical};
use x0k_datum::shape::{Compiled, Shaped, Use};
use x0k_datum::{Datum, Integer, Reference};

<<conformance-spelling>>

<<conformance-checks>>

<<conformance-json>>

<<conformance-run>>
```

A value's spelling reads back to exactly one `Datum`. Anything that is
not a value in it fails the vector loudly, so a typo in a file cannot
pass as some other value.

<a name="chunk-conformance-spelling"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#conformance-spelling`</sub>

```rust {#conformance-spelling}
fn hex(bytes: &[u8]) -> String {
    bytes.iter().map(|byte| format!("{byte:02x}")).collect()
}

fn unhex(text: &str) -> Vec<u8> {
    assert!(text.len().is_multiple_of(2), "{text:?} is not hex");
    (0..text.len()).step_by(2).map(|i| u8::from_str_radix(&text[i..i + 2], 16).expect("hex")).collect()
}

/// The value the vectors' spelling `spelled` names.
fn value_of(spelled: &Value) -> Datum {
    let (tag, inner) = match spelled {
        Value::Null => return Datum::Null,
        Value::Bool(b) => return Datum::Bool(*b),
        Value::String(text) => return Datum::Text(text.clone()),
        Value::Array(items) => return Datum::List(items.iter().map(value_of).collect()),
        Value::Object(tagged) if tagged.len() == 1 => tagged.iter().next().expect("one entry"),
        _ => panic!("{spelled} is not a value in the vectors' spelling"),
    };
    match (tag.as_str(), inner) {
        ("int", Value::String(decimal)) => Datum::Integer(Integer::parse(decimal).expect("a canonical decimal")),
        ("float", Value::Number(x)) => Datum::Float(x.as_f64().expect("a float")),
        ("float", Value::String(word)) => Datum::Float(match word.as_str() {
            "NaN" => f64::NAN,
            "Infinity" => f64::INFINITY,
            "-Infinity" => f64::NEG_INFINITY,
            _ => panic!("{word:?} is not a float's word"),
        }),
        ("bytes", Value::String(bytes)) => Datum::Bytes(unhex(bytes)),
        ("map", Value::Object(fields)) => {
            Datum::Map(fields.iter().map(|(key, value)| (key.clone(), value_of(value))).collect())
        }
        ("reference", Value::Object(parts)) => Datum::Reference(Reference::Value {
            identity: parts["identity"].as_str().expect("an identity").to_string(),
            format: parts["format"].as_str().expect("a format").to_string(),
        }),
        ("capability", Value::Number(handle)) => Datum::Reference(Reference::Capability(
            handle.as_u64().and_then(|handle| u32::try_from(handle).ok()).expect("a handle below 2^32"),
        )),
        _ => panic!("{spelled} is not a value in the vectors' spelling"),
    }
}
```

Each check answers in the published words. A value the CBOR check
accepts is held both ways: the bytes decode to the expected value, and
the expected value encodes to the bytes. Equality is the model's own,
by canonical bytes, so the one NaN equals itself and `-0.0` is not `0.0`.

<a name="chunk-conformance-checks"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#conformance-checks`</sub>

```rust {#conformance-checks}
fn cbor_decode(input: &Value, expect: &Value) -> Result<(), String> {
    let bytes = unhex(input["bytes"].as_str().expect("bytes"));
    let refused = match decode_canonical(&bytes) {
        Ok(value) => {
            let Some(spelled) = expect.get("value") else {
                return Err(format!("decodes to {value:?}"));
            };
            let wanted = value_of(spelled);
            if value != wanted {
                return Err(format!("decodes to {value:?}, not {wanted:?}"));
            }
            let written = hex(&encode_canonical(&wanted));
            return if written == hex(&bytes) { Ok(()) } else { Err(format!("the value encodes to {written}")) };
        }
        Err(refused) => refused,
    };
    agrees(expect, &json!({"refused": {"at": refused.at, "why": refused.why}}))
}

fn compiled(input: &Value) -> Result<Compiled, Value> {
    let use_ = match input["use"].as_str().expect("a use") {
        "argument" => Use::Argument,
        "answer" => Use::Answer,
        "stored" => Use::Stored,
        other => panic!("{other:?} is not a use"),
    };
    Shaped::read(&Datum::from_json(&input["shape"]))
        .and_then(|shaped| shaped.compile(use_))
        .map_err(|fault| json!({"refused": {"at": fault.at, "why": fault.why}}))
}

fn shape_check(input: &Value, expect: &Value) -> Result<(), String> {
    let value = match input.get("value_cbor") {
        Some(bytes) => decode_canonical(&unhex(bytes.as_str().expect("hex"))).expect("canonical bytes"),
        None => Datum::from_json(&input["value"]),
    };
    let answer = match compiled(input) {
        Ok(shape) => match shape.check(&value) {
            Ok(()) => json!({"fits": true}),
            Err(misfit) => json!({"misfit": {"at": misfit.at, "fails": misfit.fails}}),
        },
        Err(refused) => refused,
    };
    agrees(expect, &answer)
}

fn shape_read(input: &Value, expect: &Value) -> Result<(), String> {
    let answer = compiled(input).map_or_else(|refused| refused, |_| json!({"compiles": true}));
    agrees(expect, &answer)
}
```

A JSON vector holds a value both ways, or, when it gives only JSON, the
reading alone. Equality is by canonical bytes, so a reader that turns
`-0.0` into `0.0` or bytes into text fails, whatever JSON's own equality
says.

<a name="chunk-conformance-json"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#conformance-json`</sub>

```rust {#conformance-json}
fn json_spell(input: &Value, expect: &Value) -> Result<(), String> {
    let (json, wanted) = match (input.get("value"), input.get("json")) {
        (Some(spelled), None) => {
            let wanted = value_of(spelled);
            let json = expect.get("json").expect("a value vector expects its json");
            let written = wanted.to_json().map_err(|refused| format!("refused: {refused}"))?;
            if &written != json {
                return Err(format!("writes {written}"));
            }
            (json, wanted)
        }
        (None, Some(json)) => (json, value_of(expect.get("value").expect("a json vector expects its value"))),
        _ => panic!("a json vector's input is a value or json"),
    };
    let read = Datum::from_json(json);
    if read.to_cbor() == wanted.to_cbor() { Ok(()) } else { Err(format!("reads back as {read:?}, not {wanted:?}")) }
}
```

An expectation names one outcome, and under it the fields it holds the
answer to. A field of the outcome it leaves out is not compared.

<a name="chunk-conformance-run"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#conformance-run`</sub>

```rust {#conformance-run}
/// Whether `answer` is the outcome `expect` names, with every field it names.
fn agrees(expect: &Value, answer: &Value) -> Result<(), String> {
    let outcome = |value: &Value| value.as_object().filter(|o| o.len() == 1).and_then(|o| o.iter().next().map(|(k, v)| (k.clone(), v.clone())));
    let held = match (outcome(expect), outcome(answer)) {
        (Some((wanted, named)), Some((got, fields))) if wanted == got => match (named.as_object(), fields.as_object()) {
            (Some(named), Some(fields)) => named.iter().all(|(key, value)| fields.get(key) == Some(value)),
            _ => named == fields,
        },
        _ => false,
    };
    if held { Ok(()) } else { Err(format!("answers {answer}")) }
}

#[test]
fn every_vector_holds() {
    let root = std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets the manifest directory");
    let (mut ran, mut failed) = (0, Vec::new());
    for entry in std::fs::read_dir(PathBuf::from(root).join("vectors")).expect("the vectors directory") {
        let path = entry.expect("a directory entry").path();
        if path.extension().is_none_or(|extension| extension != "json") {
            continue;
        }
        let name = path.file_name().expect("a file name").to_string_lossy().into_owned();
        let text = std::fs::read_to_string(&path).expect("a vector file");
        let file: Value = serde_json::from_str(&text).expect("vector JSON");
        let check = match file["check"].as_str().expect("a check") {
            "cbor.decode" => cbor_decode,
            "shape.check" => shape_check,
            "shape.read" => shape_read,
            "json.spell" => json_spell,
            other => panic!("{name}: no binding for check {other}: a file nobody runs fails the suite"),
        };
        for vector in file["vectors"].as_array().expect("vectors") {
            ran += 1;
            if let Err(why) = check(&vector["input"], &vector["expect"]) {
                failed.push(format!("{name}: {}: {why}", vector["name"]));
            }
        }
    }
    assert!(ran > 0, "no vectors ran");
    assert!(failed.is_empty(), "{} of {ran} vectors fail:\n{}", failed.len(), failed.join("\n"));
}

/// The comparison can fail, so a vector cannot hold whatever the code does.
#[test]
fn an_expectation_holds_the_outcome_and_the_fields_it_names() {
    let answer = json!({"misfit": {"at": "$.n", "fails": "is above its maximum"}});
    assert!(agrees(&json!({"misfit": {"at": "$.n"}}), &answer).is_ok());
    assert!(agrees(&json!({"misfit": {"at": "$.m"}}), &answer).is_err());
    assert!(agrees(&json!({"fits": true}), &answer).is_err());
    assert!(agrees(&json!({"misfit": {"at": "$.n", "code": "max"}}), &answer).is_err());
}
```

<a name="chunk-datum-module"></a><sub>[`src/lib.rs`](../../crates/x0k-datum/src/lib.rs) · `#datum-module` · assembles [datum-values](#chunk-datum-values) · [datum-cbor-mod](#chunk-datum-cbor-mod) · [datum-shape-mod](#chunk-datum-shape-mod)</sub>

```rust {#datum-module}
//! The data model x0k's boundaries carry: `Datum`, its canonical spelling
//! in bytes (`cbor`) and the shapes a reader checks it against (`shape`).
//!
//! `@generated` from `corpora/x0k/implementation/platform/datum.md`.

use std::collections::BTreeMap;
use std::fmt;

use base64::Engine as _;

<<datum-values>>

<<datum-cbor-mod>>

<<datum-shape-mod>>
```
