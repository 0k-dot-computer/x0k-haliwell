# A Rust type derives its shape

```turtle folio:document
implementation:platform\/shape-derive a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "#[derive(Shape)] writes a Rust type's shape from the type and its serde attributes, so a type an edge already reads with serde declares the values it takes without a second spelling beside it." ;
    x0k:concerns "values", "shapes", "interfaces", "serde" ;
    x0k:cites implementation:platform\/value-shapes ;
    x0k:implements architecture:value-shapes ;
    x0k:motivatedBy intent:75d47c7d-2844-4635-42f7-bab88ad32f80 ;
    folio:tangleCrate "crates/x0k-datum-derive" ;
    folio:tangleRoot "src/lib.rs" .
```

An edge that reads its requests with serde already says which values it
takes: the type, and the serde attributes on it. A shape spelled by hand
beside that type says it a second time, and the two drift apart the first
time someone edits one of them. `#[derive(Shape)]` reads the type and its
serde attributes and writes the shape's spelling, so the type stays the
one place its values are described
(`x0k:implementation/platform/value-shapes`, "A Rust type's shape").

Take `Stated`, a fact a carried cell's fold asks to write:

```rust
#[derive(Deserialize, Shape)]
#[serde(deny_unknown_fields)]
pub struct Stated {
    pub entity: String,
    pub predicate: String,
    pub value: Value,
}
```

Its shape is a closed struct of a required text `entity`, a required text
`predicate` and a required `value` of any shape. That is what serde reads,
and nothing else.

## What it reads, and what it refuses

The derive reads the serde attributes that change which values a type
takes:

- **On a container:**
  - `rename_all` renames each field or variant by serde's rule.
  - `deny_unknown_fields` closes a struct. Without it, a struct is open,
    as serde reads it: a field it does not name is ignored, not refused.
  - `default` makes every field optional.
  - `tag = "t"` spells an enum inline, its tag a field beside the variant's.
    A newtype variant's one value is the struct whose fields stand beside
    the tag. With `content = "c"`, adjacently tagged, the variant's value
    stands under `c` beside the tag.
  - `from` and `try_from` say serde reads this type as another one, so its
    shape is that type's. `into` changes only what is written, and is
    read past.
- **On a field:**
  - `rename` names it.
  - `default` makes it optional, and so does an `Option` type, which serde
    reads as absent when the field is.
  - `skip_serializing_if` makes it optional too, since serde may write the
    value without it.
  - `skip` leaves it out.
- **On a variant:** `rename` names it, and `skip` leaves it out.

An enum is spelled as serde writes it.
- Externally tagged, serde's default, an enum of data variants is keyed:
  `{"append": {…}}`.
- An enum of unit variants only is text: `"read"`.
- An internally tagged enum is inline, each variant a struct with the tag
  beside its fields.

A form whose values a shape cannot say exactly is a compile error that
names the type and the form, never a guess:
- untagged enums;
- `flatten`, aliases, and custom (de)serializers;
- an externally tagged enum that mixes unit and data variants (serde writes
  the unit ones as bare text, which a keyed enum does not read);
- tuples of more than one field.

A type that needs one of these spells its shape by hand, or changes its
serde form.

The derive also says whether serde reads the type alike in any order of a
map's keys (`TypeShape::KEY_ORDER`,
`x0k:implementation/platform/value-shapes` § A Rust type's shape), which
lets the bridge read it straight from canonical bytes. Serde's derive
assigns fields by key name, so every form above reads alike in any order
but one: an adjacently tagged enum, which serde reads by another path when
its content comes before its tag. The other two forms whose reading turns
on the order, `flatten` and aliases, are refused outright. So the derive
says any for a type that is not adjacently tagged when every part it reads
says any: each field it does not skip, each variant's payload, and the
type it reads through. For an adjacently tagged enum it writes nothing,
and the type keeps the decoded order. Like the spelling, the order
describes a type whose `Deserialize` is serde's derive: the derive sees
only the `serde` attributes, so a type with a hand-written `Deserialize`
spells its shape by hand, and keeps the decoded order.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-datum-derive/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! `#[derive(Shape)]`: a Rust type's shape, read from the type and its
//! serde attributes
//! (`corpora/x0k/implementation/platform/shape-derive.md`).

