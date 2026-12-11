# A value's bytes: `Datum` as deterministic CBOR

```turtle folio:document
implementation:platform\/datum-cbor a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The one canonical spelling of the host contract's data model: a Datum as RFC 8949 core deterministic CBOR. Encoding is total and has exactly one output per value; decoding refuses every byte string that is not some value's encoding, so a value's identity, its journal row and its wire bytes are the same bytes everywhere. Integers past 64 bits are bignums, floats take their shortest exact width, map keys sort by their encoded bytes, and the two references take tags of x0k's own." ;
    x0k:concerns "values", "canonical-encoding", "cbor", "identity", "host-interface" ;
    x0k:cites implementation:platform\/datum,
        implementation:platform\/runtime-contract,
        implementation:platform\/runtime ;
    x0k:constrainedBy architecture:machine-of-cogs,
        architecture:execution-journal ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-datum" ;
    folio:tangleRoot "src/cbor.rs" .
```

A value crosses between cogs, lands in a journal row, and is hashed into
an identity. `x0k:architecture/core-and-edges` asks that it have **one
canonical spelling in bytes** for all three, so that two machines that hold
the same value hold the same bytes, and a row read back hashes to what was
written. The data model is `Datum` (`x0k:implementation/platform/datum`); its spelling is deterministic CBOR, RFC 8949
§4.2.1. CBOR carries bytes and integers of any size natively, has decoders
in every language a component or a browser page is written in, and on a
sample of 12,579 real journal rows it was a quarter smaller than the best
canonical PLAN seed and several times faster to write and read.

Take the argument of Alice's model question, `{"prompt": "hi", "n": 3}`.
Its bytes are

```text
a2                 map of 2
   61 6e           "n"        (shorter key first: keys sort by their encoding)
   03              3
   66 70726f6d7074 "prompt"
   62 6869         "hi"
```

and no other byte string decodes to that value. That second half is the
point of this chapter: an encoder that only *writes* canonically is not
enough, because bytes arrive from stores, peers and other languages. So
`decode_canonical` refuses anything that is not the encoding of some value: a head
longer than it needs, an unsorted or repeated key, an indefinite length, a
float wider than its value, a non-canonical NaN, a bignum that fits in 64
bits, an unknown tag, trailing bytes.

## The contract

- `encode_canonical` is total. Every `Datum` has exactly one encoding.
- `decode_canonical(encode_canonical(d))` is `d`, and for every byte string `decode_canonical` accepts,
  `encode_canonical(decode_canonical(b))` is `b`. Nothing is rounded and nothing is normalized
  on the way in: a non-canonical spelling is refused, by the byte where it
  goes wrong.
- No allocation beyond the value, no I/O, no dependency: the module builds
  wherever the contract does, a browser included.

RFC 8949 §4.2.2 leaves some choices to the application. A choice made
differently gives one value a second identity, so each is fixed here, and a
file of the crate's conformance vectors holds it ([the gate](#the-gate)):

- A negative zero is its own value, `f98000` beside zero's `f90000`, so
  every `f64` round-trips bit for bit; every NaN is the one NaN, `f97e00`
  (`vectors/cbor-values.json`).
- An integer is never a float: `3` and `3.0` are different values
  (`vectors/cbor-values.json`).
- Text is never normalized; its bytes are the bytes written. Normalization
  is a rule a shape may place on its own keys (`value-shapes` §6), never one
  the encoding places on a value.
- A bignum uses tags 2 and 3 only past 64 bits, with no leading zero, and a
  bignum a head could hold is refused
  (`vectors/cbor-values.json`, `vectors/cbor-refusals.json`).
- Every tag outside the data model is refused; the two reference tags are
  the only ones a value may carry beyond bignums (`vectors/cbor-refusals.json`).
- Map keys sort by their encoded bytes, which for text keys is shorter
  first: `""`, then `"b"`, then `"aa"` (`vectors/cbor-values.json`).

A value reference spells one referenced thing one way only if its producer
gives it one format; that is the producer's rule, which no decoder can check.

<a name="chunk-cbor-contract"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-contract`</sub>

```rust {#cbor-contract}
//! `Datum` as deterministic CBOR (RFC 8949 §4.2.1): its one canonical
//! spelling in bytes (`corpora/x0k/implementation/platform/datum-cbor.md`).
//! `encode_canonical` is total; `decode_canonical` accepts exactly the bytes `encode_canonical` writes.

use std::collections::BTreeMap;
use std::fmt;
use std::hash::{Hash, Hasher};

use crate::{Datum, Integer, Reference};

/// Why bytes are not a value's encoding: the offset where they go wrong.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Malformed {
    pub at: usize,
    pub why: &'static str,
}

impl fmt::Display for Malformed {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "not a canonical value at byte {}: {}", self.at, self.why)
    }
}

impl std::error::Error for Malformed {}
```

## Writing

Every CBOR item opens with a head: three bits of major type and a count,
in the fewest bytes that hold it. The count is the item's value for an
integer and its length for everything else.

<a name="chunk-cbor-head"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-head`</sub>

```rust {#cbor-head}
fn put_head(out: &mut Vec<u8>, major: u8, count: u64) {
    let major = major << 5;
    match count {
        0..=23 => out.push(major | count as u8),
        24..=0xff => out.extend([major | 24, count as u8]),
        0x100..=0xffff => {
            out.push(major | 25);
            out.extend((count as u16).to_be_bytes());
        }
        0x1_0000..=0xffff_ffff => {
            out.push(major | 26);
            out.extend((count as u32).to_be_bytes());
        }
        _ => {
            out.push(major | 27);
            out.extend(count.to_be_bytes());
        }
    }
}
```

An integer is kept as decimal text, so its size is unbounded. CBOR writes
a non-negative `n` as major 0 and a negative `-n` as major 1 holding
`n - 1`; past 64 bits the same magnitude goes in a byte string under tag 2
or tag 3. Preferred serialization means a bignum only where the head
cannot hold the value. An integer that is a `u64` or an `i64`, nearly
every one x0k carries, goes straight into its head; only one past them
takes the decimal arithmetic.

<a name="chunk-cbor-integer"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-integer`</sub>

```rust {#cbor-integer}
fn integer(out: &mut Vec<u8>, n: &Integer) {
    if let Some(count) = n.to_u64() {
        return put_head(out, 0, count);
    }
    if let Some(n) = n.to_i64() {
        // Below zero here, so `-1 - n` is at least 0 and never overflows.
        return put_head(out, 1, (-1 - n) as u64);
    }
    let negative = n.is_negative();
    let mut magnitude = decimal_to_bytes(n.as_decimal().trim_start_matches('-'));
    if negative {
        decrement(&mut magnitude);
    }
    match u64_of(&magnitude) {
        Some(count) => put_head(out, if negative { 1 } else { 0 }, count),
        None => {
            put_head(out, 6, if negative { 3 } else { 2 });
            put_head(out, 2, magnitude.len() as u64);
            out.extend(&magnitude);
        }
    }
}
```

A float takes the shortest of half, single and double precision that holds
it exactly, and every NaN is written as the one half-precision quiet NaN,
`f9 7e00`. A float is never written as an integer: `Datum` tells `3` from
`3.0`, and so do its bytes.

<a name="chunk-cbor-float"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-float`</sub>

```rust {#cbor-float}
fn float(out: &mut Vec<u8>, x: f64) {
    if x.is_nan() {
        out.extend([0xf9, 0x7e, 0x00]);
        return;
    }
    let single = x as f32;
    if f64::from(single) != x {
        out.push(0xfb);
        out.extend(x.to_bits().to_be_bytes());
    } else if let Some(half) = half_of(single) {
        out.push(0xf9);
        out.extend(half.to_be_bytes());
    } else {
        out.push(0xfa);
        out.extend(single.to_bits().to_be_bytes());
    }
}
```

Equality follows the same bytes. Two values are equal exactly when their
encodings are, so a float is compared by what it encodes to: every NaN is
the one NaN, so any NaN equals any NaN, and `0.0` and `-0.0` encode apart,
so they differ, where `f64`'s own comparison says the opposite of both.
Equality is then reflexive, `Datum` is `Eq`, and its hash agrees with it.

<a name="chunk-cbor-equality"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-equality`</sub>

```rust {#cbor-equality}
impl PartialEq for Datum {
    fn eq(&self, other: &Datum) -> bool {
        match (self, other) {
            (Datum::Null, Datum::Null) => true,
            (Datum::Bool(a), Datum::Bool(b)) => a == b,
            (Datum::Integer(a), Datum::Integer(b)) => a == b,
            (Datum::Float(a), Datum::Float(b)) => float_identity(*a) == float_identity(*b),
            (Datum::Text(a), Datum::Text(b)) => a == b,
            (Datum::Bytes(a), Datum::Bytes(b)) => a == b,
            (Datum::Reference(a), Datum::Reference(b)) => a == b,
            (Datum::List(a), Datum::List(b)) => a == b,
            (Datum::Map(a), Datum::Map(b)) => a == b,
            _ => false,
        }
    }
}

impl Eq for Datum {}

impl Hash for Datum {
    fn hash<H: Hasher>(&self, state: &mut H) {
        std::mem::discriminant(self).hash(state);
        match self {
            Datum::Null => {}
            Datum::Bool(b) => b.hash(state),
            Datum::Integer(n) => n.hash(state),
            Datum::Float(x) => float_identity(*x).hash(state),
            Datum::Text(text) => text.hash(state),
            Datum::Bytes(bytes) => bytes.hash(state),
            Datum::Reference(reference) => reference.hash(state),
            Datum::List(items) => items.hash(state),
            Datum::Map(entries) => entries.hash(state),
        }
    }
}

/// What a float's encoding is decided by: its bits, except that every NaN
/// is the one NaN `float` writes.
fn float_identity(x: f64) -> u64 {
    if x.is_nan() { f64::NAN.to_bits() } else { x.to_bits() }
}
```

The two references are what JSON has no spelling for. A value reference
is tag `REFERENCE_VALUE` over `[identity, format]`; a capability is tag
`REFERENCE_CAPABILITY` over its handle, an index only the machine that
minted it resolves. The tag numbers are x0k's own, from the range RFC 8949
leaves to first come, first served.

<a name="chunk-cbor-reference-tags"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-reference-tags`</sub>

```rust {#cbor-reference-tags}
/// The tag of a value reference: `[identity, format]`.
pub const REFERENCE_VALUE: u64 = 1_000_100;
/// The tag of a capability handle: an unsigned index below 2^32.
pub const REFERENCE_CAPABILITY: u64 = 1_000_101;
```

A map's keys sort by their *encoded* bytes, which is not `BTreeMap`'s
order: the length is in the head, so `"n"` precedes `"aa"`, which
precedes `"prompt"`. A text key's head grows with its length, so its
encoded bytes order as its length first and its own bytes second. The
pairs are sorted by that, with nothing encoded to sort them, and each key
is written as its pair is.

<a name="chunk-cbor-encode"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-encode`</sub>

```rust {#cbor-encode}
/// `datum`'s one canonical encoding.
pub fn encode_canonical(datum: &Datum) -> Vec<u8> {
    let mut out = Vec::new();
    put_datum(&mut out, datum);
    out
}

/// Write `text` as a CBOR text string.
pub fn put_text(out: &mut Vec<u8>, text: &str) {
    put_head(out, 3, text.len() as u64);
    out.extend(text.as_bytes());
}

fn put_datum(out: &mut Vec<u8>, datum: &Datum) {
    match datum {
        Datum::Null => out.push(0xf6),
        Datum::Bool(b) => out.push(if *b { 0xf5 } else { 0xf4 }),
        Datum::Integer(n) => integer(out, n),
        Datum::Float(x) => float(out, *x),
        Datum::Text(t) => put_text(out, t),
        Datum::Bytes(bytes) => {
            put_head(out, 2, bytes.len() as u64);
            out.extend(bytes);
        }
        Datum::Reference(Reference::Value { identity, format }) => {
            put_head(out, 6, REFERENCE_VALUE);
            put_head(out, 4, 2);
            put_text(out, identity);
            put_text(out, format);
        }
        Datum::Reference(Reference::Capability(handle)) => {
            put_head(out, 6, REFERENCE_CAPABILITY);
            put_head(out, 0, u64::from(*handle));
        }
        Datum::List(items) => {
            put_head(out, 4, items.len() as u64);
            items.iter().for_each(|item| put_datum(out, item));
        }
        Datum::Map(fields) => {
            let mut pairs: Vec<(&String, &Datum)> = fields.iter().collect();
            pairs.sort_unstable_by(|a, b| (a.0.len(), a.0.as_bytes()).cmp(&(b.0.len(), b.0.as_bytes())));
            put_head(out, 5, pairs.len() as u64);
            for (key, value) in pairs {
                put_text(out, key);
                put_datum(out, value);
            }
        }
    }
}
```

## Reading

A reader keeps its offset, so every refusal names the byte where the
input stops being canonical. Nesting is bounded, because a hostile byte
string can nest far deeper than any value x0k writes and each level costs
the reader a native frame.

<a name="chunk-cbor-reader"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-reader`</sub>

```rust {#cbor-reader}
/// Nesting `decode_canonical` accepts: deeper input is refused, not recursed into.
pub const MAX_DEPTH: usize = 256;

struct Reader<'a> {
    bytes: &'a [u8],
    at: usize,
}

impl<'a> Reader<'a> {
    fn refuse<T>(&self, at: usize, why: &'static str) -> Result<T, Malformed> {
        Err(Malformed { at, why })
    }

    fn take(&mut self, n: usize) -> Result<&'a [u8], Malformed> {
        match self.at.checked_add(n).filter(|end| *end <= self.bytes.len()) {
            Some(end) => {
                let taken = &self.bytes[self.at..end];
                self.at = end;
                Ok(taken)
            }
            None => self.refuse(self.at, "the input ends inside an item"),
        }
    }
}
```

A head is refused when its count could have been written shorter, when it
is indefinite, or when it uses one of the reserved widths.

<a name="chunk-cbor-read-head"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-read-head`</sub>

```rust {#cbor-read-head}
impl Reader<'_> {
    /// The next head: its major type, its additional information and its
    /// count, read in the shortest form or refused.
    fn read_head(&mut self) -> Result<(u8, u8, u64), Malformed> {
        let start = self.at;
        let initial = self.take(1)?[0];
        let (major, info) = (initial >> 5, initial & 0x1f);
        let (count, least) = match info {
            0..=23 => (u64::from(info), 0),
            24 => (u64::from(self.take(1)?[0]), 24),
            25 => (u64::from(u16::from_be_bytes(self.take(2)?.try_into().unwrap_or_default())), 0x100),
            26 => (u64::from(u32::from_be_bytes(self.take(4)?.try_into().unwrap_or_default())), 0x1_0000),
            27 => (u64::from_be_bytes(self.take(8)?.try_into().unwrap_or_default()), 0x1_0000_0000),
            31 => return self.refuse(start, "an indefinite length"),
            _ => return self.refuse(start, "a reserved head width"),
        };
        // Major 7's widths are float sizes, judged by the float, not the count.
        if major != 7 && count < least {
            return self.refuse(start, "a head longer than its count needs");
        }
        Ok((major, info, count))
    }

    fn length(&self, count: u64, at: usize) -> Result<usize, Malformed> {
        match usize::try_from(count) {
            Ok(length) if length <= self.bytes.len() - self.at => Ok(length),
            _ => self.refuse(at, "a length past the end of the input"),
        }
    }
}
```

Each major type then reads its item. The float and integer branches undo
exactly what writing did and refuse any other spelling of the same number;
text must be UTF-8; a map's keys must be text in strictly increasing
encoded order, which refuses a repeated key in the same comparison.

<a name="chunk-cbor-read-item"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-read-item`</sub>

```rust {#cbor-read-item}
impl Reader<'_> {
    fn item(&mut self, depth: usize) -> Result<Datum, Malformed> {
        let start = self.at;
        if depth > MAX_DEPTH {
            return self.refuse(start, "nesting past MAX_DEPTH");
        }
        let (major, info, count) = self.read_head()?;
        Ok(match major {
            0 => Datum::Integer(count.into()),
            1 => Datum::Integer(match i64::try_from(count) {
                Ok(m) => (-1 - m).into(),
                Err(_) => negative(&count.to_be_bytes()),
            }),
            2 => {
                let length = self.length(count, start)?;
                Datum::Bytes(self.take(length)?.to_vec())
            }
            3 => Datum::Text(self.read_text(count, start)?),
            4 => {
                let length = self.length(count, start)?;
                let mut items = Vec::with_capacity(length);
                for _ in 0..length {
                    items.push(self.item(depth + 1)?);
                }
                Datum::List(items)
            }
            5 => self.map(count, start, depth)?,
            6 => self.tagged(count, start, depth)?,
            _ => self.simple(info, count, start)?,
        })
    }

    fn read_text(&mut self, count: u64, start: usize) -> Result<String, Malformed> {
        self.borrowed_text(count, start).map(str::to_string)
    }

    fn map(&mut self, count: u64, start: usize, depth: usize) -> Result<Datum, Malformed> {
        let length = self.length(count, start)?;
        let mut fields = BTreeMap::new();
        let mut previous = None;
        for _ in 0..length {
            let key = self.key_after(&mut previous)?.to_string();
            fields.insert(key, self.item(depth + 1)?);
        }
        Ok(Datum::Map(fields))
    }
}

impl<'a> Reader<'a> {
    /// The text a head of `count` at `start` begins, borrowed from the input.
    fn borrowed_text(&mut self, count: u64, start: usize) -> Result<&'a str, Malformed> {
        let length = self.length(count, start)?;
        match std::str::from_utf8(self.take(length)?) {
            Ok(text) => Ok(text),
            Err(_) => self.refuse(start, "text that is not UTF-8"),
        }
    }

    /// A map's next key: text, encoded after `previous`, which it becomes.
    fn key_after(&mut self, previous: &mut Option<&'a [u8]>) -> Result<&'a str, Malformed> {
        let key_at = self.at;
        let (major, _, count) = self.read_head()?;
        if major != 3 {
            return self.refuse(key_at, "a map key that is not text");
        }
        let key = self.borrowed_text(count, key_at)?;
        let encoded = &self.bytes[key_at..self.at];
        if previous.is_some_and(|previous| previous >= encoded) {
            return self.refuse(key_at, "map keys out of order or repeated");
        }
        *previous = Some(encoded);
        Ok(key)
    }
}
```

Tags 2 and 3 hold a bignum's magnitude, and are accepted only where a head
could not: more than eight bytes, the first non-zero. The reference tags
hold exactly what writing put there. Every other tag is refused, since a
value with a tag x0k does not know has no `Datum` to be.

<a name="chunk-cbor-read-tagged"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-read-tagged`</sub>

```rust {#cbor-read-tagged}
impl Reader<'_> {
    fn tagged(&mut self, tag: u64, start: usize, depth: usize) -> Result<Datum, Malformed> {
        match tag {
            2 | 3 => {
                let (major, _, count) = self.read_head()?;
                let length = self.length(count, start)?;
                let magnitude = self.take(length)?;
                if major != 2 || magnitude.len() <= 8 || magnitude[0] == 0 {
                    return self.refuse(start, "a bignum a head could hold, or one with leading zeros");
                }
                Ok(Datum::Integer(if tag == 2 { positive(magnitude) } else { negative(magnitude) }))
            }
            REFERENCE_VALUE => match self.item(depth + 1)? {
                Datum::List(parts) => match <[Datum; 2]>::try_from(parts) {
                    Ok([Datum::Text(identity), Datum::Text(format)]) =>
                        Ok(Datum::Reference(Reference::Value { identity, format })),
                    _ => self.refuse(start, "a value reference that is not [identity, format]"),
                },
                _ => self.refuse(start, "a value reference that is not [identity, format]"),
            },
            REFERENCE_CAPABILITY => match self.read_head()? {
                (0, _, handle) if handle <= u64::from(u32::MAX) =>
                    Ok(Datum::Reference(Reference::Capability(handle as u32))),
                _ => self.refuse(start, "a capability that is not a handle below 2^32"),
            },
            _ => self.refuse(start, "a tag the data model does not have"),
        }
    }
}
```

Major 7 holds the three simple values and the floats. A float is accepted
only at the width writing would have chosen for it.

<a name="chunk-cbor-read-simple"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-read-simple`</sub>

```rust {#cbor-read-simple}
impl Reader<'_> {
    fn simple(&mut self, info: u8, count: u64, start: usize) -> Result<Datum, Malformed> {
        let x = match info {
            20 => return Ok(Datum::Bool(false)),
            21 => return Ok(Datum::Bool(true)),
            22 => return Ok(Datum::Null),
            25 => float_of_half(count as u16),
            26 => f64::from(f32::from_bits(count as u32)),
            27 => f64::from_bits(count),
            _ => return self.refuse(start, "a simple value the data model does not have"),
        };
        let mut written = Vec::with_capacity(9);
        float(&mut written, x);
        if written != self.bytes[start..self.at] {
            return self.refuse(start, "a float not in its shortest exact width, or a non-canonical NaN");
        }
        Ok(Datum::Float(x))
    }
}

/// The value `bytes` encodes, when they are exactly one canonical item.
pub fn decode_canonical(bytes: &[u8]) -> Result<Datum, Malformed> {
    let mut reader = Reader { bytes, at: 0 };
    let datum = reader.item(0)?;
    if reader.at != bytes.len() {
        return reader.refuse(reader.at, "bytes after the value");
    }
    Ok(datum)
}

impl Datum {
    /// This value's canonical bytes: what its identity hashes, a journal
    /// stores and a wire carries.
    pub fn to_cbor(&self) -> Vec<u8> {
        encode_canonical(self)
    }

    /// The value `bytes` are the canonical encoding of.
    pub fn from_cbor(bytes: &[u8]) -> Result<Datum, Malformed> {
        decode_canonical(bytes)
    }
}
```

## Piece by piece

A caller that knows its value's shape, such as a wire frame with fixed
fields, can write and read it a piece at a time and skip building a
`Datum` for the parts it already knows. The pieces write exactly what
`encode_canonical` writes for the same value, so a value has one spelling
however it was written, and the pull reader refuses what `decode_canonical`
refuses, at the same byte. Map key order is the caller's to keep: it reads
keys one at a time, and a caller that knows its keys knows their order.

<a name="chunk-cbor-pieces"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-pieces`</sub>

```rust {#cbor-pieces}
/// Write the head of a map of `entries` pairs.
pub fn put_map_head(out: &mut Vec<u8>, entries: u64) {
    put_head(out, 5, entries);
}

/// Write `n` as a CBOR unsigned integer.
pub fn put_unsigned(out: &mut Vec<u8>, n: u64) {
    put_head(out, 0, n);
}

/// Write `datum`'s canonical encoding onto the end of `out`.
pub fn put_canonical(out: &mut Vec<u8>, datum: &Datum) {
    put_datum(out, datum);
}

/// Canonical CBOR read one item at a time, each refused at its byte when
/// it is not canonical.
pub struct Pull<'a> {
    reader: Reader<'a>,
}

impl<'a> Pull<'a> {
    pub fn new(bytes: &'a [u8]) -> Self {
        Pull { reader: Reader { bytes, at: 0 } }
    }

    /// The offset of the next byte to read.
    pub fn at(&self) -> usize {
        self.reader.at
    }

    /// The major type of the next item, without reading it.
    pub fn major(&self) -> Option<u8> {
        self.reader.bytes.get(self.reader.at).map(|initial| initial >> 5)
    }

    /// The next item, a map head: how many pairs follow.
    pub fn map_head(&mut self) -> Result<u64, Malformed> {
        let start = self.reader.at;
        match self.reader.read_head()? {
            (5, _, count) => Ok(count),
            _ => self.reader.refuse(start, "not a map"),
        }
    }

    /// The next item, a text string, borrowed from the input.
    pub fn text(&mut self) -> Result<&'a str, Malformed> {
        let start = self.reader.at;
        let (major, _, count) = self.reader.read_head()?;
        if major != 3 {
            return self.reader.refuse(start, "not text");
        }
        self.reader.borrowed_text(count, start)
    }

    /// The next item, an unsigned integer.
    pub fn unsigned(&mut self) -> Result<u64, Malformed> {
        let start = self.reader.at;
        match self.reader.read_head()? {
            (0, _, count) => Ok(count),
            _ => self.reader.refuse(start, "not an unsigned integer"),
        }
    }

    /// The next item, whatever it is, as a `Datum`.
    pub fn datum(&mut self) -> Result<Datum, Malformed> {
        self.reader.item(0)
    }

    /// Refuse bytes left after the last item read.
    pub fn finish(self) -> Result<(), Malformed> {
        match self.reader.at == self.reader.bytes.len() {
            true => Ok(()),
            false => self.reader.refuse(self.reader.at, "bytes after the value"),
        }
    }
}
```

## Straight into a type

A reader that wants a Rust type, not a value, need not build the `Datum`
first. `read_typed` is a serde deserializer over the same reader: each head,
length, text, float and depth is judged by the reader's own functions, and a
map's keys by the same `key_after` that `map` reads them with, so no byte is
judged by a second rule. What it reads is what the bridge's `from_datum`
reads from the `Datum` those bytes decode to, visitor call for visitor call:
an unsigned integer as `u64`, a negative one as `i64`, text and bytes
borrowed, null as unit or none, a struct from a map only, an enum from a
name or a map of one variant, and a keyed struct variant's payload from a
map only. Neither a struct nor a keyed struct variant reaches a visitor's
list form, here as in the reference, so the reader each instantiates holds
only its map form.

It reads the input once, front to back, as `item` would: a map's keys and
values in place, in the order the bytes hold them. That is canonical order,
shortest key first, not the `BTreeMap` order in which `from_datum` gives
them, so it is the same read only for a type whose reading does not depend
on the order. Serde's derive assigns a struct's fields by key name, so a
struct, an enum spelled by name, keyed or inline, a list, and a map of text
keys read alike in any key order when every part they read does too. Three
of serde's forms depend on it: an adjacently tagged enum whose content
comes before its tag takes another path through serde, a flattened enum
keeps the first key that names a variant, and a map whose keys alias keeps
the last. So `read_typed` reads only a type whose shape says it reads alike
in any key order (`TypeShape::KEY_ORDER`,
`x0k:implementation/platform/value-shapes` § A Rust type's shape), and
answers none for any other. `#[derive(Shape)]` says so for a type that
uses none of those three forms and every part of which says so too; it
refuses flatten and aliases outright, and an adjacently tagged enum keeps
the decoded order.

It answers only where that reference answers. Anything it does not read the
same way (an integer past 64 bits, a tag) stops it, and the bridge's
`from_cbor` then asks the reference, so a refusal is always the reference's
and the first fault a many-fault input reports is the one
`decode_canonical` or `from_datum` finds first. A stop carries no reason
for the same cause: none is ever shown. Every byte is still judged once: a
value or a list item the visitor leaves is read whole and dropped, as
`item` reads it, and the input must end where its item ends. A read that
takes no byte of its item read nothing of it (a hand-written
`Deserialize` that never asks) and stops. Every other way into the
deserializer reads one whole item or stops, but an enum's payload a
visitor leaves unread: then the bytes after it are read as the items that
follow, and the input does not end where its item ends, so it stops too.

<a name="chunk-cbor-typed"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-typed`</sub>

```rust {#cbor-typed}
/// Why a typed read stopped. It is never shown: the caller asks the
/// reference read for the refusal.
#[derive(Debug)]
pub(crate) struct Stop;

impl fmt::Display for Stop {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "the typed read stopped")
    }
}

impl std::error::Error for Stop {}

impl serde::de::Error for Stop {
    fn custom<T: fmt::Display>(_: T) -> Stop {
        Stop
    }
}

impl From<Malformed> for Stop {
    fn from(_: Malformed) -> Stop {
        Stop
    }
}

/// `T` read straight from canonical `bytes`, as the bridge reads it from
/// the `Datum` they decode to, for a type whose shape says it reads alike
/// in any key order; none for any other type, and none where that read
/// would not answer the same, the reference's refusal among them.
pub fn read_typed<T: serde::de::DeserializeOwned + crate::shape::TypeShape>(bytes: &[u8]) -> Option<T> {
    if !T::KEY_ORDER.is_any() {
        return None;
    }
    streamed(bytes)
}

/// `T` read from `bytes` in the order they hold it, whatever `T` is: only
/// `read_typed`'s, once `T`'s shape says the order does not matter to it.
fn streamed<T: serde::de::DeserializeOwned>(bytes: &[u8]) -> Option<T> {
    let mut typed = Typed { reader: Reader { bytes, at: 0 }, depth: 0 };
    let read = typed.whole(|typed| T::deserialize(typed)).ok()?;
    (typed.reader.at == bytes.len()).then_some(read)
}

/// The reader, and how deep the item it reads next is.
struct Typed<'a> {
    reader: Reader<'a>,
    depth: usize,
}