use proc_macro::TokenStream;
use proc_macro2::TokenStream as Tokens;
use quote::quote;
use syn::spanned::Spanned;
use syn::{parse_macro_input, Attribute, Data, DeriveInput, Error, Fields, LitStr, Result, Type};

/// Write `impl TypeShape` for a struct or an enum from its serde attributes.
#[proc_macro_derive(Shape, attributes(serde))]
pub fn derive_shape(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    shaped(&input).unwrap_or_else(Error::into_compile_error).into()
}

/// What a container's serde attributes say.
#[derive(Default)]
struct Container {
    rename_all: Option<Rule>,
    closed: bool,
    default: bool,
    tag: Option<String>,
    /// An adjacently tagged enum's content field, beside its tag.
    content: Option<String>,
    /// The type serde reads this one through (`from`, `try_from`).
    read_as: Option<Type>,
}

/// What a field's or a variant's serde attributes say.
#[derive(Default)]
struct Member {
    rename: Option<String>,
    optional: bool,
    skip: bool,
}

/// One of serde's renaming rules.
#[derive(Clone, Copy)]
enum Rule {
    Lower,
    Upper,
    Pascal,
    Camel,
    Snake,
    ScreamingSnake,
    Kebab,
    ScreamingKebab,
}

impl Rule {
    fn of(spelled: &LitStr) -> Result<Rule> {
        Ok(match spelled.value().as_str() {
            "lowercase" => Rule::Lower,
            "UPPERCASE" => Rule::Upper,
            "PascalCase" => Rule::Pascal,
            "camelCase" => Rule::Camel,
            "snake_case" => Rule::Snake,
            "SCREAMING_SNAKE_CASE" => Rule::ScreamingSnake,
            "kebab-case" => Rule::Kebab,
            "SCREAMING-KEBAB-CASE" => Rule::ScreamingKebab,
            other => return Err(Error::new(spelled.span(), format!("serde has no rename rule {other:?}"))),
        })
    }

    /// A variant's name, written in PascalCase, under this rule.
    fn variant(self, name: &str) -> String {
        let snake = || {
            let mut out = String::new();
            for (at, c) in name.char_indices() {
                if c.is_uppercase() && at > 0 {
                    out.push('_');
                }
                out.push(c.to_ascii_lowercase());
            }
            out
        };
        match self {
            Rule::Lower => name.to_ascii_lowercase(),
            Rule::Upper => name.to_ascii_uppercase(),
            Rule::Pascal => name.to_string(),
            Rule::Camel => name[..1].to_ascii_lowercase() + &name[1..],
            Rule::Snake => snake(),
            Rule::ScreamingSnake => snake().to_ascii_uppercase(),
            Rule::Kebab => snake().replace('_', "-"),
            Rule::ScreamingKebab => snake().replace('_', "-").to_ascii_uppercase(),
        }
    }

    /// A field's name, written in snake_case, under this rule.
    fn field(self, name: &str) -> String {
        let pascal = || name.split('_').map(|part| {
            let mut chars = part.chars();
            chars.next().map_or_else(String::new, |first| first.to_ascii_uppercase().to_string() + chars.as_str())
        }).collect::<String>();
        match self {
            Rule::Lower | Rule::Snake => name.to_string(),
            Rule::Upper | Rule::ScreamingSnake => name.to_ascii_uppercase(),
            Rule::Pascal => pascal(),
            Rule::Camel => {
                let pascal = pascal();
                pascal[..1].to_ascii_lowercase() + &pascal[1..]
            }
            Rule::Kebab => name.replace('_', "-"),
            Rule::ScreamingKebab => name.replace('_', "-").to_ascii_uppercase(),
        }
    }
}