impl<'a> Typed<'a> {
    /// Stops past `MAX_DEPTH`, where `item` refuses.
    fn enter(&self) -> Result<(), Stop> {
        if self.depth > MAX_DEPTH { Err(Stop) } else { Ok(()) }
    }

    /// The next item read whole and dropped: every check `item` makes, made.
    fn skip(&mut self) -> Result<(), Stop> {
        self.reader.item(self.depth)?;
        Ok(())
    }

    fn next_major(&self) -> Option<u8> {
        self.reader.bytes.get(self.reader.at).map(|initial| initial >> 5)
    }

    /// The next item, read by `read`, which must take some of it: a read
    /// that takes no byte read nothing of its item, and stops.
    fn whole<T>(&mut self, read: impl FnOnce(&mut Self) -> Result<T, Stop>) -> Result<T, Stop> {
        let start = self.reader.at;
        let read = read(self)?;
        if self.reader.at == start {
            return Err(Stop);
        }
        Ok(read)
    }

    /// The next item, one level down, read whole by `read`.
    fn nested<T>(&mut self, read: impl FnOnce(&mut Self) -> Result<T, Stop>) -> Result<T, Stop> {
        self.depth += 1;
        let read = self.whole(read);
        self.depth -= 1;
        read
    }

    /// The map whose head, `count` pairs, began at `start`, read pair by
    /// pair in place by `visitor`; the pairs it leaves read and dropped.
    fn pairs<V: serde::de::Visitor<'a>>(&mut self, count: u64, start: usize, visitor: V) -> Result<V::Value, Stop> {
        let left = self.reader.length(count, start)?;
        let mut pairs = Pairs { typed: self, left, previous: None, pending: false };
        let read = visitor.visit_map(&mut pairs)?;
        pairs.drain()?;
        Ok(read)
    }
}

impl<'de> serde::de::Deserializer<'de> for &mut Typed<'de> {
    type Error = Stop;

    fn deserialize_any<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Stop> {
        self.enter()?;
        let start = self.reader.at;
        let (major, info, count) = self.reader.read_head()?;
        match major {
            0 => visitor.visit_u64(count),
            1 => match i64::try_from(count) {
                Ok(m) => visitor.visit_i64(-1 - m),
                Err(_) => Err(Stop),
            },
            2 => {
                let length = self.reader.length(count, start)?;
                visitor.visit_borrowed_bytes(self.reader.take(length)?)
            }
            3 => visitor.visit_borrowed_str(self.reader.borrowed_text(count, start)?),
            4 => {
                let left = self.reader.length(count, start)?;
                let mut items = Items { typed: self, left };
                let read = visitor.visit_seq(&mut items)?;
                items.drain()?;
                Ok(read)
            }
            5 => self.pairs(count, start, visitor),
            6 => Err(Stop),
            _ => match self.reader.simple(info, count, start)? {
                Datum::Bool(b) => visitor.visit_bool(b),
                Datum::Float(x) => visitor.visit_f64(x),
                _ => visitor.visit_unit(),
            },
        }
    }

    fn deserialize_option<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Stop> {
        if self.reader.bytes.get(self.reader.at) == Some(&0xf6) {
            self.enter()?;
            self.reader.read_head()?;
            return visitor.visit_none();
        }
        visitor.visit_some(self)
    }

    fn deserialize_newtype_struct<V: serde::de::Visitor<'de>>(self, _: &'static str, visitor: V) -> Result<V::Value, Stop> {
        visitor.visit_newtype_struct(self)
    }

    fn deserialize_enum<V: serde::de::Visitor<'de>>(self, _: &'static str, _: &'static [&'static str], visitor: V)
        -> Result<V::Value, Stop> {
        self.enter()?;
        let start = self.reader.at;
        match self.reader.read_head()? {
            (3, _, count) => {
                let name = self.reader.borrowed_text(count, start)?;
                visitor.visit_enum(serde::de::value::BorrowedStrDeserializer::<Stop>::new(name))
            }
            (5, _, 1) => {
                self.reader.length(1, start)?;
                let variant = self.reader.key_after(&mut None)?;
                visitor.visit_enum(Variant { typed: self, variant })
            }
            _ => Err(Stop),
        }
    }

    /// A struct reads from a map only; anything else stops, and the
    /// reference refuses it.
    fn deserialize_struct<V: serde::de::Visitor<'de>>(self, _: &'static str, _: &'static [&'static str], visitor: V)
        -> Result<V::Value, Stop> {
        if self.next_major() != Some(5) {
            return Err(Stop);
        }
        self.enter()?;
        let start = self.reader.at;
        let (_, _, count) = self.reader.read_head()?;
        self.pairs(count, start, visitor)
    }

    fn deserialize_ignored_any<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Stop> {
        self.skip()?;
        visitor.visit_unit()
    }

    serde::forward_to_deserialize_any! {
        bool i8 i16 i32 i64 i128 u8 u16 u32 u64 u128 f32 f64 char str string bytes byte_buf
        unit unit_struct seq tuple tuple_struct map identifier
    }
}

/// A list's items, `left` of them still unread.
struct Items<'b, 'de> {
    typed: &'b mut Typed<'de>,
    left: usize,
}

impl<'de> serde::de::SeqAccess<'de> for Items<'_, 'de> {
    type Error = Stop;

    fn next_element_seed<T: serde::de::DeserializeSeed<'de>>(&mut self, seed: T) -> Result<Option<T::Value>, Stop> {
        if self.left == 0 {
            return Ok(None);
        }
        self.left -= 1;
        self.typed.nested(|typed| seed.deserialize(typed)).map(Some)
    }
}

impl Items<'_, '_> {
    /// The items the visitor left, read and dropped.
    fn drain(&mut self) -> Result<(), Stop> {
        while self.left > 0 {
            self.left -= 1;
            self.typed.nested(Typed::skip)?;
        }
        Ok(())
    }
}

/// A map's pairs, read in place in the order the bytes hold them: `left`
/// still unread, the key read last (which the next must follow, as `map`
/// judges it), and whether that key's value is still to read.
struct Pairs<'b, 'de> {
    typed: &'b mut Typed<'de>,
    left: usize,
    previous: Option<&'de [u8]>,
    pending: bool,
}

impl<'de> serde::de::MapAccess<'de> for Pairs<'_, 'de> {
    type Error = Stop;

    fn next_key_seed<K: serde::de::DeserializeSeed<'de>>(&mut self, seed: K) -> Result<Option<K::Value>, Stop> {
        if self.pending {
            return Err(Stop);
        }
        if self.left == 0 {
            return Ok(None);
        }
        self.left -= 1;
        let key = self.typed.reader.key_after(&mut self.previous)?;
        self.pending = true;
        seed.deserialize(serde::de::value::BorrowedStrDeserializer::<Stop>::new(key)).map(Some)
    }

    fn next_value_seed<V: serde::de::DeserializeSeed<'de>>(&mut self, seed: V) -> Result<V::Value, Stop> {
        if !self.pending {
            return Err(Stop);
        }
        self.pending = false;
        self.typed.nested(|typed| seed.deserialize(typed))
    }
}

impl Pairs<'_, '_> {
    /// The pairs the visitor left, keys and values read whole and dropped.
    fn drain(&mut self) -> Result<(), Stop> {
        if self.pending {
            self.pending = false;
            self.typed.nested(Typed::skip)?;
        }
        while self.left > 0 {
            self.left -= 1;
            self.typed.reader.key_after(&mut self.previous)?;
            self.typed.nested(Typed::skip)?;
        }
        Ok(())
    }
}

/// An enum's variant read from a map of one: its name, and its payload
/// one level down.
struct Variant<'b, 'de> {
    typed: &'b mut Typed<'de>,
    variant: &'de str,
}

impl<'b, 'de> serde::de::EnumAccess<'de> for Variant<'b, 'de> {
    type Error = Stop;
    type Variant = Variant<'b, 'de>;

    fn variant_seed<V: serde::de::DeserializeSeed<'de>>(self, seed: V) -> Result<(V::Value, Self), Stop> {
        let variant = seed.deserialize(serde::de::value::BorrowedStrDeserializer::<Stop>::new(self.variant))?;
        Ok((variant, self))
    }
}

impl<'de> serde::de::VariantAccess<'de> for Variant<'_, 'de> {
    type Error = Stop;

    fn unit_variant(self) -> Result<(), Stop> {
        self.typed.nested(|typed| {
            typed.enter()?;
            match typed.reader.read_head()? {
                (7, 22, _) => Ok(()),
                _ => Err(Stop),
            }
        })
    }

    fn newtype_variant_seed<T: serde::de::DeserializeSeed<'de>>(self, seed: T) -> Result<T::Value, Stop> {
        self.typed.nested(|typed| seed.deserialize(typed))
    }

    fn tuple_variant<V: serde::de::Visitor<'de>>(self, _: usize, visitor: V) -> Result<V::Value, Stop> {
        self.typed.nested(|typed| serde::de::Deserializer::deserialize_any(typed, visitor))
    }

    /// A struct variant reads from a map only, as a struct does.
    fn struct_variant<V: serde::de::Visitor<'de>>(self, _: &'static [&'static str], visitor: V) -> Result<V::Value, Stop> {
        self.typed.nested(|typed| serde::de::Deserializer::deserialize_struct(typed, "", &[], visitor))
    }
}
```

## Straight from a type

The other direction has the same shortcut. A writer holding a Rust value
need not build the `Datum` the bridge's `to_datum` builds and then encode
it: `write_typed` is a serde serializer that writes the canonical bytes as
serde hands it the value. Its bytes are `to_datum(value)?.to_cbor()`'s on
every value, and it refuses exactly where `to_datum` refuses, with the
same `Uncrossed`, path and reason included.

Each of serde's calls writes what the bridge would have made of it, through
this chapter's own writers. An integer of any Rust width goes straight into
its head, a 128-bit one past 64 bits into the same bignum `integer` writes;
a float of either width goes through `float`; a char and a string are text,
bytes are bytes; none, unit and a unit struct are null; some, and a newtype
struct, are the value inside; a unit variant is its name, and every other
variant a map of one entry, its name over its payload. A map key crosses as
`to_datum` crosses it (`key_text`), so a key that is not text or an integer
is refused with its words.

Two things a `Datum` settles by being built are settled here at the end of
each list and map. A list's head is written for the length serde said it
would have, and written again, once, when the items written are not that
many. A map's head and entries are written as they come, each entry noted
by where its key and value lie in the output. When the map ends, it is put
in canonical order: entries sorted by their keys' encoded bytes, the
order `encode_canonical` writes, and for a key written twice only its last
entry kept, as the bridge's `BTreeMap` keeps the last value inserted under
a key. A map serde hands over already in order and of the length it said
is left where it lies; any other is copied out in order and back once. The
notes for every open map share one stack and the copies one buffer, so
writing a value allocates for its output and those two; beyond them only
a dynamic key's text and a list head written again allocate.

A key serde hands over a second time before its value replaces the first,
and a key left with no value is dropped, as the bridge's pending key is.
A value with no key before it is refused, with the bridge's words. An item
that is refused takes back what it wrote, its key with it: the bridge
keeps nothing of a refused item, so a `Serialize` that passes over one
refusal and goes on writes the same bytes through both.

<a name="chunk-cbor-write-typed"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-write-typed`</sub>