/// The serde attributes among `attrs`, each `#[serde(…)]` read item by
/// item by `read`.
fn serde_items(attrs: &[Attribute], mut read: impl FnMut(syn::meta::ParseNestedMeta<'_>) -> Result<()>) -> Result<()> {
    for attr in attrs.iter().filter(|attr| attr.path().is_ident("serde")) {
        attr.parse_nested_meta(&mut read)?;
    }
    Ok(())
}

/// The serde attribute the derive cannot spell, named.
fn unspellable(meta: &syn::meta::ParseNestedMeta<'_>, on: &str) -> Error {
    let name = meta.path.get_ident().map_or_else(|| "?".to_string(), ToString::to_string);
    meta.error(format!("#[derive(Shape)] cannot spell serde({name}) on {on}; spell this type's shape by hand"))
}

fn container(input: &DeriveInput) -> Result<Container> {
    let mut read = Container::default();
    serde_items(&input.attrs, |meta| {
        if meta.path.is_ident("rename_all") {
            read.rename_all = Some(Rule::of(&meta.value()?.parse()?)?);
        } else if meta.path.is_ident("deny_unknown_fields") {
            read.closed = true;
        } else if meta.path.is_ident("default") {
            if meta.input.peek(syn::Token![=]) {
                meta.value()?.parse::<LitStr>()?;
            }
            read.default = true;
        } else if meta.path.is_ident("tag") {
            read.tag = Some(meta.value()?.parse::<LitStr>()?.value());
        } else if meta.path.is_ident("content") {
            read.content = Some(meta.value()?.parse::<LitStr>()?.value());
        } else if meta.path.is_ident("from") || meta.path.is_ident("try_from") {
            read.read_as = Some(meta.value()?.parse::<LitStr>()?.parse()?);
        } else if meta.path.is_ident("rename") || meta.path.is_ident("bound") || meta.path.is_ident("crate")
            || meta.path.is_ident("into") {
            meta.value()?.parse::<LitStr>()?;
        } else {
            return Err(unspellable(&meta, "a container"));
        }
        Ok(())
    })?;
    Ok(read)
}

fn member_read(attrs: &[Attribute], on: &str) -> Result<Member> {
    let mut read = Member::default();
    serde_items(attrs, |meta| {
        if meta.path.is_ident("rename") {
            read.rename = Some(meta.value()?.parse::<LitStr>()?.value());
        } else if meta.path.is_ident("default") {
            if meta.input.peek(syn::Token![=]) {
                meta.value()?.parse::<LitStr>()?;
            }
            read.optional = true;
        } else if meta.path.is_ident("skip_serializing_if") {
            meta.value()?.parse::<LitStr>()?;
            read.optional = true;
        } else if meta.path.is_ident("skip") {
            read.skip = true;
        } else if meta.path.is_ident("borrow") {
            if meta.input.peek(syn::Token![=]) {
                meta.value()?.parse::<LitStr>()?;
            }
        } else {
            return Err(unspellable(&meta, on));
        }
        Ok(())
    })?;
    Ok(read)
}

/// Whether `ty` is an `Option`, which serde reads as absent when its field is.
fn is_option(ty: &Type) -> bool {
    matches!(ty, Type::Path(path) if path.path.segments.last().is_some_and(|last| last.ident == "Option"))
}

/// The spelling of `ty`, written by its own `TypeShape`.
fn of_type(ty: &Type) -> Tokens {
    quote! { <#ty as ::x0k_datum::shape::TypeShape>::spelling() }
}

/// The spelling of the struct `fields` make, open unless `closed`.
fn spelled_record(fields: &syn::FieldsNamed, held: &Container, closed: bool) -> Result<Tokens> {
    let mut spelled = Vec::new();
    for field in &fields.named {
        let read = member_read(&field.attrs, "a field")?;
        if read.skip {
            continue;
        }
        let ident = field.ident.as_ref().expect("a named field").to_string();
        let ident = ident.strip_prefix("r#").unwrap_or(&ident);
        let name = read.rename.unwrap_or_else(|| held.rename_all.map_or_else(|| ident.to_string(), |rule| rule.field(ident)));
        let optional = read.optional || held.default || is_option(&field.ty);
        let shape = of_type(&field.ty);
        spelled.push(quote! { ::x0k_datum::shape::spell::Field { name: #name.to_string(), shape: #shape, optional: #optional } });
    }
    Ok(quote! { ::x0k_datum::shape::spell::record(vec![#(#spelled),*], #closed) })
}

/// The types serde reads a value of this type through: the type it reads
/// it as, or else each field it does not skip and each payload of a
/// variant it does not skip.
fn read_parts(input: &DeriveInput, held: &Container) -> Result<Vec<Type>> {
    if let Some(read_as) = &held.read_as {
        return Ok(vec![read_as.clone()]);
    }
    let mut parts = Vec::new();
    let mut fields_of = |fields: &Fields| -> Result<()> {
        for field in fields {
            if !member_read(&field.attrs, "a field")?.skip {
                parts.push(field.ty.clone());
            }
        }
        Ok(())
    };
    match &input.data {
        Data::Struct(data) => fields_of(&data.fields)?,
        Data::Enum(data) => {
            for variant in &data.variants {
                if !member_read(&variant.attrs, "a variant")?.skip {
                    fields_of(&variant.fields)?;
                }
            }
        }
        Data::Union(_) => {}
    }
    Ok(parts)
}

/// The spelling of a struct: its fields, or, for a newtype, its one value.
fn of_struct(input: &DeriveInput, data: &syn::DataStruct, held: &Container) -> Result<Tokens> {
    match &data.fields {
        Fields::Named(fields) => spelled_record(fields, held, held.closed),
        Fields::Unnamed(fields) if fields.unnamed.len() == 1 => Ok(of_type(&fields.unnamed[0].ty)),
        Fields::Unit => Ok(quote! { ::x0k_datum::shape::spell::null() }),
        Fields::Unnamed(_) => Err(Error::new(input.ident.span(),
            format!("#[derive(Shape)] cannot spell {}: a tuple of more than one field is a list of mixed shapes", input.ident))),
    }
}

/// The spelling of an enum, as serde writes it: inline under a tag, text
/// when every variant is a unit, keyed otherwise.
fn of_enum(input: &DeriveInput, data: &syn::DataEnum, held: &Container) -> Result<Tokens> {
    let name = &input.ident;
    let mut variants = Vec::new();
    for variant in &data.variants {
        let read = member_read(&variant.attrs, "a variant")?;
        if read.skip {
            continue;
        }
        let named = read.rename.unwrap_or_else(|| {
            held.rename_all.map_or_else(|| variant.ident.to_string(), |rule| rule.variant(&variant.ident.to_string()))
        });
        let payload = match &variant.fields {
            Fields::Unit => None,
            Fields::Unnamed(fields) if fields.unnamed.len() == 1 => Some(of_type(&fields.unnamed[0].ty)),
            Fields::Named(fields) => Some(spelled_record(fields, held, held.closed)?),
            Fields::Unnamed(_) => return Err(Error::new(variant.span(), format!(
                "#[derive(Shape)] cannot spell {name}::{}: a tuple of more than one field is a list of mixed shapes", variant.ident))),
        };
        // Adjacently tagged, a variant's value sits under the content field
        // beside the tag: an inline variant whose one field is that value.
        let payload = match (&held.content, payload) {
            (Some(content), Some(payload)) => Some(quote! {
                ::x0k_datum::shape::spell::record(vec![
                    ::x0k_datum::shape::spell::Field { name: #content.to_string(), shape: #payload, optional: false },
                ], true)
            }),
            (_, payload) => payload,
        };
        variants.push((named, payload));
    }
    let units = variants.iter().filter(|(_, payload)| payload.is_none()).count();
    let spelled = variants.iter().map(|(named, payload)| match payload {
        Some(payload) => quote! { (#named.to_string(), Some(#payload)) },
        None => quote! { (#named.to_string(), None) },
    });
    Ok(match (&held.tag, units) {
        (Some(tag), _) => quote! { ::x0k_datum::shape::spell::inline(#tag, vec![#(#spelled),*]) },
        (None, units) if units == variants.len() => quote! { ::x0k_datum::shape::spell::named(vec![#(#spelled),*]) },
        (None, 0) => quote! { ::x0k_datum::shape::spell::keyed(vec![#(#spelled),*]) },
        (None, _) => return Err(Error::new(name.span(), format!(
            "#[derive(Shape)] cannot spell {name}: serde writes its unit variants as bare text and its others as keyed maps, \
             which no one enum spelling reads"))),
    })
}

fn shaped(input: &DeriveInput) -> Result<Tokens> {
    let held = container(input)?;
    if held.content.is_some() && held.tag.is_none() {
        return Err(Error::new(input.ident.span(), format!("#[derive(Shape)] cannot spell {}: serde(content) names no tag", input.ident)));
    }
    let spelling = match (&held.read_as, &input.data) {
        (Some(read_as), _) => of_type(read_as),
        (None, Data::Struct(data)) => of_struct(input, data, &held)?,
        (None, Data::Enum(data)) => of_enum(input, data, &held)?,
        (None, Data::Union(_)) => return Err(Error::new(input.ident.span(), "#[derive(Shape)] cannot spell a union")),
    };
    // Any key order where serde reads by name, which it does for every form
    // but an adjacently tagged enum; that one keeps the decoded order.
    let key_order = if held.content.is_none() {
        let parts = read_parts(input, &held)?;
        quote! {
            const KEY_ORDER: ::x0k_datum::shape::KeyOrder = ::x0k_datum::shape::KeyOrder::__shape_derive_only(
                &[#(<#parts as ::x0k_datum::shape::TypeShape>::KEY_ORDER),*]);
        }
    } else {
        Tokens::new()
    };
    let name = &input.ident;
    let mut generics = input.generics.clone();
    for param in generics.type_params_mut() {
        param.bounds.push(syn::parse_quote!(::x0k_datum::shape::TypeShape));
    }
    let (impl_generics, type_generics, where_clause) = generics.split_for_impl();
    Ok(quote! {
        impl #impl_generics ::x0k_datum::shape::TypeShape for #name #type_generics #where_clause {
            fn spelling() -> ::x0k_datum::Datum {
                #spelling
            }
            #key_order
        }
    })
}

#[cfg(test)]
mod tests {
    use super::*;

    /// What the derive writes for `input`, or why it refuses it.
    fn derived(input: DeriveInput) -> String {
        shaped(&input).map_or_else(|refused| format!("refused: {refused}"), |written| written.to_string())
    }

    /// The derive writes a key order only for a form serde reads by name:
    /// a struct (of the fields it reads, not those it skips) and an inline
    /// enum; none for an adjacently tagged enum; and it refuses `flatten`
    /// and an alias outright.
    #[test]
    fn a_key_order_is_written_only_where_serde_reads_by_name() {
        let plain = derived(syn::parse_quote! { struct Plain { a: Counted, #[serde(skip)] b: Skipped } });
        assert!(plain.contains("KEY_ORDER") && plain.contains("Counted") && !plain.contains("Skipped"), "{plain}");
        let inline = derived(syn::parse_quote! { #[serde(tag = "kind")] enum Inline { A { x: u8 }, B } });
        assert!(inline.contains("KEY_ORDER"), "{inline}");
        let adjacent = derived(syn::parse_quote! { #[serde(tag = "t", content = "c")] enum Adjacent { A(u8) } });
        assert!(!adjacent.starts_with("refused") && !adjacent.contains("KEY_ORDER"), "{adjacent}");
        let flattened = derived(syn::parse_quote! { struct Flattened { #[serde(flatten)] inner: Inner } });
        assert!(flattened.starts_with("refused") && flattened.contains("flatten"), "{flattened}");
        let aliased = derived(syn::parse_quote! { struct Aliased { #[serde(alias = "b")] a: u8 } });
        assert!(aliased.starts_with("refused") && aliased.contains("alias"), "{aliased}");
    }
}
```

## The crate

A proc-macro crate takes no runtime dependency: the code it writes names
`x0k_datum`, which re-exports the derive beside the trait, as
serde does for its own.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-datum-derive/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-datum-derive"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "#[derive(Shape)]: a Rust type's shape, read from the type and its serde attributes."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[lib]
proc-macro = true

[dependencies]
syn = { version = "2.0", features = ["full", "extra-traits"] }
quote = "1.0"
proc-macro2 = "1.0"
```