```rust {#cbor-write-typed}
use crate::shape::bridge::{key_text, to_datum, Uncrossed};

/// `value`'s canonical bytes written straight from serde: byte for byte
/// `to_datum(value)?.to_cbor()`, refused where `to_datum` refuses, with
/// its `Uncrossed`.
pub fn write_typed<T: serde::Serialize + ?Sized>(value: &T) -> Result<Vec<u8>, Uncrossed> {
    let mut writing = Writing { out: Vec::new(), entries: Vec::new(), sorted: Vec::new() };
    value.serialize(&mut writing)?;
    Ok(writing.out)
}

/// The bytes written so far, the entries of every map still open, and the
/// room a map's entries are put in order in.
struct Writing {
    out: Vec<u8>,
    entries: Vec<Entry>,
    sorted: Vec<u8>,
}

/// One map entry in the output: where its key starts, where its value
/// starts, and where the value ends.
#[derive(Clone, Copy)]
struct Entry {
    key: usize,
    value: usize,
    end: usize,
}

/// `n` as CBOR writes a signed integer.
fn put_signed(out: &mut Vec<u8>, n: i64) {
    match u64::try_from(n) {
        Ok(count) => put_head(out, 0, count),
        // Below zero here, so `-1 - n` is at least 0 and never overflows.
        Err(_) => put_head(out, 1, (-1 - n) as u64),
    }
}

/// `count` under major 0 or 1, past 64 bits as the bignum under `tag`.
fn put_wide(out: &mut Vec<u8>, major: u8, tag: u64, count: u128) {
    match u64::try_from(count) {
        Ok(count) => put_head(out, major, count),
        Err(_) => {
            let bytes = count.to_be_bytes();
            let first = bytes.iter().position(|b| *b != 0).unwrap_or(bytes.len());
            put_head(out, 6, tag);
            put_head(out, 2, (bytes.len() - first) as u64);
            out.extend(&bytes[first..]);
        }
    }
}

fn put_u128(out: &mut Vec<u8>, n: u128) {
    put_wide(out, 0, 2, n);
}

fn put_i128(out: &mut Vec<u8>, n: i128) {
    match u128::try_from(n) {
        Ok(n) => put_u128(out, n),
        // `!n` is `-1 - n`, at least 0 below zero.
        Err(_) => put_wide(out, 1, 3, (!n) as u128),
    }
}

/// A list being written: where its head starts and ends, how many items
/// serde said it holds, and how many it has written.
struct List<'a> {
    writing: &'a mut Writing,
    head: usize,
    body: usize,
    said: usize,
    items: usize,
}

/// A map being written: where its head starts, how many entries serde
/// said it holds, where its entries start in the shared stack, and the key
/// whose value comes next (where the key starts, where its value will,
/// and its text).
struct Map<'a> {
    writing: &'a mut Writing,
    head: usize,
    said: usize,
    from: usize,
    key: Option<(usize, usize, String)>,
}

impl Writing {
    fn list(&mut self, said: Option<usize>) -> List<'_> {
        let (head, said) = (self.out.len(), said.unwrap_or(0));
        put_head(&mut self.out, 4, said as u64);
        let body = self.out.len();
        List { writing: self, head, body, said, items: 0 }
    }

    fn map(&mut self, said: Option<usize>) -> Map<'_> {
        let (head, said, from) = (self.out.len(), said.unwrap_or(0), self.entries.len());
        put_head(&mut self.out, 5, said as u64);
        Map { writing: self, head, said, from, key: None }
    }

    /// What a refused item wrote taken back: the bytes from `written` on
    /// and the entries from `open` on, so an item whose refusal its
    /// container's `Serialize` passes over leaves nothing, as the bridge
    /// keeps nothing of it.
    #[cold]
    fn undo(&mut self, written: usize, open: usize) {
        self.out.truncate(written);
        self.entries.truncate(open);
    }

    /// The head of a map of one entry, and the variant's name its key.
    fn variant(&mut self, variant: &str) {
        put_head(&mut self.out, 5, 1);
        put_text(&mut self.out, variant);
    }
}

impl List<'_> {
    fn push<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> {
        let (at, written, open) = (self.items, self.writing.out.len(), self.writing.entries.len());
        if let Err(failed) = value.serialize(&mut *self.writing) {
            self.writing.undo(written, open);
            return Err(failed.under(at.to_string()));
        }
        self.items += 1;
        Ok(())
    }

    fn done(self) -> Result<(), Uncrossed> {
        if self.items != self.said {
            let mut head = Vec::with_capacity(9);
            put_head(&mut head, 4, self.items as u64);
            self.writing.out.splice(self.head..self.body, head);
        }
        Ok(())
    }
}

impl Map<'_> {
    /// `value` written under the key starting at `key`, its value at
    /// `start`, named `name` in a refusal.
    fn put<T: serde::Serialize + ?Sized>(&mut self, key: usize, start: usize, name: &str, value: &T) -> Result<(), Uncrossed> {
        let open = self.writing.entries.len();
        if let Err(failed) = value.serialize(&mut *self.writing) {
            self.writing.undo(key, open);
            return Err(failed.under(name));
        }
        let end = self.writing.out.len();
        self.writing.entries.push(Entry { key, value: start, end });
        Ok(())
    }

    /// The map in canonical order: left as written when it already is and
    /// holds as many entries as were said, otherwise sorted by key, the last
    /// entry under a key kept, and written back once.
    fn done(self) -> Result<(), Uncrossed> {
        let Writing { out, entries, sorted } = self.writing;
        if let Some((key, ..)) = self.key {
            out.truncate(key);
        }
        let open = &mut entries[self.from..];
        let key = |entry: &Entry| &out[entry.key..entry.value];
        let in_order = open.windows(2).all(|pair| key(&pair[0]) < key(&pair[1]));
        if !(in_order && open.len() == self.said) {
            open.sort_unstable_by(|a, b| key(a).cmp(key(b)).then(a.key.cmp(&b.key)));
            sorted.clear();
            let mut kept = 0;
            for (at, entry) in open.iter().enumerate() {
                if open.get(at + 1).is_some_and(|next| key(next) == key(entry)) {
                    continue;
                }
                sorted.extend_from_slice(&out[entry.key..entry.end]);
                kept += 1;
            }
            out.truncate(self.head);
            put_head(out, 5, kept);
            out.extend_from_slice(sorted);
        }
        entries.truncate(self.from);
        Ok(())
    }
}

impl<'a> serde::Serializer for &'a mut Writing {
    type Ok = ();
    type Error = Uncrossed;
    type SerializeSeq = List<'a>;
    type SerializeTuple = List<'a>;
    type SerializeTupleStruct = List<'a>;
    type SerializeTupleVariant = List<'a>;
    type SerializeMap = Map<'a>;
    type SerializeStruct = Map<'a>;
    type SerializeStructVariant = Map<'a>;

    fn serialize_bool(self, v: bool) -> Result<(), Uncrossed> {
        self.out.push(if v { 0xf5 } else { 0xf4 });
        Ok(())
    }

    fn serialize_i8(self, v: i8) -> Result<(), Uncrossed> { self.serialize_i64(i64::from(v)) }
    fn serialize_i16(self, v: i16) -> Result<(), Uncrossed> { self.serialize_i64(i64::from(v)) }
    fn serialize_i32(self, v: i32) -> Result<(), Uncrossed> { self.serialize_i64(i64::from(v)) }
    fn serialize_i64(self, v: i64) -> Result<(), Uncrossed> {
        put_signed(&mut self.out, v);
        Ok(())
    }
    fn serialize_i128(self, v: i128) -> Result<(), Uncrossed> {
        put_i128(&mut self.out, v);
        Ok(())
    }
    fn serialize_u8(self, v: u8) -> Result<(), Uncrossed> { self.serialize_u64(u64::from(v)) }
    fn serialize_u16(self, v: u16) -> Result<(), Uncrossed> { self.serialize_u64(u64::from(v)) }
    fn serialize_u32(self, v: u32) -> Result<(), Uncrossed> { self.serialize_u64(u64::from(v)) }
    fn serialize_u64(self, v: u64) -> Result<(), Uncrossed> {
        put_head(&mut self.out, 0, v);
        Ok(())
    }
    fn serialize_u128(self, v: u128) -> Result<(), Uncrossed> {
        put_u128(&mut self.out, v);
        Ok(())
    }
    fn serialize_f32(self, v: f32) -> Result<(), Uncrossed> { self.serialize_f64(f64::from(v)) }
    fn serialize_f64(self, v: f64) -> Result<(), Uncrossed> {
        float(&mut self.out, v);
        Ok(())
    }
    fn serialize_char(self, v: char) -> Result<(), Uncrossed> { self.serialize_str(v.encode_utf8(&mut [0; 4])) }
    fn serialize_str(self, v: &str) -> Result<(), Uncrossed> {
        put_text(&mut self.out, v);
        Ok(())
    }
    fn serialize_bytes(self, v: &[u8]) -> Result<(), Uncrossed> {
        put_head(&mut self.out, 2, v.len() as u64);
        self.out.extend(v);
        Ok(())
    }
    fn serialize_none(self) -> Result<(), Uncrossed> { self.serialize_unit() }
    fn serialize_some<T: serde::Serialize + ?Sized>(self, value: &T) -> Result<(), Uncrossed> { value.serialize(self) }
    fn serialize_unit(self) -> Result<(), Uncrossed> {
        self.out.push(0xf6);
        Ok(())
    }
    fn serialize_unit_struct(self, _: &'static str) -> Result<(), Uncrossed> { self.serialize_unit() }

    fn serialize_unit_variant(self, _: &'static str, _: u32, variant: &'static str) -> Result<(), Uncrossed> {
        self.serialize_str(variant)
    }

    fn serialize_newtype_struct<T: serde::Serialize + ?Sized>(self, _: &'static str, value: &T) -> Result<(), Uncrossed> {
        value.serialize(self)
    }

    fn serialize_newtype_variant<T: serde::Serialize + ?Sized>(self, _: &'static str, _: u32, variant: &'static str, value: &T)
        -> Result<(), Uncrossed> {
        self.variant(variant);
        value.serialize(self)
    }

    fn serialize_seq(self, len: Option<usize>) -> Result<List<'a>, Uncrossed> { Ok(self.list(len)) }
    fn serialize_tuple(self, len: usize) -> Result<List<'a>, Uncrossed> { Ok(self.list(Some(len))) }
    fn serialize_tuple_struct(self, _: &'static str, len: usize) -> Result<List<'a>, Uncrossed> { Ok(self.list(Some(len))) }

    fn serialize_tuple_variant(self, _: &'static str, _: u32, variant: &'static str, len: usize) -> Result<List<'a>, Uncrossed> {
        self.variant(variant);
        Ok(self.list(Some(len)))
    }

    fn serialize_map(self, len: Option<usize>) -> Result<Map<'a>, Uncrossed> { Ok(self.map(len)) }
    fn serialize_struct(self, _: &'static str, len: usize) -> Result<Map<'a>, Uncrossed> { Ok(self.map(Some(len))) }

    fn serialize_struct_variant(self, _: &'static str, _: u32, variant: &'static str, len: usize) -> Result<Map<'a>, Uncrossed> {
        self.variant(variant);
        Ok(self.map(Some(len)))
    }
}

impl serde::ser::SerializeSeq for List<'_> {
    type Ok = ();
    type Error = Uncrossed;
    fn serialize_element<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeTuple for List<'_> {
    type Ok = ();
    type Error = Uncrossed;
    fn serialize_element<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeTupleStruct for List<'_> {
    type Ok = ();
    type Error = Uncrossed;
    fn serialize_field<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeTupleVariant for List<'_> {
    type Ok = ();
    type Error = Uncrossed;
    fn serialize_field<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> { self.push(value) }
    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeMap for Map<'_> {
    type Ok = ();
    type Error = Uncrossed;

    fn serialize_key<T: serde::Serialize + ?Sized>(&mut self, key: &T) -> Result<(), Uncrossed> {
        let text = key_text(to_datum(key)?)?;
        if let Some((pending, ..)) = self.key.take() {
            self.writing.out.truncate(pending);
        }
        let start = self.writing.out.len();
        put_text(&mut self.writing.out, &text);
        self.key = Some((start, self.writing.out.len(), text));
        Ok(())
    }

    fn serialize_value<T: serde::Serialize + ?Sized>(&mut self, value: &T) -> Result<(), Uncrossed> {
        let (key, start, name) = self.key.take().ok_or_else(Uncrossed::unkeyed)?;
        self.put(key, start, &name, value)
    }

    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeStruct for Map<'_> {
    type Ok = ();
    type Error = Uncrossed;

    fn serialize_field<T: serde::Serialize + ?Sized>(&mut self, name: &'static str, value: &T) -> Result<(), Uncrossed> {
        let key = self.writing.out.len();
        put_text(&mut self.writing.out, name);
        let start = self.writing.out.len();
        self.put(key, start, name, value)
    }

    fn end(self) -> Result<(), Uncrossed> { self.done() }
}

impl serde::ser::SerializeStructVariant for Map<'_> {
    type Ok = ();
    type Error = Uncrossed;

    fn serialize_field<T: serde::Serialize + ?Sized>(&mut self, name: &'static str, value: &T) -> Result<(), Uncrossed> {
        serde::ser::SerializeStruct::serialize_field(self, name, value)
    }

    fn end(self) -> Result<(), Uncrossed> { self.done() }
}
```

## The arithmetic underneath

The rest is byte-shuffling. Decimal text and big-endian magnitudes convert
by schoolbook multiplication and division by ten, quadratic in the length,
which no value x0k carries makes long; half precision converts by its bit
layout, subnormals included, and only exactly.

<a name="chunk-cbor-arithmetic"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-arithmetic`</sub>

```rust {#cbor-arithmetic}
/// The big-endian magnitude of `digits`, with no leading zero byte.
fn decimal_to_bytes(digits: &str) -> Vec<u8> {
    let mut out: Vec<u8> = Vec::new();
    for digit in digits.bytes() {
        let mut carry = u32::from(digit - b'0');
        for byte in out.iter_mut().rev() {
            let v = u32::from(*byte) * 10 + carry;
            *byte = v as u8;
            carry = v >> 8;
        }
        while carry > 0 {
            out.insert(0, carry as u8);
            carry >>= 8;
        }
    }
    out
}

/// `magnitude`, at least one, less one, keeping no leading zero byte.
fn decrement(magnitude: &mut Vec<u8>) {
    for byte in magnitude.iter_mut().rev() {
        let (v, borrow) = byte.overflowing_sub(1);
        *byte = v;
        if !borrow {
            break;
        }
    }
    while magnitude.first() == Some(&0) {
        magnitude.remove(0);
    }
}

fn u64_of(magnitude: &[u8]) -> Option<u64> {
    (magnitude.len() <= 8).then(|| magnitude.iter().fold(0u64, |n, b| (n << 8) | u64::from(*b)))
}

/// The decimal text of a big-endian magnitude.
fn decimal_of(magnitude: &[u8]) -> String {
    let mut n: Vec<u8> = magnitude.iter().copied().skip_while(|b| *b == 0).collect();
    let mut digits = Vec::new();
    while !n.is_empty() {
        let mut rest = 0u32;
        for byte in n.iter_mut() {
            let v = (rest << 8) | u32::from(*byte);
            *byte = (v / 10) as u8;
            rest = v % 10;
        }
        digits.push(b'0' + rest as u8);
        while n.first() == Some(&0) {
            n.remove(0);
        }
    }
    if digits.is_empty() {
        digits.push(b'0');
    }
    digits.reverse();
    String::from_utf8(digits).unwrap_or_default()
}

fn positive(magnitude: &[u8]) -> Integer {
    Integer::parse(&decimal_of(magnitude)).unwrap_or_else(|| 0u64.into())
}

/// The integer `-1 - m` for the big-endian `m` CBOR's negatives carry.
fn negative(m: &[u8]) -> Integer {
    let mut n: Vec<u8> = m.iter().copied().skip_while(|b| *b == 0).collect();
    let mut carry = true;
    for byte in n.iter_mut().rev() {
        let (v, over) = byte.overflowing_add(1);
        *byte = v;
        carry = over;
        if !over {
            break;
        }
    }
    if carry {
        n.insert(0, 1);
    }
    Integer::parse(&format!("-{}", decimal_of(&n))).unwrap_or_else(|| 0u64.into())
}

/// `x` in half precision, when that holds it exactly.
fn half_of(x: f32) -> Option<u16> {
    let bits = x.to_bits();
    let sign = ((bits >> 16) & 0x8000) as u16;
    let exponent = ((bits >> 23) & 0xff) as i32;
    let mantissa = bits & 0x7f_ffff;
    match exponent {
        0xff => return (mantissa == 0).then_some(sign | 0x7c00),
        0 => return (mantissa == 0).then_some(sign),
        _ => {}
    }
    let e = exponent - 127;
    if e > 15 {
        return None;
    }
    if e >= -14 {
        return (mantissa & 0x1fff == 0).then(|| sign | (((e + 15) as u16) << 10) | (mantissa >> 13) as u16);
    }
    if e < -24 {
        return None;
    }
    let full = mantissa | 0x80_0000;
    let shift = (-(e + 1)) as u32;
    (full & ((1 << shift) - 1) == 0).then(|| sign | (full >> shift) as u16)
}

fn float_of_half(half: u16) -> f64 {
    let sign = if half & 0x8000 != 0 { -1.0 } else { 1.0 };
    let exponent = i32::from((half >> 10) & 0x1f);
    let mantissa = f64::from(half & 0x3ff);
    sign * match exponent {
        0 => mantissa * 2f64.powi(-24),
        0x1f if mantissa == 0.0 => f64::INFINITY,
        0x1f => f64::NAN,
        _ => (1.0 + mantissa / 1024.0) * 2f64.powi(exponent - 15),
    }
}
```

## The gate

The exact bytes are data, so an implementation in another language
checks against the same ones: the crate's conformance vectors
(`x0k:implementation/platform/datum` § The conformance vectors). In
`vectors/cbor-values.json` each value has its exact bytes, from RFC 8949's
own appendix where it has the case and from Alice's argument above. In
`vectors/cbor-refusals.json` each input is a canonical value spelled one
wrong way, with the byte where it is refused. The tests below pin what is
not data: a sweep over values of every kind checks that each decodes to
itself, equality and hashing are checked against the bytes, and the
pieces spell what the whole does.

<a name="chunk-cbor-tests"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-tests`</sub>

```rust {#cbor-tests}
#[cfg(test)]
mod tests {
    use super::*;

    fn hex(bytes: &[u8]) -> String {
        bytes.iter().map(|b| format!("{b:02x}")).collect()
    }

    fn unhex(text: &str) -> Vec<u8> {
        (0..text.len()).step_by(2).map(|i| u8::from_str_radix(&text[i..i + 2], 16).unwrap()).collect()
    }

    fn int(decimal: &str) -> Datum {
        Datum::Integer(Integer::parse(decimal).unwrap())
    }

    #[test]
    fn equality_and_hashing_follow_the_canonical_bytes() {
        use std::collections::hash_map::DefaultHasher;
        let hashed = |datum: &Datum| {
            let mut state = DefaultHasher::new();
            datum.hash(&mut state);
            state.finish()
        };
        let nan = Datum::Float(f64::NAN);
        assert_eq!(nan, nan.clone(), "a NaN equals itself");
        assert_eq!(nan, Datum::Float(f64::from_bits(f64::NAN.to_bits() | 1)), "whatever its payload");
        assert_eq!(nan, Datum::Float(-f64::NAN), "and its sign");
        assert_ne!(Datum::Float(0.0), Datum::Float(-0.0), "zero and negative zero encode apart");
        let values = [
            Datum::Float(f64::NAN), Datum::Float(-f64::NAN), Datum::Float(0.0), Datum::Float(-0.0),
            Datum::Float(1.5), Datum::Float(3.0), int("3"), Datum::Text("3".into()), Datum::Null,
            Datum::List(vec![Datum::Float(f64::NAN)]), Datum::List(vec![Datum::Float(-f64::NAN)]),
            Datum::Map(BTreeMap::from([("x".to_string(), Datum::Float(f64::NAN))])),
            Datum::Map(BTreeMap::from([("x".to_string(), Datum::Float(0.0))])),
            Datum::Reference(Reference::Capability(7)),
        ];
        for a in &values {
            for b in &values {
                assert_eq!(a == b, encode_canonical(a) == encode_canonical(b), "{a:?} against {b:?}");
                if a == b {
                    assert_eq!(hashed(a), hashed(b), "{a:?} hashes as {b:?} does");
                }
            }
        }
    }

    #[test]
    fn every_kind_decodes_to_itself_and_reencodes_to_its_bytes() {
        let values = vec![
            Datum::Null, Datum::Bool(true), Datum::Bool(false), int("0"), int("-24"), int("-25"),
            int("340282366920938463463374607431768211456"), int("-340282366920938463463374607431768211457"),
            Datum::Float(3.0), Datum::Float(-2.5e-310), Datum::Text("é ∀ 😀".into()), Datum::Text(String::new()),
            Datum::Bytes(vec![]), Datum::Bytes((0..=255).collect()),
            Datum::List((0..30).map(|i| int(&i.to_string())).collect()),
            Datum::Map((0..300).map(|i| (format!("k{i}"), Datum::List(vec![int(&(i * 977).to_string())]))).collect()),
        ];
        for value in values {
            let bytes = encode_canonical(&value);
            assert_eq!(decode_canonical(&bytes).as_ref(), Ok(&value), "{}", hex(&bytes));
            assert_eq!(encode_canonical(&decode_canonical(&bytes).unwrap()), bytes);
        }
    }

    /// Written piece by piece, a map spells what `encode_canonical` spells
    /// for it, the pull reader reads it back, and a head written longer than
    /// it needs is refused at its byte.
    #[test]
    fn pieces_spell_what_encode_canonical_spells_and_pull_reads_them_back() {
        let mut fields = BTreeMap::new();
        fields.insert("id".to_string(), Datum::Text("a".to_string()));
        fields.insert("n".to_string(), Datum::Integer(300u64.into()));
        fields.insert("value".to_string(), Datum::List(vec![Datum::Bool(true)]));
        let mut out = Vec::new();
        put_map_head(&mut out, 3);
        put_text(&mut out, "n");
        put_unsigned(&mut out, 300);
        put_text(&mut out, "id");
        put_text(&mut out, "a");
        put_text(&mut out, "value");
        put_canonical(&mut out, &Datum::List(vec![Datum::Bool(true)]));
        assert_eq!(hex(&out), hex(&encode_canonical(&Datum::Map(fields))));

        let mut pull = Pull::new(&out);
        assert_eq!(pull.map_head(), Ok(3));
        assert_eq!((pull.text(), pull.unsigned()), (Ok("n"), Ok(300)));
        assert_eq!((pull.text(), pull.text()), (Ok("id"), Ok("a")));
        assert_eq!(pull.text(), Ok("value"));
        assert_eq!(pull.major(), Some(4));
        assert_eq!(pull.datum(), Ok(Datum::List(vec![Datum::Bool(true)])));
        assert_eq!(pull.finish(), Ok(()));

        assert_eq!(Pull::new(&unhex("1801")).unsigned(), Err(Malformed { at: 0, why: "a head longer than its count needs" }));
        assert_eq!(Pull::new(&unhex("01")).text(), Err(Malformed { at: 0, why: "not text" }));
    }

    /// A type that reads nothing of what it is given.
    struct Nothing;

    impl<'de> serde::Deserialize<'de> for Nothing {
        fn deserialize<D: serde::Deserializer<'de>>(_: D) -> Result<Nothing, D::Error> {
            Ok(Nothing)
        }
    }

    /// Below the marker, the stream itself takes each item whole or stops:
    /// a read that takes nothing of its item stops, at the top, in a list
    /// and in a map; keys out of canonical order, an item cut short and a
    /// byte past the item stop it as `decode_canonical` refuses them.
    #[test]
    fn a_streamed_read_takes_each_item_whole_or_stops() {
        assert!(streamed::<Nothing>(&[]).is_none(), "no item, nothing read");
        assert!(streamed::<Nothing>(&unhex("01")).is_none(), "an item of which nothing is read");
        assert!(streamed::<Vec<Nothing>>(&unhex("820102")).is_none(), "a list's items, nothing read of them");
        assert!(streamed::<BTreeMap<String, Nothing>>(&unhex("a2616101616202")).is_none(), "a map's values, nothing read of them");
        let read = streamed::<BTreeMap<String, u64>>(&unhex("a2616101616202"));
        assert_eq!(read, Some(BTreeMap::from([("a".to_string(), 1), ("b".to_string(), 2)])), "the same map, read");
        assert!(decode_canonical(&unhex("a2616201616101")).is_err() && streamed::<BTreeMap<String, u64>>(&unhex("a2616201616101")).is_none(), "keys out of order");
        assert!(streamed::<Vec<u64>>(&unhex("8201")).is_none(), "a list cut short");
        assert!(streamed::<u64>(&unhex("0102")).is_none(), "a byte past the item");
    }

    #[derive(serde::Deserialize, Debug, PartialEq)]
    struct Unit;

    /// Adjacently tagged, its tag `aa` sorting first and written second.
    #[derive(serde::Deserialize, Debug, PartialEq)]
    #[serde(tag = "aa", content = "b")]
    enum Adjacent {
        V(Unit),
    }

    #[derive(serde::Deserialize, Debug, PartialEq)]
    enum Named {
        #[serde(rename = "b")]
        B(u8),
        #[serde(rename = "aa")]
        Aa(u8),
    }

    #[derive(serde::Deserialize, Debug, PartialEq)]
    struct Flattened {
        #[serde(flatten)]
        named: Named,
    }

    /// Why the stream reads only a type whose shape says any key order:
    /// streamed in canonical order, an adjacently tagged enum whose content
    /// the bytes hold first and a flattened enum read otherwise than the
    /// reference reads them in a `BTreeMap`'s order.
    #[test]
    fn streamed_a_form_whose_reading_turns_on_key_order_reads_otherwise() {
        let content_first = unhex("a26162806261616156");
        let adjacent = decode_canonical(&content_first).expect("canonical");
        assert!(crate::shape::bridge::from_datum::<Adjacent>(&adjacent).is_err(), "the reference reads the tag first and refuses [] as a unit struct");
        assert!(streamed::<Adjacent>(&content_first).is_some(), "streamed, serde buffers the content first and reads it");
        let flattened = unhex("a261620262616101");
        let value = decode_canonical(&flattened).expect("canonical");
        assert_eq!(crate::shape::bridge::from_datum::<Flattened>(&value).ok(), Some(Flattened { named: Named::Aa(1) }), "the reference meets `aa` first");
        assert_eq!(streamed::<Flattened>(&flattened), Some(Flattened { named: Named::B(2) }), "streamed, `b` comes first");
    }
}
```

`write_typed` is held to the reference on every value a test can name:
it must answer what `to_datum(value).map(|d| d.to_cbor())` answers, bytes
or refusal. A table covers each of serde's forms (every integer width at
its head boundaries, floats at every width with both zeros, the NaNs and
the infinities, bytes, chars, options, unit, every enum representation,
flatten and its repeated keys, keys of mixed length) and the writers that
say the wrong length or hand over a key twice; a sweep checks two thousand
generated values, maps with keys of every head width among them; and every
way `to_datum` refuses is refused alike, path included.

<a name="chunk-cbor-write-typed-tests"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-write-typed-tests`</sub>

```rust {#cbor-write-typed-tests}
#[cfg(test)]
mod write_typed_tests {
    use std::collections::BTreeMap;

    use serde::ser::{Error as _, SerializeMap, SerializeSeq};
    use serde::{Serialize, Serializer};

    use super::write_typed;
    use crate::shape::bridge::{to_datum, Uncrossed};
    use crate::{Datum, Integer, Reference};

    /// What `write_typed` answers for `value`, held to the reference.
    fn same<T: Serialize + ?Sized>(value: &T) -> Result<Vec<u8>, Uncrossed> {
        let reference = to_datum(value).map(|datum| datum.to_cbor());
        let written = write_typed(value);
        assert_eq!(written, reference, "write_typed answers what to_datum and to_cbor answer");
        written
    }

    #[derive(Serialize)]
    struct Mixed {
        prompt: &'static str,
        n: u8,
        aa: Option<i32>,
        b: Option<i32>,
        #[serde(skip_serializing_if = "Option::is_none")]
        skipped: Option<u8>,
        #[serde(rename = "")]
        empty: (),
        nested: Vec<Mixed>,
    }

    #[derive(Serialize)]
    struct Empty {}

    #[derive(Serialize)]
    struct UnitStruct;

    #[derive(Serialize)]
    struct Newtype(Vec<u16>);

    #[derive(Serialize)]
    struct Tuple(i8, &'static str, char);

    #[derive(Serialize)]
    enum External {
        Unit,
        Newtype(i64),
        Tuple(u8, f32),
        Struct { zz: bool, a: char },
    }

    #[derive(Serialize)]
    #[serde(tag = "kind")]
    enum Internal {
        One { bbb: u8, a: u8 },
        Two(Mixed),
    }

    #[derive(Serialize)]
    #[serde(tag = "t", content = "c")]
    enum Adjacent {
        A(u8),
        B,
    }

    #[derive(Serialize)]
    #[serde(untagged)]
    enum Untagged {
        N(u64),
        S(String),
        L(Vec<i8>),
        R { yy: f64 },
    }

    #[derive(Serialize)]
    struct Flat {
        a: u8,
        #[serde(flatten)]
        rest: BTreeMap<String, u8>,
        #[serde(flatten)]
        internal: Internal,
    }

    struct Bytes(&'static [u8]);

    impl Serialize for Bytes {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            out.serialize_bytes(self.0)
        }
    }

    /// A list that says it holds `said` items and holds `items`.
    struct SaidList(Option<usize>, Vec<u8>);

    impl Serialize for SaidList {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut list = out.serialize_seq(self.0)?;
            for item in &self.1 {
                list.serialize_element(item)?;
            }
            list.end()
        }
    }

    /// A map that says it holds `said` entries and hands over `entries`
    /// in their order, repeats among them.
    struct SaidMap(Option<usize>, Vec<(&'static str, Datum)>);

    impl Serialize for SaidMap {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut map = out.serialize_map(self.0)?;
            for (key, value) in &self.1 {
                map.serialize_entry(key, value)?;
            }
            map.end()
        }
    }

    /// A map handed a key twice before its value, and a last key with none.
    struct KeyTwice;

    impl Serialize for KeyTwice {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut map = out.serialize_map(Some(2))?;
            map.serialize_entry("ccc", &1u8)?;
            map.serialize_key("b")?;
            map.serialize_key("a")?;
            map.serialize_value(&2u8)?;
            map.serialize_key("dangling")?;
            map.end()
        }
    }

    /// Containers whose `Serialize` passes over a refused item and goes on:
    /// a map entry, a struct field and a list item that refuses part way.
    struct PassesOver;

    impl Serialize for PassesOver {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut list = out.serialize_seq(Some(3))?;
            let _ = list.serialize_element(&Holder { ok: 1, f: Fails });
            list.serialize_element(&0u8)?;
            list.serialize_element(&MapPassesOver)?;
            list.serialize_element(&StructPassesOver)?;
            list.end()
        }
    }

    struct MapPassesOver;

    impl Serialize for MapPassesOver {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut map = out.serialize_map(Some(1))?;
            map.serialize_entry("a", &1u8)?;
            let _ = map.serialize_entry("b", &Fails);
            let _ = map.serialize_entry("c", &vec![Holder { ok: 2, f: Fails }]);
            map.end()
        }
    }

    struct StructPassesOver;

    impl Serialize for StructPassesOver {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            use serde::ser::SerializeStruct;
            let mut fields = out.serialize_struct("S", 2)?;
            fields.serialize_field("zz", &1u8)?;
            let _ = fields.serialize_field("b", &Fails);
            fields.serialize_field("a", &2u8)?;
            fields.end()
        }
    }

    /// A map handed a value with no key.
    struct ValueFirst;

    impl Serialize for ValueFirst {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut map = out.serialize_map(None)?;
            map.serialize_value(&1u8)?;
            map.end()
        }
    }

    /// A value whose own serialization fails.
    struct Fails;

    impl Serialize for Fails {
        fn serialize<S: Serializer>(&self, _: S) -> Result<S::Ok, S::Error> {
            Err(S::Error::custom("this value refuses"))
        }
    }

    #[derive(Serialize)]
    struct Holder {
        ok: u8,
        f: Fails,
    }

    #[derive(Serialize)]
    struct FlatFails {
        a: u8,
        #[serde(flatten)]
        rest: BTreeMap<&'static str, Fails>,
    }

    #[derive(Serialize)]
    enum Failing {
        Newtype(Fails),
        Tuple(u8, Fails),
        Struct { ok: u8, f: Fails },
    }

    /// A map whose one key is `key`.
    struct KeyedBy(Datum);

    impl Serialize for KeyedBy {
        fn serialize<S: Serializer>(&self, out: S) -> Result<S::Ok, S::Error> {
            let mut map = out.serialize_map(Some(1))?;
            map.serialize_entry(&self.0, &0u8)?;
            map.end()
        }
    }

    fn int(decimal: &str) -> Datum {
        Datum::Integer(Integer::parse(decimal).expect("canonical decimal"))
    }

    fn mixed(nested: Vec<Mixed>) -> Mixed {
        Mixed { prompt: "hi", n: 3, aa: Some(-25), b: None, skipped: None, empty: (), nested }
    }

    #[test]
    fn every_serde_form_writes_what_the_reference_writes() {
        let mut count = 0;
        let mut check = |written: Result<Vec<u8>, Uncrossed>| {
            assert!(written.is_ok(), "the value crosses: {written:?}");
            count += 1;
        };
        for n in [0i64, 1, 23, 24, 255, 256, 65535, 65536, u32::MAX as i64, i64::MAX, -1, -24, -25, -256, -257, -65537, i64::MIN] {
            check(same(&n));
        }
        for n in [i8::MIN, -1, 0, i8::MAX] {
            check(same(&n));
        }
        for n in [i16::MIN, i16::MAX] {
            check(same(&n));
        }
        for n in [i32::MIN, i32::MAX] {
            check(same(&n));
        }
        for n in [0u8, 23, 24, u8::MAX] {
            check(same(&n));
        }
        check(same(&u16::MAX));
        check(same(&u32::MAX));
        check(same(&u64::MAX));
        let past = u128::from(u64::MAX);
        for n in [0u128, past, past + 1, u128::MAX] {
            check(same(&n));
        }
        for n in [0i128, i128::from(i64::MIN), -(past as i128), -(past as i128) - 1, -(past as i128) - 2, i128::MIN, i128::MAX] {
            check(same(&n));
        }
        let floats = [0.0, -0.0, 1.5, 3.0, 0.1, 65504.0, 65505.0, 5.960464477539063e-8, 1e-7, f64::MIN_POSITIVE, f64::MAX, -2.5e-310,
            f64::INFINITY, f64::NEG_INFINITY, f64::NAN, -f64::NAN, f64::from_bits(f64::NAN.to_bits() | 1)];
        for x in floats {
            check(same(&x));
        }
        for x in [0.0f32, -0.0, 0.1, 1.5, f32::MAX, f32::MIN_POSITIVE, f32::NAN, f32::INFINITY] {
            check(same(&x));
        }
        for c in ['a', 'é', '∀', '😀'] {
            check(same(&c));
        }
        check(same("é ∀ 😀"));
        check(same(""));
        check(same(&"x".repeat(300)));
        check(same(&Bytes(&[])));
        check(same(&Bytes(&[0, 1, 255])));
        check(same(&true));
        check(same(&false));
        check(same(&()));
        check(same(&Some(7u8)));
        check(same(&None::<u8>));
        check(same(&Some(None::<u8>)));
        check(same(&UnitStruct));
        check(same(&Empty {}));
        check(same(&Newtype(vec![1, 300, 65535])));
        check(same(&Tuple(-3, "t", 'c')));
        check(same(&(1u8, "two", [3.5f64; 2])));
        check(same(&Vec::<u8>::new()));
        check(same(&(0..30).collect::<Vec<u32>>()));
        check(same(&mixed(vec![mixed(Vec::new()), mixed(vec![mixed(Vec::new())])])));
        for value in [External::Unit, External::Newtype(-9), External::Tuple(1, 0.5), External::Struct { zz: true, a: 'q' }] {
            check(same(&value));
        }
        check(same(&Internal::One { bbb: 1, a: 2 }));
        check(same(&Internal::Two(mixed(Vec::new()))));
        check(same(&Adjacent::A(4)));
        check(same(&Adjacent::B));
        for value in [Untagged::N(5), Untagged::S("s".into()), Untagged::L(vec![-1, 2]), Untagged::R { yy: -0.0 }] {
            check(same(&value));
        }
        let rest = BTreeMap::from([("a".to_string(), 9), ("zz".to_string(), 1), ("kind".to_string(), 7), ("".to_string(), 0)]);
        check(same(&Flat { a: 1, rest: rest.clone(), internal: Internal::One { bbb: 3, a: 4 } }));
        check(same(&Flat { a: 1, rest, internal: Internal::Two(mixed(Vec::new())) }));
        check(same(&BTreeMap::from([(-5i64, "m"), (3, "t"), (100, "h")])));
        check(same(&BTreeMap::from([(Some(1u8), 'x')])));
        check(same(&BTreeMap::<String, u8>::new()));
        let keys = ["", "b", "aa", "ab", "a", "prompt", &"k".repeat(24), &"k".repeat(23), &"j".repeat(256), &"k".repeat(255)];
        check(same(&keys.iter().enumerate().map(|(at, key)| (key.to_string(), at)).collect::<BTreeMap<_, _>>()));
        for said in [None, Some(0), Some(2), Some(3), Some(30), Some(300)] {
            check(same(&SaidList(said, vec![1, 2, 3])));
            check(same(&SaidList(said, (0..40).collect())));
            check(same(&SaidList(said, Vec::new())));
            let entries = vec![("b", int("1")), ("aa", int("2")), ("b", int("3")), ("", Datum::Null), ("aa", Datum::List(vec![int("4")]))];
            check(same(&SaidMap(said, entries)));
            check(same(&SaidMap(said, vec![("", int("1")), ("a", int("2")), ("bb", int("3"))])));
            check(same(&SaidMap(said, Vec::new())));
        }
        check(same(&KeyTwice));
        check(same(&PassesOver));
        check(same(&BTreeMap::from([("c", Some(PassesOver)), ("bb", None)])));
        for said in [None, Some(2), Some(300)] {
            check(same(&BTreeMap::from([("a", SaidList(said, vec![1])), ("", SaidList(said, (0..30).collect()))])));
            check(same(&BTreeMap::from([("bb", SaidList(said, vec![1])), ("a", SaidList(said, (0..30).collect()))])));
            check(same(&vec![SaidMap(said, vec![("b", int("1")), ("a", int("2"))]), SaidMap(said, vec![("a", Datum::Null)])]));
            check(same(&BTreeMap::from([("zz", SaidMap(said, vec![("bb", int("1")), ("a", int("2")), ("bb", int("3"))])), ("a", SaidMap(said, Vec::new()))])));
            check(same(&vec![vec![SaidList(said, vec![7; 30])], vec![SaidList(said, Vec::new()), SaidList(said, vec![1])]]));
        }
        let datum = Datum::Map(BTreeMap::from([
            ("n".to_string(), int("-170141183460469231731687303715884105728")),
            ("big".to_string(), int("340282366920938463463374607431768211455")),
            ("list".to_string(), Datum::List(vec![Datum::Bytes(vec![1]), Datum::Float(-0.0), Datum::Text("t".into())])),
            ("".to_string(), Datum::Map(BTreeMap::new())),
        ]));
        check(same(&datum));
        assert_eq!(write_typed(&datum), Ok(datum.to_cbor()), "a Datum writes as itself");
        assert!(count >= 140, "the table's values were checked: {count}");
    }

    /// A small deterministic generator: xorshift64*.
    struct Seeded(u64);

    impl Seeded {
        fn next(&mut self) -> u64 {
            self.0 ^= self.0 >> 12;
            self.0 ^= self.0 << 25;
            self.0 ^= self.0 >> 27;
            self.0.wrapping_mul(0x2545_f491_4f6c_dd1d)
        }

        fn below(&mut self, n: u64) -> u64 {
            self.next() % n
        }

        fn text(&mut self) -> String {
            let length = [0, 1, 2, 3, 5, 23, 24, 25, 255, 256, 300][self.below(11) as usize];
            let alphabet = ['a', 'b', 'é', '😀'];
            (0..length).map(|_| alphabet[self.below(if length > 3 { 2 } else { 4 }) as usize]).collect()
        }

        fn datum(&mut self, depth: u32) -> Datum {
            let kinds = if depth == 0 { 7 } else { 9 };
            match self.below(kinds) {
                0 => Datum::Null,
                1 => Datum::Bool(self.below(2) == 0),
                2 => match self.below(16) {
                    0..=4 => Datum::Integer(self.next().into()),
                    5..=9 => Datum::Integer((self.next() as i64).into()),
                    10..=12 => Datum::Integer((self.below(600) as i64 - 300).into()),
                    13 => int(&(u128::MAX - u128::from(self.next())).to_string()),
                    14 => int(&(i128::MIN + i128::from(self.next())).to_string()),
                    _ => int(&format!("{}{}", if self.below(2) == 0 { "-" } else { "" }, "9".repeat(39 + self.below(3) as usize))),
                },
                3 => Datum::Float(match self.below(3) {
                    0 => f64::from_bits(self.next()),
                    1 => f64::from(f32::from_bits(self.next() as u32)),
                    _ => (self.below(2000) as f64 - 1000.0) / 8.0,
                }),
                4 => Datum::Text(self.text()),
                5 => Datum::Bytes((0..self.below(30)).map(|_| self.next() as u8).collect()),
                6 => Datum::Text(String::new()),
                7 => Datum::List((0..self.below(5)).map(|_| self.datum(depth - 1)).collect()),
                _ => Datum::Map((0..self.below(7)).map(|_| (self.text(), self.datum(depth - 1))).collect()),
            }
        }
    }

    #[test]
    fn generated_values_write_what_the_reference_writes() {
        let mut seeded = Seeded(0x0123_4567_89ab_cdef);
        let (mut maps, mut refused) = (0, 0);
        for _ in 0..2000 {
            let datum = seeded.datum(4);
            maps += usize::from(matches!(datum, Datum::Map(_)));
            match same(&datum) {
                Ok(bytes) => assert_eq!(bytes, datum.to_cbor(), "a Datum writes as itself: {datum:?}"),
                Err(_) => refused += 1,
            }
        }
        assert!(maps > 100, "maps among the values: {maps}");
        assert!(refused > 0 && refused < 1000, "some values refuse, an integer past 128 bits in them, as the reference does: {refused}");
    }

    #[test]
    fn write_typed_refuses_where_the_reference_refuses_with_its_words() {
        let refusals: Vec<(&str, Result<Vec<u8>, Uncrossed>)> = vec![
            ("a reference", same(&Datum::Reference(Reference::Capability(3)))),
            ("a reference deep in a value", same(&Datum::Map(BTreeMap::from([(
                "x".to_string(), Datum::List(vec![int("1"), Datum::Reference(Reference::Value { identity: "i".into(), format: "f".into() })]),
            )])))),
            ("an integer past 128 bits", same(&int("340282366920938463463374607431768211456"))),
            ("an integer past 128 bits under a key", same(&Datum::Map(BTreeMap::from([("k".to_string(), int(&format!("-{}", "9".repeat(40))))])))),
            ("a bool key", same(&BTreeMap::from([(true, 1u8)]))),
            ("a unit key", same(&BTreeMap::from([((), 1u8)]))),
            ("a none key", same(&BTreeMap::from([(None::<u8>, 1u8)]))),
            ("a list key", same(&KeyedBy(Datum::List(Vec::new())))),
            ("a float key", same(&KeyedBy(Datum::Float(1.0)))),
            ("a key that refuses itself", same(&KeyedBy(Datum::Reference(Reference::Capability(1))))),
            ("a value with no key", same(&ValueFirst)),
            ("a value that refuses", same(&Fails)),
            ("a field that refuses", same(&Holder { ok: 1, f: Fails })),
            ("a refusal deep in lists and maps", same(&BTreeMap::from([("k".to_string(), vec![None, Some(Holder { ok: 2, f: Fails })])]))),
            ("a newtype variant that refuses", same(&Failing::Newtype(Fails))),
            ("a tuple variant that refuses", same(&Failing::Tuple(1, Fails))),
            ("a struct variant that refuses", same(&Failing::Struct { ok: 1, f: Fails })),
            ("a struct variant under a key that refuses", same(&BTreeMap::from([("z", Failing::Struct { ok: 0, f: Fails })]))),
            ("a flattened map that refuses", same(&FlatFails { a: 1, rest: BTreeMap::from([("b", Fails)]) })),
        ];
        for (case, refused) in &refusals {
            assert!(refused.is_err(), "{case}: refused");
        }
        let at = |case: &str| refusals.iter().find(|(name, _)| *name == case).and_then(|(_, refused)| refused.clone().err()).map(|refused| refused.at);
        assert_eq!(at("a refusal deep in lists and maps"), Some(vec!["k".to_string(), "1".to_string(), "f".to_string()]), "the path is the reference's");
        assert_eq!(at("a reference deep in a value"), Some(vec!["x".to_string(), "1".to_string()]));
    }
}
```

<a name="chunk-cbor-module"></a><sub>[`src/cbor.rs`](../../crates/x0k-datum/src/cbor.rs) · `#cbor-module` · assembles [cbor-contract](#chunk-cbor-contract) · [cbor-reference-tags](#chunk-cbor-reference-tags) · [cbor-head](#chunk-cbor-head) · [cbor-integer](#chunk-cbor-integer) · [cbor-float](#chunk-cbor-float) · [cbor-encode](#chunk-cbor-encode) · [cbor-equality](#chunk-cbor-equality) · [cbor-reader](#chunk-cbor-reader) · [cbor-read-head](#chunk-cbor-read-head) · [cbor-read-item](#chunk-cbor-read-item) · [cbor-read-tagged](#chunk-cbor-read-tagged) · [cbor-read-simple](#chunk-cbor-read-simple) · [cbor-pieces](#chunk-cbor-pieces) · [cbor-typed](#chunk-cbor-typed) · [cbor-write-typed](#chunk-cbor-write-typed) · [cbor-arithmetic](#chunk-cbor-arithmetic) · [cbor-tests](#chunk-cbor-tests) · [cbor-write-typed-tests](#chunk-cbor-write-typed-tests)</sub>

```rust {#cbor-module}
<<cbor-contract>>

<<cbor-reference-tags>>

<<cbor-head>>

<<cbor-integer>>

<<cbor-float>>

<<cbor-encode>>

<<cbor-equality>>

<<cbor-reader>>

<<cbor-read-head>>

<<cbor-read-item>>

<<cbor-read-tagged>>

<<cbor-read-simple>>

<<cbor-pieces>>

<<cbor-typed>>

<<cbor-write-typed>>

<<cbor-arithmetic>>

<<cbor-tests>>

<<cbor-write-typed-tests>>
```

## What is hard

The tag numbers for the two references are x0k's own and unregistered.
They enter every identity a reference is part of, so changing them later is
a format change, not a cleanup; registering them with IANA is the way to
make them nobody else's.

Determinism here is a property of bytes, and equality follows them: two
`Datum`s are equal exactly when they have one encoding, so a NaN equals
itself and `0.0` differs from `-0.0`, unlike `f64`. A value whose meaning
depends on float rounding (a model temperature, a score) crosses exactly,
which is what replay needs, and which is not the same as crossing as the
writer meant it.
