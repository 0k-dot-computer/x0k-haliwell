# Flat zero-copy `Datum` arenas (`x0k_datum::arena`)

```turtle folio:document
implementation:platform\/datum-arena a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A flat, contiguous, zero-copy binary slab for Datum values designed for crossing host/WASM linear-memory boundaries without JSON or tree-allocation overhead. Supports full Datum fidelity (arbitrary integers, raw bytes, value and capability references, exact IEEE-754 floats), O(log n) sorted map lookups, single-pass validation with cycle and DAG-amplification rejection, and reusable arena builders." ;
    x0k:concerns "values", "arena", "wasm-abi", "zero-copy", "performance" ;
    x0k:cites implementation:platform\/datum,
        implementation:platform\/datum-cbor,
        implementation:platform\/runtime-wasm ;
    x0k:constrainedBy architecture:machine-of-cogs ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:1b66abcc-9379-dab6-244b-4aae2b90c4f4 ;
    folio:tangleCrate "crates/x0k-datum" ;
    folio:tangleRoot "src/arena.rs" .
```

Canonical CBOR (`x0k:implementation/platform/datum-cbor`) is the wire and
identity spelling of a `Datum`. Crossing a host/WASM boundary on every UI frame
has a different cost profile: the caller already holds a `Datum` (or structured
fields) and the guest wants to walk maps and lists in linear memory without
parsing a stream or allocating an owned tree of `String`, `Vec`, and `BTreeMap`.

`x0k_datum::arena` encodes any `Datum` into one contiguous, little-endian byte
slab (`DatumArenaBuilder`) and exposes zero-copy random-access handles over the
validated bytes (`DatumArenaView<'a>` and `DatumRef<'a>`).

## Binary layout

Every integer in the slab is little-endian. No alignment beyond byte alignment
is required on the input slice, so a `DatumArenaView` can borrow any linear
memory offset directly.

| Section | Offset | Width | Contents |
|---|---|---|---|
| Header | `0..32` | 32 bytes | `magic` (`"X0DA"`), `version: u16` (`1`), `flags: u16` (`0`), `root_node: u32`, `node_count: u32`, `children_offset: u32`, `entries_offset: u32`, `bytes_offset: u32`, `total_len: u32` |
| Nodes | `32..children_offset` | `node_count * 16` | Fixed 16-byte records: `tag: u8`, `flags: u8`, `_pad: u16`, `aux: u32`, `payload: u64` |
| Children | `children_offset..entries_offset` | `N * 4` | Flat `u32` `NodeId` slices for `List` nodes |
| Entries | `entries_offset..bytes_offset` | `M * 12` | Flat `(key_off: u32, key_len: u32, val_node: u32)` triples for `Map` nodes, strictly sorted by ascending UTF-8 key within each map |
| Bytes | `bytes_offset..total_len` | variable | UTF-8 strings (`Text`, `IntBig`, `RefValue`, map keys) and raw `Bytes` |

## Validation invariants

`DatumArenaView::from_bytes` validates an untrusted buffer in a single linear
pass before handing out a view:

1. **Exact framing.** Magic, version (`1`), zero reserved flags, exact
   `total_len == bytes.len()`, and monotonically ordered section offsets with
   exact record widths (`16`, `4`, `12`).
2. **In-bounds slices and UTF-8.** Every byte slice, child range, entry range,
   UTF-8 string, and canonical `IntBig` decimal is verified up front.
3. **Strictly sorted unique map keys.** Each `Map` entry slice is strictly
   ascending by UTF-8 key, making `DatumRef::get(key)` an $O(\log n)$ binary
   search with zero allocations.
4. **Acyclicity and linear expansion bound.** Every edge satisfies
   `child_id < parent_id` (bottom-up topological order), no composite node
   (`List` or `Map`) has in-degree greater than 1 (preventing exponential
   DAG/billion-laughs amplification while still allowing scalar reuse), and
   maximum nesting depth is capped at `MAX_DEPTH` (`256`).

## Format constants and errors

<a name="chunk-arena-constants"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-constants`</sub>

```rust {#arena-constants}
use std::collections::BTreeMap;
use std::fmt;

use crate::{Datum, Integer, Reference};

/// Four-byte magic identifying a `DatumArena` slab.
pub const MAGIC: [u8; 4] = *b"X0DA";

/// Current binary format version.
pub const VERSION: u16 = 1;

/// Fixed byte length of the slab header.
pub const HEADER_LEN: usize = 32;

/// Fixed byte length of one node record in the nodes slab.
pub const NODE_LEN: usize = 16;

/// Fixed byte length of one child index in the children slab.
pub const CHILD_LEN: usize = 4;

/// Fixed byte length of one map entry in the entries slab.
pub const ENTRY_LEN: usize = 12;

/// Maximum nesting depth permitted during validation.
pub const MAX_DEPTH: u32 = 256;

const TAG_NULL: u8 = 0;
const TAG_BOOL: u8 = 1;
const TAG_INT_SIGNED: u8 = 2;
const TAG_INT_UNSIGNED: u8 = 3;
const TAG_INT_BIG: u8 = 4;
const TAG_FLOAT: u8 = 5;
const TAG_TEXT: u8 = 6;
const TAG_BYTES: u8 = 7;
const TAG_REF_CAPABILITY: u8 = 8;
const TAG_REF_VALUE: u8 = 9;
const TAG_LIST: u8 = 10;
const TAG_MAP: u8 = 11;

/// Why a byte slice is not a valid `DatumArena`.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum ArenaError {
    Truncated,
    BadMagic,
    UnsupportedVersion(u16),
    NonZeroFlags(u16),
    TrailingBytes,
    BadSectionLayout,
    EmptyArena,
    InvalidNodeId(u32),
    UnknownTag(u8),
    NonZeroNodeHeader(u32),
    InvalidBool(u64),
    InvalidUtf8(u32),
    InvalidInteger(u32),
    OutOfBounds(u32),
    NonTopologicalEdge { parent: u32, child: u32 },
    SharedCompositeNode(u32),
    UnsortedOrDuplicateKey(u32),
    DepthExceeded(u32),
}

impl fmt::Display for ArenaError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ArenaError::Truncated => write!(f, "datum arena buffer is truncated"),
            ArenaError::BadMagic => write!(f, "datum arena magic mismatch"),
            ArenaError::UnsupportedVersion(v) => write!(f, "unsupported datum arena version {v}"),
            ArenaError::NonZeroFlags(flags) => write!(f, "non-zero datum arena flags {flags:#x}"),
            ArenaError::TrailingBytes => write!(f, "datum arena length does not match buffer size"),
            ArenaError::BadSectionLayout => write!(f, "datum arena section offsets are invalid"),
            ArenaError::EmptyArena => write!(f, "datum arena contains zero nodes"),
            ArenaError::InvalidNodeId(id) => write!(f, "datum arena node id {id} is out of range"),
            ArenaError::UnknownTag(tag) => write!(f, "unknown datum arena node tag {tag}"),
            ArenaError::NonZeroNodeHeader(id) => {
                write!(f, "datum arena node {id} has non-zero reserved header or unused fields")
            }
            ArenaError::InvalidBool(v) => write!(f, "invalid datum arena bool payload {v}"),
            ArenaError::InvalidUtf8(id) => write!(f, "datum arena node {id} contains invalid UTF-8"),
            ArenaError::InvalidInteger(id) => {
                write!(f, "datum arena node {id} contains non-canonical integer decimal")
            }
            ArenaError::OutOfBounds(id) => write!(f, "datum arena node {id} references out-of-bounds data"),
            ArenaError::NonTopologicalEdge { parent, child } => {
                write!(f, "datum arena edge {parent} -> {child} violates topological order (child must precede parent)")
            }
            ArenaError::SharedCompositeNode(id) => {
                write!(f, "datum arena composite node {id} is referenced more than once")
            }
            ArenaError::UnsortedOrDuplicateKey(id) => {
                write!(f, "datum arena map node {id} has unsorted or duplicate keys")
            }
            ArenaError::DepthExceeded(id) => {
                write!(f, "datum arena node {id} exceeds max nesting depth {MAX_DEPTH}")
            }
        }
    }
}

impl std::error::Error for ArenaError {}

/// Coarse discriminant for a zero-copy [`DatumRef`].
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum DatumKind {
    Null,
    Bool,
    Integer,
    Float,
    Text,
    Bytes,
    Reference,
    List,
    Map,
}

/// Handle to a node pushed into a [`DatumArenaBuilder`].
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub struct NodeId(u32);

impl NodeId {
    /// Zero-based index of this node in the builder's node table.
    pub fn index(self) -> u32 {
        self.0
    }
}
```

## Building an arena

`DatumArenaBuilder` accumulates nodes bottom-up in four flat vectors (`nodes`,
`children`, `entries`, `bytes`) and writes them into one contiguous byte buffer
on `finish` or `finish_into`. Callers that run per-frame can retain one
`DatumArenaBuilder` and one output `Vec<u8>`, calling `clear()` and
`finish_into()` to reuse all backing allocations across frames.

<a name="chunk-arena-builder"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-builder`</sub>

```rust {#arena-builder}
#[derive(Clone, Copy, Debug)]
struct RawNode {
    tag: u8,
    aux: u32,
    payload: u64,
}

#[derive(Clone, Copy, Debug)]
struct RawEntry {
    key_off: u32,
    key_len: u32,
    val_node: u32,
}

/// Reusable bottom-up builder for a flat [`DatumArenaView`] byte slab.
#[derive(Clone, Debug, Default)]
pub struct DatumArenaBuilder {
    nodes: Vec<RawNode>,
    children: Vec<u32>,
    entries: Vec<RawEntry>,
    bytes: Vec<u8>,
}

impl DatumArenaBuilder {
    pub fn new() -> Self {
        Self::default()
    }

    pub fn with_capacity(nodes: usize, bytes: usize) -> Self {
        Self {
            nodes: Vec::with_capacity(nodes),
            children: Vec::new(),
            entries: Vec::new(),
            bytes: Vec::with_capacity(bytes),
        }
    }

    /// Reset all slabs while retaining their heap capacity for reuse.
    pub fn clear(&mut self) {
        self.nodes.clear();
        self.children.clear();
        self.entries.clear();
        self.bytes.clear();
    }

    fn push_node(&mut self, tag: u8, aux: u32, payload: u64) -> NodeId {
        let idx = u32::try_from(self.nodes.len()).expect("datum arena node count exceeds u32");
        self.nodes.push(RawNode { tag, aux, payload });
        NodeId(idx)
    }

    fn push_bytes(&mut self, data: &[u8]) -> (u32, u32) {
        let off = u32::try_from(self.bytes.len()).expect("datum arena bytes slab exceeds u32");
        let len = u32::try_from(data.len()).expect("datum arena slice length exceeds u32");
        self.bytes.extend_from_slice(data);
        (off, len)
    }

    pub fn null(&mut self) -> NodeId {
        self.push_node(TAG_NULL, 0, 0)
    }

    pub fn bool(&mut self, value: bool) -> NodeId {
        self.push_node(TAG_BOOL, 0, u64::from(value))
    }

    pub fn i64(&mut self, value: i64) -> NodeId {
        self.push_node(TAG_INT_SIGNED, 0, value as u64)
    }

    pub fn u64(&mut self, value: u64) -> NodeId {
        if let Ok(signed) = i64::try_from(value) {
            self.i64(signed)
        } else {
            self.push_node(TAG_INT_UNSIGNED, 0, value)
        }
    }

    pub fn integer(&mut self, value: &Integer) -> NodeId {
        if let Some(n) = value.to_i64() {
            self.i64(n)
        } else if let Some(n) = value.to_u64() {
            self.push_node(TAG_INT_UNSIGNED, 0, n)
        } else {
            let (off, len) = self.push_bytes(value.as_decimal().as_bytes());
            self.push_node(TAG_INT_BIG, len, u64::from(off))
        }
    }

    pub fn f64(&mut self, value: f64) -> NodeId {
        self.push_node(TAG_FLOAT, 0, value.to_bits())
    }

    pub fn text(&mut self, value: &str) -> NodeId {
        let (off, len) = self.push_bytes(value.as_bytes());
        self.push_node(TAG_TEXT, len, u64::from(off))
    }

    pub fn bytes(&mut self, value: &[u8]) -> NodeId {
        let (off, len) = self.push_bytes(value);
        self.push_node(TAG_BYTES, len, u64::from(off))
    }

    pub fn ref_capability(&mut self, handle: u32) -> NodeId {
        self.push_node(TAG_REF_CAPABILITY, handle, 0)
    }

    pub fn ref_value(&mut self, identity: &str, format: &str) -> NodeId {
        let id_off = u32::try_from(self.bytes.len()).expect("datum arena bytes slab exceeds u32");
        let id_len = u32::try_from(identity.len()).expect("reference identity exceeds u32");
        let fmt_len = u32::try_from(format.len()).expect("reference format exceeds u32");
        self.bytes.extend_from_slice(identity.as_bytes());
        self.bytes.extend_from_slice(format.as_bytes());
        let payload = u64::from(id_off) | (u64::from(id_len) << 32);
        self.push_node(TAG_REF_VALUE, fmt_len, payload)
    }

    pub fn list(&mut self, items: &[NodeId]) -> NodeId {
        let first = u32::try_from(self.children.len()).expect("datum arena children slab exceeds u32");
        let count = u32::try_from(items.len()).expect("datum arena list length exceeds u32");
        self.children.extend(items.iter().map(|id| id.0));
        self.push_node(TAG_LIST, count, u64::from(first))
    }

    /// Push a map node from arbitrary-order `(key, value)` pairs.
    ///
    /// Keys are sorted ascending; if duplicate keys appear, the later entry wins
    /// (matching `BTreeMap::from_iter`).
    pub fn map(&mut self, entries: &[(&str, NodeId)]) -> NodeId {
        if entries.is_empty() {
            let first = u32::try_from(self.entries.len()).expect("datum arena entries slab exceeds u32");
            return self.push_node(TAG_MAP, 0, u64::from(first));
        }
        let mut sorted: Vec<(&str, NodeId, usize)> = entries
            .iter()
            .enumerate()
            .map(|(i, &(k, v))| (k, v, i))
            .collect();
        sorted.sort_by(|a, b| a.0.cmp(b.0).then_with(|| a.2.cmp(&b.2)));
        let mut deduped: Vec<(&str, NodeId)> = Vec::with_capacity(sorted.len());
        for (k, v, _) in sorted {
            if let Some(last) = deduped.last_mut() {
                if last.0 == k {
                    last.1 = v;
                    continue;
                }
            }
            deduped.push((k, v));
        }
        self.push_map_strictly_sorted(&deduped)
    }

    /// Push a map whose entries are already strictly ascending by UTF-8 key.
    /// Falls back to [`Self::map`] if the slice is not strictly sorted.
    pub fn map_sorted(&mut self, entries: &[(&str, NodeId)]) -> NodeId {
        let strictly_sorted = entries.windows(2).all(|w| w[0].0 < w[1].0);
        if strictly_sorted {
            self.push_map_strictly_sorted(entries)
        } else {
            self.map(entries)
        }
    }

    fn push_map_strictly_sorted(&mut self, entries: &[(&str, NodeId)]) -> NodeId {
        let first = u32::try_from(self.entries.len()).expect("datum arena entries slab exceeds u32");
        let count = u32::try_from(entries.len()).expect("datum arena map length exceeds u32");
        self.entries.reserve(entries.len());
        for &(key, val) in entries {
            let (key_off, key_len) = self.push_bytes(key.as_bytes());
            self.entries.push(RawEntry {
                key_off,
                key_len,
                val_node: val.0,
            });
        }
        self.push_node(TAG_MAP, count, u64::from(first))
    }

    /// Recursively encode an owned [`Datum`] into this builder and return its root [`NodeId`].
    pub fn encode_datum(&mut self, datum: &Datum) -> NodeId {
        match datum {
            Datum::Null => self.null(),
            Datum::Bool(b) => self.bool(*b),
            Datum::Integer(n) => self.integer(n),
            Datum::Float(f) => self.f64(*f),
            Datum::Text(s) => self.text(s),
            Datum::Bytes(b) => self.bytes(b),
            Datum::Reference(Reference::Capability(handle)) => self.ref_capability(*handle),
            Datum::Reference(Reference::Value { identity, format }) => {
                self.ref_value(identity, format)
            }
            Datum::List(items) => {
                let mut child_ids = Vec::with_capacity(items.len());
                for item in items {
                    child_ids.push(self.encode_datum(item));
                }
                self.list(&child_ids)
            }
            Datum::Map(fields) => {
                // `BTreeMap` already iterates in strictly ascending UTF-8 key order.
                let mut pairs: Vec<(&str, NodeId)> = Vec::with_capacity(fields.len());
                for (k, v) in fields {
                    let val_id = self.encode_datum(v);
                    pairs.push((k.as_str(), val_id));
                }
                self.push_map_strictly_sorted(&pairs)
            }
        }
    }

    /// Recursively encode a `serde_json::Value` directly into this builder without
    /// constructing an intermediate [`Datum`] tree.
    pub fn encode_json(&mut self, value: &serde_json::Value) -> NodeId {
        match value {
            serde_json::Value::Null => self.null(),
            serde_json::Value::Bool(b) => self.bool(*b),
            serde_json::Value::Number(n) => {
                if let Some(i) = n.as_i64() {
                    self.i64(i)
                } else if let Some(u) = n.as_u64() {
                    self.u64(u)
                } else if let Some(f) = n.as_f64() {
                    self.f64(f)
                } else {
                    self.null()
                }
            }
            serde_json::Value::String(s) => self.text(s),
            serde_json::Value::Array(items) => {
                let mut child_ids = Vec::with_capacity(items.len());
                for item in items {
                    child_ids.push(self.encode_json(item));
                }
                self.list(&child_ids)
            }
            serde_json::Value::Object(fields) => {
                let mut pairs: Vec<(&str, NodeId)> = Vec::with_capacity(fields.len());
                for (k, v) in fields {
                    let val_id = self.encode_json(v);
                    pairs.push((k.as_str(), val_id));
                }
                self.map(&pairs)
            }
        }
    }

    /// Recursively copy a borrowed [`DatumRef`] into this builder without
    /// materializing an intermediate owned [`Datum`].
    pub fn encode_ref(&mut self, value: DatumRef<'_>) -> NodeId {
        match value.kind() {
            DatumKind::Null => self.null(),
            DatumKind::Bool => self.bool(value.as_bool().unwrap_or(false)),
            DatumKind::Integer => {
                if let Some(i) = value.as_i64() {
                    self.i64(i)
                } else if let Some(u) = value.as_u64() {
                    self.u64(u)
                } else if let Some(n) = value.as_integer() {
                    self.integer(&n)
                } else {
                    self.null()
                }
            }
            DatumKind::Float => self.f64(value.as_f64().unwrap_or(0.0)),
            DatumKind::Text => self.text(value.as_str().unwrap_or("")),
            DatumKind::Bytes => self.bytes(value.as_bytes().unwrap_or(&[])),
            DatumKind::Reference => {
                if let Some(handle) = value.as_capability() {
                    self.ref_capability(handle)
                } else {
                    let (id, fmt) = value.as_ref_value().unwrap_or(("", ""));
                    self.ref_value(id, fmt)
                }
            }
            DatumKind::List => {
                let len = value.list_len().unwrap_or(0);
                let mut child_ids = Vec::with_capacity(len);
                if let Some(iter) = value.iter_list() {
                    for item in iter {
                        child_ids.push(self.encode_ref(item));
                    }
                }
                self.list(&child_ids)
            }
            DatumKind::Map => {
                let len = value.map_len().unwrap_or(0);
                let mut pairs: Vec<(&str, NodeId)> = Vec::with_capacity(len);
                if let Some(iter) = value.iter_map() {
                    for (k, v) in iter {
                        let val_id = self.encode_ref(v);
                        pairs.push((k, val_id));
                    }
                }
                self.push_map_strictly_sorted(&pairs)
            }
        }
    }

    /// Serialize the built arena with `root` as its root node into `out` (clearing `out` first).
    pub fn finish_into(&self, root: NodeId, out: &mut Vec<u8>) {
        assert!(
            (root.0 as usize) < self.nodes.len(),
            "root NodeId {} out of bounds for {} nodes",
            root.0,
            self.nodes.len()
        );
        let node_count = u32::try_from(self.nodes.len()).expect("node count exceeds u32");
        let children_offset = HEADER_LEN
            .checked_add(self.nodes.len().checked_mul(NODE_LEN).expect("nodes byte len overflow"))
            .expect("children offset overflow");
        let entries_offset = children_offset
            .checked_add(
                self.children
                    .len()
                    .checked_mul(CHILD_LEN)
                    .expect("children byte len overflow"),
            )
            .expect("entries offset overflow");
        let bytes_offset = entries_offset
            .checked_add(
                self.entries
                    .len()
                    .checked_mul(ENTRY_LEN)
                    .expect("entries byte len overflow"),
            )
            .expect("bytes offset overflow");
        let total_len = bytes_offset
            .checked_add(self.bytes.len())
            .expect("total arena length overflow");

        let children_offset_u32 = u32::try_from(children_offset).expect("children offset exceeds u32");
        let entries_offset_u32 = u32::try_from(entries_offset).expect("entries offset exceeds u32");
        let bytes_offset_u32 = u32::try_from(bytes_offset).expect("bytes offset exceeds u32");
        let total_len_u32 = u32::try_from(total_len).expect("total arena length exceeds u32");

        out.clear();
        out.reserve(total_len);

        // Header (32 bytes)
        out.extend_from_slice(&MAGIC);
        out.extend_from_slice(&VERSION.to_le_bytes());
        out.extend_from_slice(&0u16.to_le_bytes());
        out.extend_from_slice(&root.0.to_le_bytes());
        out.extend_from_slice(&node_count.to_le_bytes());
        out.extend_from_slice(&children_offset_u32.to_le_bytes());
        out.extend_from_slice(&entries_offset_u32.to_le_bytes());
        out.extend_from_slice(&bytes_offset_u32.to_le_bytes());
        out.extend_from_slice(&total_len_u32.to_le_bytes());

        // Nodes slab
        for node in &self.nodes {
            out.push(node.tag);
            out.push(0u8);
            out.extend_from_slice(&0u16.to_le_bytes());
            out.extend_from_slice(&node.aux.to_le_bytes());
            out.extend_from_slice(&node.payload.to_le_bytes());
        }

        // Children slab
        for &child in &self.children {
            out.extend_from_slice(&child.to_le_bytes());
        }

        // Entries slab
        for entry in &self.entries {
            out.extend_from_slice(&entry.key_off.to_le_bytes());
            out.extend_from_slice(&entry.key_len.to_le_bytes());
            out.extend_from_slice(&entry.val_node.to_le_bytes());
        }

        // Bytes slab
        out.extend_from_slice(&self.bytes);
        debug_assert_eq!(out.len(), total_len);
    }

    /// Serialize the built arena into a fresh `Vec<u8>`.
    pub fn finish(&self, root: NodeId) -> Vec<u8> {
        let mut out = Vec::new();
        self.finish_into(root, &mut out);
        out
    }

    /// One-shot convenience: encode `datum` into a fresh arena buffer.
    pub fn encode(datum: &Datum) -> Vec<u8> {
        let mut builder = Self::new();
        let root = builder.encode_datum(datum);
        builder.finish(root)
    }
}
```

## Validating and reading an arena (`DatumArenaView` & `DatumRef`)

<a name="chunk-arena-view"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-view`</sub>

```rust {#arena-view}
#[inline]
fn read_u16_le(bytes: &[u8], off: usize) -> u16 {
    u16::from_le_bytes([bytes[off], bytes[off + 1]])
}

#[inline]
fn read_u32_le(bytes: &[u8], off: usize) -> u32 {
    u32::from_le_bytes([bytes[off], bytes[off + 1], bytes[off + 2], bytes[off + 3]])
}

#[inline]
fn read_u64_le(bytes: &[u8], off: usize) -> u64 {
    u64::from_le_bytes([
        bytes[off],
        bytes[off + 1],
        bytes[off + 2],
        bytes[off + 3],
        bytes[off + 4],
        bytes[off + 5],
        bytes[off + 6],
        bytes[off + 7],
    ])
}

#[inline]
fn is_composite_tag(tag: u8) -> bool {
    tag == TAG_LIST || tag == TAG_MAP
}

/// Validated, zero-copy view over a `DatumArena` byte slice.
#[derive(Clone, Copy, Debug)]
pub struct DatumArenaView<'a> {
    data: &'a [u8],
    root_node: u32,
    node_count: u32,
    children_offset: usize,
    entries_offset: usize,
    bytes_offset: usize,
}

impl<'a> DatumArenaView<'a> {
    /// Validate `data` in a single linear pass and return a zero-copy view.
    pub fn from_bytes(data: &'a [u8]) -> Result<Self, ArenaError> {
        if data.len() < HEADER_LEN {
            return Err(ArenaError::Truncated);
        }
        if data[0..4] != MAGIC {
            return Err(ArenaError::BadMagic);
        }
        let version = read_u16_le(data, 4);
        if version != VERSION {
            return Err(ArenaError::UnsupportedVersion(version));
        }
        let flags = read_u16_le(data, 6);
        if flags != 0 {
            return Err(ArenaError::NonZeroFlags(flags));
        }
        let root_node = read_u32_le(data, 8);
        let node_count = read_u32_le(data, 12);
        let children_offset = read_u32_le(data, 16) as usize;
        let entries_offset = read_u32_le(data, 20) as usize;
        let bytes_offset = read_u32_le(data, 24) as usize;
        let total_len = read_u32_le(data, 28) as usize;

        if total_len != data.len() {
            return Err(ArenaError::TrailingBytes);
        }
        if node_count == 0 {
            return Err(ArenaError::EmptyArena);
        }
        if root_node >= node_count {
            return Err(ArenaError::InvalidNodeId(root_node));
        }

        let expected_children_offset = (node_count as usize)
            .checked_mul(NODE_LEN)
            .and_then(|n| n.checked_add(HEADER_LEN))
            .ok_or(ArenaError::BadSectionLayout)?;
        if children_offset != expected_children_offset
            || entries_offset < children_offset
            || bytes_offset < entries_offset
            || bytes_offset > total_len
        {
            return Err(ArenaError::BadSectionLayout);
        }
        let children_bytes = entries_offset - children_offset;
        let entries_bytes = bytes_offset - entries_offset;
        if children_bytes % CHILD_LEN != 0 || entries_bytes % ENTRY_LEN != 0 {
            return Err(ArenaError::BadSectionLayout);
        }

        let child_total = children_bytes / CHILD_LEN;
        let entry_total = entries_bytes / ENTRY_LEN;
        let bytes_slab = &data[bytes_offset..total_len];

        let count = node_count as usize;
        let mut depths = vec![0u32; count];
        let mut composite_referenced = vec![false; count];
        let mut tags = vec![0u8; count];

        for id in 0..count {
            let off = HEADER_LEN + id * NODE_LEN;
            let tag = data[off];
            let node_flags = data[off + 1];
            let node_pad = read_u16_le(data, off + 2);
            let aux = read_u32_le(data, off + 4);
            let payload = read_u64_le(data, off + 8);
            let id_u32 = id as u32;

            if node_flags != 0 || node_pad != 0 {
                return Err(ArenaError::NonZeroNodeHeader(id_u32));
            }
            tags[id] = tag;

            match tag {
                TAG_NULL => {
                    if aux != 0 || payload != 0 {
                        return Err(ArenaError::NonZeroNodeHeader(id_u32));
                    }
                    depths[id] = 1;
                }
                TAG_BOOL => {
                    if aux != 0 {
                        return Err(ArenaError::NonZeroNodeHeader(id_u32));
                    }
                    if payload > 1 {
                        return Err(ArenaError::InvalidBool(payload));
                    }
                    depths[id] = 1;
                }
                TAG_INT_SIGNED | TAG_INT_UNSIGNED | TAG_FLOAT => {
                    if aux != 0 {
                        return Err(ArenaError::NonZeroNodeHeader(id_u32));
                    }
                    depths[id] = 1;
                }
                TAG_INT_BIG => {
                    let slice = checked_bytes_slice(bytes_slab, payload, aux, id_u32)?;
                    let s = std::str::from_utf8(slice).map_err(|_| ArenaError::InvalidUtf8(id_u32))?;
                    if Integer::parse(s).is_none() {
                        return Err(ArenaError::InvalidInteger(id_u32));
                    }
                    depths[id] = 1;
                }
                TAG_TEXT => {
                    let slice = checked_bytes_slice(bytes_slab, payload, aux, id_u32)?;
                    std::str::from_utf8(slice).map_err(|_| ArenaError::InvalidUtf8(id_u32))?;
                    depths[id] = 1;
                }
                TAG_BYTES => {
                    let _ = checked_bytes_slice(bytes_slab, payload, aux, id_u32)?;
                    depths[id] = 1;
                }
                TAG_REF_CAPABILITY => {
                    if payload != 0 {
                        return Err(ArenaError::NonZeroNodeHeader(id_u32));
                    }
                    depths[id] = 1;
                }
                TAG_REF_VALUE => {
                    let id_off = (payload & 0xFFFF_FFFF) as usize;
                    let id_len = (payload >> 32) as usize;
                    let fmt_len = aux as usize;
                    let id_end = id_off.checked_add(id_len).ok_or(ArenaError::OutOfBounds(id_u32))?;
                    let fmt_end = id_end.checked_add(fmt_len).ok_or(ArenaError::OutOfBounds(id_u32))?;
                    if fmt_end > bytes_slab.len() {
                        return Err(ArenaError::OutOfBounds(id_u32));
                    }
                    std::str::from_utf8(&bytes_slab[id_off..id_end])
                        .map_err(|_| ArenaError::InvalidUtf8(id_u32))?;
                    std::str::from_utf8(&bytes_slab[id_end..fmt_end])
                        .map_err(|_| ArenaError::InvalidUtf8(id_u32))?;
                    depths[id] = 1;
                }
                TAG_LIST => {
                    let first = usize::try_from(payload).map_err(|_| ArenaError::OutOfBounds(id_u32))?;
                    let len = aux as usize;
                    let end = first.checked_add(len).ok_or(ArenaError::OutOfBounds(id_u32))?;
                    if end > child_total {
                        return Err(ArenaError::OutOfBounds(id_u32));
                    }
                    let mut max_child_depth = 0u32;
                    for i in first..end {
                        let child_id = read_u32_le(data, children_offset + i * CHILD_LEN);
                        if child_id >= node_count {
                            return Err(ArenaError::InvalidNodeId(child_id));
                        }
                        if child_id >= id_u32 {
                            return Err(ArenaError::NonTopologicalEdge {
                                parent: id_u32,
                                child: child_id,
                            });
                        }
                        let c = child_id as usize;
                        if is_composite_tag(tags[c]) {
                            if composite_referenced[c] {
                                return Err(ArenaError::SharedCompositeNode(child_id));
                            }
                            composite_referenced[c] = true;
                        }
                        if depths[c] > max_child_depth {
                            max_child_depth = depths[c];
                        }
                    }
                    let my_depth = max_child_depth + 1;
                    if my_depth > MAX_DEPTH {
                        return Err(ArenaError::DepthExceeded(id_u32));
                    }
                    depths[id] = my_depth;
                }
                TAG_MAP => {
                    let first = usize::try_from(payload).map_err(|_| ArenaError::OutOfBounds(id_u32))?;
                    let len = aux as usize;
                    let end = first.checked_add(len).ok_or(ArenaError::OutOfBounds(id_u32))?;
                    if end > entry_total {
                        return Err(ArenaError::OutOfBounds(id_u32));
                    }
                    let mut max_child_depth = 0u32;
                    let mut prev_key: Option<&str> = None;
                    for i in first..end {
                        let eoff = entries_offset + i * ENTRY_LEN;
                        let key_off = read_u32_le(data, eoff);
                        let key_len = read_u32_le(data, eoff + 4);
                        let val_node = read_u32_le(data, eoff + 8);
                        let key_slice =
                            checked_bytes_slice(bytes_slab, u64::from(key_off), key_len, id_u32)?;
                        let key = std::str::from_utf8(key_slice)
                            .map_err(|_| ArenaError::InvalidUtf8(id_u32))?;
                        if let Some(prev) = prev_key {
                            if prev >= key {
                                return Err(ArenaError::UnsortedOrDuplicateKey(id_u32));
                            }
                        }
                        prev_key = Some(key);

                        if val_node >= node_count {
                            return Err(ArenaError::InvalidNodeId(val_node));
                        }
                        if val_node >= id_u32 {
                            return Err(ArenaError::NonTopologicalEdge {
                                parent: id_u32,
                                child: val_node,
                            });
                        }
                        let c = val_node as usize;
                        if is_composite_tag(tags[c]) {
                            if composite_referenced[c] {
                                return Err(ArenaError::SharedCompositeNode(val_node));
                            }
                            composite_referenced[c] = true;
                        }
                        if depths[c] > max_child_depth {
                            max_child_depth = depths[c];
                        }
                    }
                    let my_depth = max_child_depth + 1;
                    if my_depth > MAX_DEPTH {
                        return Err(ArenaError::DepthExceeded(id_u32));
                    }
                    depths[id] = my_depth;
                }
                other => return Err(ArenaError::UnknownTag(other)),
            }
        }

        Ok(Self {
            data,
            root_node,
            node_count,
            children_offset,
            entries_offset,
            bytes_offset,
        })
    }

    /// Return the root value handle.
    pub fn root(&self) -> DatumRef<'a> {
        DatumRef {
            view: *self,
            node_id: self.root_node,
        }
    }

    /// Underlying validated byte slab.
    pub fn as_bytes(&self) -> &'a [u8] {
        self.data
    }

    /// Total number of nodes stored in the arena.
    pub fn node_count(&self) -> u32 {
        self.node_count
    }

    /// One-shot convenience: validate and materialize `bytes` into an owned [`Datum`].
    pub fn decode(bytes: &'a [u8]) -> Result<Datum, ArenaError> {
        Ok(Self::from_bytes(bytes)?.root().to_datum())
    }

    #[inline]
    fn node_raw(&self, node_id: u32) -> (u8, u32, u64) {
        let off = HEADER_LEN + (node_id as usize) * NODE_LEN;
        (
            self.data[off],
            read_u32_le(self.data, off + 4),
            read_u64_le(self.data, off + 8),
        )
    }

    #[inline]
    fn bytes_slice(&self, off: usize, len: usize) -> &'a [u8] {
        let start = self.bytes_offset + off;
        &self.data[start..start + len]
    }

    #[inline]
    fn str_slice(&self, off: usize, len: usize) -> &'a str {
        std::str::from_utf8(self.bytes_slice(off, len)).unwrap_or("")
    }

    #[inline]
    fn child_id(&self, index: usize) -> u32 {
        read_u32_le(self.data, self.children_offset + index * CHILD_LEN)
    }

    #[inline]
    fn entry_raw(&self, index: usize) -> (&'a str, u32) {
        let off = self.entries_offset + index * ENTRY_LEN;
        let key_off = read_u32_le(self.data, off) as usize;
        let key_len = read_u32_le(self.data, off + 4) as usize;
        let val_node = read_u32_le(self.data, off + 8);
        (self.str_slice(key_off, key_len), val_node)
    }
}

fn checked_bytes_slice<'a>(
    bytes_slab: &'a [u8],
    offset: u64,
    len: u32,
    node_id: u32,
) -> Result<&'a [u8], ArenaError> {
    let start = usize::try_from(offset).map_err(|_| ArenaError::OutOfBounds(node_id))?;
    let end = start
        .checked_add(len as usize)
        .ok_or(ArenaError::OutOfBounds(node_id))?;
    if end > bytes_slab.len() {
        return Err(ArenaError::OutOfBounds(node_id));
    }
    Ok(&bytes_slab[start..end])
}

/// Zero-copy handle to a single value inside a validated [`DatumArenaView`].
#[derive(Clone, Copy)]
pub struct DatumRef<'a> {
    view: DatumArenaView<'a>,
    node_id: u32,
}

impl<'a> fmt::Debug for DatumRef<'a> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("DatumRef")
            .field("node_id", &self.node_id)
            .field("kind", &self.kind())
            .finish()
    }
}

impl<'a> DatumRef<'a> {
    pub fn kind(&self) -> DatumKind {
        let (tag, _, _) = self.view.node_raw(self.node_id);
        match tag {
            TAG_NULL => DatumKind::Null,
            TAG_BOOL => DatumKind::Bool,
            TAG_INT_SIGNED | TAG_INT_UNSIGNED | TAG_INT_BIG => DatumKind::Integer,
            TAG_FLOAT => DatumKind::Float,
            TAG_TEXT => DatumKind::Text,
            TAG_BYTES => DatumKind::Bytes,
            TAG_REF_CAPABILITY | TAG_REF_VALUE => DatumKind::Reference,
            TAG_LIST => DatumKind::List,
            TAG_MAP => DatumKind::Map,
            _ => DatumKind::Null,
        }
    }

    pub fn is_null(&self) -> bool {
        self.view.node_raw(self.node_id).0 == TAG_NULL
    }

    pub fn as_bool(&self) -> Option<bool> {
        let (tag, _, payload) = self.view.node_raw(self.node_id);
        (tag == TAG_BOOL).then_some(payload != 0)
    }

    pub fn as_i64(&self) -> Option<i64> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        match tag {
            TAG_INT_SIGNED => Some(payload as i64),
            TAG_INT_UNSIGNED => i64::try_from(payload).ok(),
            TAG_INT_BIG => self.view.str_slice(payload as usize, aux as usize).parse().ok(),
            _ => None,
        }
    }

    pub fn as_u64(&self) -> Option<u64> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        match tag {
            TAG_INT_UNSIGNED => Some(payload),
            TAG_INT_SIGNED => u64::try_from(payload as i64).ok(),
            TAG_INT_BIG => self.view.str_slice(payload as usize, aux as usize).parse().ok(),
            _ => None,
        }
    }

    pub fn as_integer(&self) -> Option<Integer> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        match tag {
            TAG_INT_SIGNED => Some(Integer::from(payload as i64)),
            TAG_INT_UNSIGNED => Some(Integer::from(payload)),
            TAG_INT_BIG => Integer::parse(self.view.str_slice(payload as usize, aux as usize)),
            _ => None,
        }
    }

    pub fn as_f64(&self) -> Option<f64> {
        let (tag, _, payload) = self.view.node_raw(self.node_id);
        (tag == TAG_FLOAT).then(|| f64::from_bits(payload))
    }

    pub fn as_str(&self) -> Option<&'a str> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        (tag == TAG_TEXT).then(|| self.view.str_slice(payload as usize, aux as usize))
    }

    pub fn as_bytes(&self) -> Option<&'a [u8]> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        (tag == TAG_BYTES).then(|| self.view.bytes_slice(payload as usize, aux as usize))
    }

    pub fn as_capability(&self) -> Option<u32> {
        let (tag, aux, _) = self.view.node_raw(self.node_id);
        (tag == TAG_REF_CAPABILITY).then_some(aux)
    }

    pub fn as_ref_value(&self) -> Option<(&'a str, &'a str)> {
        let (tag, fmt_len, payload) = self.view.node_raw(self.node_id);
        if tag != TAG_REF_VALUE {
            return None;
        }
        let id_off = (payload & 0xFFFF_FFFF) as usize;
        let id_len = (payload >> 32) as usize;
        let identity = self.view.str_slice(id_off, id_len);
        let format = self.view.str_slice(id_off + id_len, fmt_len as usize);
        Some((identity, format))
    }

    pub fn list_len(&self) -> Option<usize> {
        let (tag, aux, _) = self.view.node_raw(self.node_id);
        (tag == TAG_LIST).then_some(aux as usize)
    }

    pub fn list_get(&self, index: usize) -> Option<DatumRef<'a>> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        if tag != TAG_LIST || index >= aux as usize {
            return None;
        }
        let child = self.view.child_id(payload as usize + index);
        Some(DatumRef {
            view: self.view,
            node_id: child,
        })
    }

    pub fn iter_list(&self) -> Option<ListIter<'a>> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        if tag != TAG_LIST {
            return None;
        }
        let start = payload as usize;
        Some(ListIter {
            view: self.view,
            index: start,
            end: start + aux as usize,
        })
    }

    pub fn map_len(&self) -> Option<usize> {
        let (tag, aux, _) = self.view.node_raw(self.node_id);
        (tag == TAG_MAP).then_some(aux as usize)
    }

    /// Look up `key` in a map via $O(\log n)$ binary search without allocating.
    pub fn get(&self, key: &str) -> Option<DatumRef<'a>> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        if tag != TAG_MAP {
            return None;
        }
        let base = payload as usize;
        let mut lo = 0usize;
        let mut hi = aux as usize;
        while lo < hi {
            let mid = lo + (hi - lo) / 2;
            let (entry_key, val_node) = self.view.entry_raw(base + mid);
            match entry_key.cmp(key) {
                std::cmp::Ordering::Equal => {
                    return Some(DatumRef {
                        view: self.view,
                        node_id: val_node,
                    });
                }
                std::cmp::Ordering::Less => lo = mid + 1,
                std::cmp::Ordering::Greater => hi = mid,
            }
        }
        None
    }

    pub fn iter_map(&self) -> Option<MapIter<'a>> {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        if tag != TAG_MAP {
            return None;
        }
        let start = payload as usize;
        Some(MapIter {
            view: self.view,
            index: start,
            end: start + aux as usize,
        })
    }

    /// Materialize this handle and its subtree into an owned [`Datum`].
    pub fn to_datum(&self) -> Datum {
        let (tag, aux, payload) = self.view.node_raw(self.node_id);
        match tag {
            TAG_NULL => Datum::Null,
            TAG_BOOL => Datum::Bool(payload != 0),
            TAG_INT_SIGNED => Datum::Integer(Integer::from(payload as i64)),
            TAG_INT_UNSIGNED => Datum::Integer(Integer::from(payload)),
            TAG_INT_BIG => {
                let text = self.view.str_slice(payload as usize, aux as usize);
                Datum::Integer(Integer::parse(text).expect("validated IntBig"))
            }
            TAG_FLOAT => Datum::Float(f64::from_bits(payload)),
            TAG_TEXT => Datum::Text(self.view.str_slice(payload as usize, aux as usize).to_owned()),
            TAG_BYTES => Datum::Bytes(self.view.bytes_slice(payload as usize, aux as usize).to_vec()),
            TAG_REF_CAPABILITY => Datum::Reference(Reference::Capability(aux)),
            TAG_REF_VALUE => {
                let (identity, format) = self.as_ref_value().expect("validated RefValue");
                Datum::Reference(Reference::Value {
                    identity: identity.to_owned(),
                    format: format.to_owned(),
                })
            }
            TAG_LIST => {
                let mut out = Vec::with_capacity(aux as usize);
                if let Some(iter) = self.iter_list() {
                    for item in iter {
                        out.push(item.to_datum());
                    }
                }
                Datum::List(out)
            }
            TAG_MAP => {
                let mut out = BTreeMap::new();
                if let Some(iter) = self.iter_map() {
                    for (k, v) in iter {
                        out.insert(k.to_owned(), v.to_datum());
                    }
                }
                Datum::Map(out)
            }
            _ => Datum::Null,
        }
    }
}

/// Zero-copy iterator over a `List` node's children.
#[derive(Clone, Copy)]
pub struct ListIter<'a> {
    view: DatumArenaView<'a>,
    index: usize,
    end: usize,
}

impl<'a> Iterator for ListIter<'a> {
    type Item = DatumRef<'a>;

    fn next(&mut self) -> Option<Self::Item> {
        if self.index >= self.end {
            return None;
        }
        let child = self.view.child_id(self.index);
        self.index += 1;
        Some(DatumRef {
            view: self.view,
            node_id: child,
        })
    }

    fn size_hint(&self) -> (usize, Option<usize>) {
        let rem = self.end - self.index;
        (rem, Some(rem))
    }
}

impl<'a> ExactSizeIterator for ListIter<'a> {}

/// Zero-copy iterator over a `Map` node's `(key, value)` pairs in ascending key order.
#[derive(Clone, Copy)]
pub struct MapIter<'a> {
    view: DatumArenaView<'a>,
    index: usize,
    end: usize,
}

impl<'a> Iterator for MapIter<'a> {
    type Item = (&'a str, DatumRef<'a>);

    fn next(&mut self) -> Option<Self::Item> {
        if self.index >= self.end {
            return None;
        }
        let (key, val_node) = self.view.entry_raw(self.index);
        self.index += 1;
        Some((
            key,
            DatumRef {
                view: self.view,
                node_id: val_node,
            },
        ))
    }

    fn size_hint(&self) -> (usize, Option<usize>) {
        let rem = self.end - self.index;
        (rem, Some(rem))
    }
}

impl<'a> ExactSizeIterator for MapIter<'a> {}

impl Datum {
    /// Encode this value into a flat zero-copy [`DatumArenaView`] byte slab.
    pub fn to_arena(&self) -> Vec<u8> {
        DatumArenaBuilder::encode(self)
    }

    /// Validate and decode a `Datum` from a flat [`DatumArenaView`] byte slab.
    pub fn from_arena(bytes: &[u8]) -> Result<Datum, ArenaError> {
        DatumArenaView::decode(bytes)
    }
}
```

## Tests

The test suite verifies exact round-trip fidelity across every `Datum` variant
(comparing canonical CBOR bytes and raw float bit patterns), exercises the
direct builder and zero-copy `DatumRef` API, tests every validation refusal
path (including cycle and billion-laughs DAG bombs), and compares `DatumArena`
throughput against `serde_json` on a realistic 500-entry transcript payload.

<a name="chunk-arena-tests"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-tests`</sub>

```rust {#arena-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use std::time::Instant;

    fn assert_round_trip(datum: &Datum) {
        let bytes = datum.to_arena();
        let view = DatumArenaView::from_bytes(&bytes).expect("freshly built arena must validate");
        let decoded = view.root().to_datum();
        assert_eq!(
            datum.to_cbor(),
            decoded.to_cbor(),
            "canonical CBOR mismatch after arena round-trip for {datum:?}"
        );
    }

    #[test]
    fn round_trips_every_datum_variant_losslessly() {
        let mut big_map = BTreeMap::new();
        big_map.insert("null".to_owned(), Datum::Null);
        big_map.insert("bool_t".to_owned(), Datum::Bool(true));
        big_map.insert("bool_f".to_owned(), Datum::Bool(false));
        big_map.insert("int_zero".to_owned(), Datum::Integer(Integer::from(0i64)));
        big_map.insert("int_neg".to_owned(), Datum::Integer(Integer::from(-42i64)));
        big_map.insert("int_i64_min".to_owned(), Datum::Integer(Integer::from(i64::MIN)));
        big_map.insert("int_i64_max".to_owned(), Datum::Integer(Integer::from(i64::MAX)));
        big_map.insert("int_u64_max".to_owned(), Datum::Integer(Integer::from(u64::MAX)));
        big_map.insert(
            "int_big_pos".to_owned(),
            Datum::Integer(Integer::parse("1844674407370955161699999999999").unwrap()),
        );
        big_map.insert(
            "int_big_neg".to_owned(),
            Datum::Integer(Integer::parse("-92233720368547758090000000000").unwrap()),
        );
        big_map.insert("float_pos_zero".to_owned(), Datum::Float(0.0));
        big_map.insert("float_neg_zero".to_owned(), Datum::Float(-0.0));
        big_map.insert("float_normal".to_owned(), Datum::Float(3.141592653589793));
        big_map.insert("float_subnormal".to_owned(), Datum::Float(5.960464477539063e-8));
        big_map.insert("float_inf".to_owned(), Datum::Float(f64::INFINITY));
        big_map.insert("float_neg_inf".to_owned(), Datum::Float(f64::NEG_INFINITY));
        big_map.insert("float_nan".to_owned(), Datum::Float(f64::NAN));
        big_map.insert("text_empty".to_owned(), Datum::Text(String::new()));
        big_map.insert("text_utf8".to_owned(), Datum::Text("héllo 🌍 日本語".to_owned()));
        big_map.insert("bytes_empty".to_owned(), Datum::Bytes(Vec::new()));
        big_map.insert("bytes_raw".to_owned(), Datum::Bytes(vec![0, 1, 127, 128, 255]));
        big_map.insert(
            "ref_value".to_owned(),
            Datum::Reference(Reference::Value {
                identity: "blake3:deadbeef".to_owned(),
                format: "x0k/plan-seed".to_owned(),
            }),
        );
        big_map.insert(
            "ref_cap".to_owned(),
            Datum::Reference(Reference::Capability(7)),
        );
        big_map.insert("empty_list".to_owned(), Datum::List(Vec::new()));
        big_map.insert("empty_map".to_owned(), Datum::Map(BTreeMap::new()));
        big_map.insert(
            "nested_list".to_owned(),
            Datum::List(vec![
                Datum::Text("a".to_owned()),
                Datum::List(vec![Datum::Integer(1i64.into()), Datum::Bool(false)]),
            ]),
        );

        let root = Datum::Map(big_map);
        assert_round_trip(&root);

        // Verify exact bit preservation for -0.0 and NaN, and zero-copy getters.
        let bytes = root.to_arena();
        let view = DatumArenaView::from_bytes(&bytes).unwrap();
        let r = view.root();
        assert_eq!(r.kind(), DatumKind::Map);
        assert_eq!(r.get("float_neg_zero").unwrap().as_f64().unwrap().to_bits(), (-0.0f64).to_bits());
        assert!(r.get("float_nan").unwrap().as_f64().unwrap().is_nan());
        assert_eq!(r.get("int_u64_max").unwrap().as_u64(), Some(u64::MAX));
        assert_eq!(r.get("int_u64_max").unwrap().as_i64(), None);
        assert_eq!(r.get("int_neg").unwrap().as_i64(), Some(-42));
        assert_eq!(r.get("int_neg").unwrap().as_u64(), None);
        assert_eq!(r.get("text_utf8").unwrap().as_str(), Some("héllo 🌍 日本語"));
        assert_eq!(r.get("bytes_raw").unwrap().as_bytes(), Some(&[0, 1, 127, 128, 255][..]));
        assert_eq!(
            r.get("ref_value").unwrap().as_ref_value(),
            Some(("blake3:deadbeef", "x0k/plan-seed"))
        );
        assert_eq!(r.get("ref_cap").unwrap().as_capability(), Some(7));
        assert!(r.get("missing_key").is_none());
    }

    #[test]
    fn direct_builder_sorts_dedups_and_reuses_buffers() {
        let mut builder = DatumArenaBuilder::with_capacity(16, 128);
        let mut buf = Vec::new();

        // First frame: unsorted keys with duplicate (last write wins).
        let a = builder.i64(1);
        let b = builder.i64(2);
        let c = builder.text("hello");
        let list = builder.list(&[a, b]);
        let root = builder.map(&[("z", c), ("a", a), ("a", b), ("items", list)]);
        builder.finish_into(root, &mut buf);

        let view = DatumArenaView::from_bytes(&buf).unwrap();
        assert_eq!(view.root().map_len(), Some(3));
        assert_eq!(view.root().get("a").unwrap().as_i64(), Some(2));
        assert_eq!(view.root().get("z").unwrap().as_str(), Some("hello"));
        let items: Vec<i64> = view
            .root()
            .get("items")
            .unwrap()
            .iter_list()
            .unwrap()
            .map(|n| n.as_i64().unwrap())
            .collect();
        assert_eq!(items, vec![1, 2]);

        // Second frame reusing the same builder & output Vec.
        builder.clear();
        let next_root = builder.text("reused");
        builder.finish_into(next_root, &mut buf);
        let view2 = DatumArenaView::from_bytes(&buf).unwrap();
        assert_eq!(view2.root().as_str(), Some("reused"));
    }

    #[test]
    fn validator_refuses_corrupt_cyclic_and_dag_bomb_buffers() {
        // Truncated
        assert_eq!(DatumArenaView::from_bytes(&[0u8; 10]).unwrap_err(), ArenaError::Truncated);

        // Bad magic
        let mut buf = Datum::Null.to_arena();
        buf[0] = b'Z';
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::BadMagic);

        // Unsupported version
        let mut buf = Datum::Null.to_arena();
        buf[4..6].copy_from_slice(&2u16.to_le_bytes());
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::UnsupportedVersion(2));

        // Non-zero flags
        let mut buf = Datum::Null.to_arena();
        buf[6..8].copy_from_slice(&1u16.to_le_bytes());
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::NonZeroFlags(1));

        // Trailing bytes
        let mut buf = Datum::Null.to_arena();
        buf.push(0);
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::TrailingBytes);

        // Unknown tag
        let mut buf = Datum::Null.to_arena();
        buf[HEADER_LEN] = 99;
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::UnknownTag(99));

        // Invalid bool payload
        let mut buf = Datum::Bool(true).to_arena();
        buf[HEADER_LEN + 8..HEADER_LEN + 16].copy_from_slice(&2u64.to_le_bytes());
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::InvalidBool(2));

        // Invalid UTF-8 in text
        let mut buf = Datum::Text("abc".to_owned()).to_arena();
        let last = buf.len() - 1;
        buf[last] = 0xFF;
        assert_eq!(DatumArenaView::from_bytes(&buf).unwrap_err(), ArenaError::InvalidUtf8(0));

        // Self-cycle / non-topological edge (list node 0 referencing itself)
        let mut buf = Datum::List(vec![Datum::Null]).to_arena();
        // Node 0 is Null, Node 1 is List referencing child 0. Patch child 0 -> 1 (self-cycle).
        let children_off = read_u32_le(&buf, 16) as usize;
        buf[children_off..children_off + 4].copy_from_slice(&1u32.to_le_bytes());
        assert_eq!(
            DatumArenaView::from_bytes(&buf).unwrap_err(),
            ArenaError::NonTopologicalEdge { parent: 1, child: 1 }
        );

        // Billion-laughs DAG bomb: list referencing the same inner list twice.
        let mut builder = DatumArenaBuilder::new();
        let leaf = builder.i64(1);
        let inner = builder.list(&[leaf]);
        let bomb = builder.list(&[inner, inner]);
        let bomb_bytes = builder.finish(bomb);
        assert_eq!(
            DatumArenaView::from_bytes(&bomb_bytes).unwrap_err(),
            ArenaError::SharedCompositeNode(inner.index())
        );

        // Unsorted map keys: build a 2-key map ("a", "b") and swap its two 12-byte entries.
        let mut m = BTreeMap::new();
        m.insert("a".to_owned(), Datum::Null);
        m.insert("b".to_owned(), Datum::Null);
        let mut buf = Datum::Map(m).to_arena();
        let entries_off = read_u32_le(&buf, 20) as usize;
        let first_entry: [u8; ENTRY_LEN] = buf[entries_off..entries_off + ENTRY_LEN].try_into().unwrap();
        let second_entry: [u8; ENTRY_LEN] = buf[entries_off + ENTRY_LEN..entries_off + 2 * ENTRY_LEN]
            .try_into()
            .unwrap();
        buf[entries_off..entries_off + ENTRY_LEN].copy_from_slice(&second_entry);
        buf[entries_off + ENTRY_LEN..entries_off + 2 * ENTRY_LEN].copy_from_slice(&first_entry);
        assert_eq!(
            DatumArenaView::from_bytes(&buf).unwrap_err(),
            ArenaError::UnsortedOrDuplicateKey(2)
        );

        // Depth limit exceeded (257 nested lists)
        let mut builder = DatumArenaBuilder::new();
        let mut cur = builder.null();
        for _ in 0..MAX_DEPTH {
            cur = builder.list(&[cur]);
        }
        let deep = builder.finish(cur);
        assert!(matches!(
            DatumArenaView::from_bytes(&deep).unwrap_err(),
            ArenaError::DepthExceeded(_)
        ));
    }

    #[test]
    fn benchmark_500_entry_transcript_vs_json() {
        let mut entries = Vec::with_capacity(500);
        for i in 0..500usize {
            let mut body = BTreeMap::new();
            body.insert("text".to_owned(), Datum::Text(format!(
                "Assistant response line {i}: verifying zero-copy DatumArena performance across WASM linear memory."
            )));
            body.insert("status".to_owned(), Datum::Text("complete".to_owned()));
            body.insert("input_tokens".to_owned(), Datum::Integer((i as i64 * 13).into()));
            body.insert("output_tokens".to_owned(), Datum::Integer((i as i64 * 7).into()));

            let mut entry = BTreeMap::new();
            entry.insert("id".to_owned(), Datum::Text(format!("entry-{i:04}")));
            entry.insert(
                "kind".to_owned(),
                Datum::Text(if i % 3 == 0 { "user" } else { "assistant" }.to_owned()),
            );
            entry.insert("seq".to_owned(), Datum::Integer((i as i64).into()));
            entry.insert("body".to_owned(), Datum::Map(body));
            entries.push(Datum::Map(entry));
        }
        let mut root = BTreeMap::new();
        root.insert("session_id".to_owned(), Datum::Text("sess-bench-500".to_owned()));
        root.insert("entries".to_owned(), Datum::List(entries));
        let payload = Datum::Map(root);

        let iters = 20;

        // Warmup + measure DatumArena encode -> validate -> zero-copy walk
        let mut arena_builder = DatumArenaBuilder::with_capacity(4096, 131072);
        let mut arena_buf = Vec::with_capacity(131072);
        let mut arena_checksum = 0usize;
        let t_arena = Instant::now();
        for _ in 0..iters {
            arena_builder.clear();
            let root_id = arena_builder.encode_datum(&payload);
            arena_builder.finish_into(root_id, &mut arena_buf);
            let view = DatumArenaView::from_bytes(&arena_buf).unwrap();
            for item in view.root().get("entries").unwrap().iter_list().unwrap() {
                arena_checksum += item.get("body").unwrap().get("text").unwrap().as_str().unwrap().len();
            }
        }
        let arena_us = t_arena.elapsed().as_micros();

        // Warmup + measure serde_json encode -> parse -> walk
        let mut json_checksum = 0usize;
        let t_json = Instant::now();
        for _ in 0..iters {
            let json_val = payload.to_json().unwrap();
            let json_bytes = serde_json::to_vec(&json_val).unwrap();
            let parsed_val: serde_json::Value = serde_json::from_slice(&json_bytes).unwrap();
            let parsed = Datum::from_json(&parsed_val);
            if let Datum::Map(map) = &parsed {
                if let Some(Datum::List(list)) = map.get("entries") {
                    for item in list {
                        if let Datum::Map(em) = item {
                            if let Some(Datum::Map(bm)) = em.get("body") {
                                if let Some(Datum::Text(t)) = bm.get("text") {
                                    json_checksum += t.len();
                                }
                            }
                        }
                    }
                }
            }
        }
        let json_us = t_json.elapsed().as_micros();

        assert_eq!(arena_checksum, json_checksum);
        assert!(
            arena_us < json_us,
            "expected DatumArena ({arena_us}us, {} bytes) to beat serde_json ({json_us}us) on 500-entry transcript",
            arena_buf.len()
        );
    }

    #[test]
    fn encode_json_encode_ref_and_serde_from_datum_ref_round_trip() {
        #[derive(Debug, PartialEq, serde::Serialize, serde::Deserialize)]
        enum Kind {
            Unit,
            Tagged { count: u32, weight: f64 },
        }
        #[derive(Debug, PartialEq, serde::Serialize, serde::Deserialize)]
        struct Sample {
            name: String,
            #[serde(default)]
            flag: bool,
            opt: Option<String>,
            kind: Kind,
            items: Vec<Kind>,
        }

        let sample = Sample {
            name: "rail/0".into(),
            flag: true,
            opt: Some("active".into()),
            kind: Kind::Tagged {
                count: 7,
                weight: 2.0,
            },
            items: vec![Kind::Unit, Kind::Tagged { count: 1, weight: 0.5 }],
        };
        let json = serde_json::to_value(&sample).unwrap();

        let mut b1 = DatumArenaBuilder::new();
        let r1 = b1.encode_json(&json);
        let bytes1 = b1.finish(r1);
        let view1 = DatumArenaView::from_bytes(&bytes1).unwrap();

        let decoded: Sample = from_datum_ref(view1.root()).expect("deserialize Sample");
        assert_eq!(decoded, sample);

        let mut b2 = DatumArenaBuilder::new();
        let r2 = b2.encode_ref(view1.root());
        let bytes2 = b2.finish(r2);
        let view2 = DatumArenaView::from_bytes(&bytes2).unwrap();
        assert_eq!(view2.root().to_datum(), view1.root().to_datum());
        let decoded2: Sample = from_datum_ref(view2.root()).expect("deserialize Sample 2");
        assert_eq!(decoded2, sample);

        let mut b3 = DatumArenaBuilder::new();
        let r3 = b3.encode_ref(view2.root());
        let bytes3 = b3.finish(r3);
        assert_eq!(bytes2, bytes3, "canonical sorted encode_ref is idempotent");
    }
}
```

## Zero-copy `serde` deserialization from `DatumRef`

Consumers that already hold a `#[derive(serde::Deserialize)]` boundary type can
decode directly from a borrowed `DatumRef<'de>` without materializing an
intermediate `Datum` or `serde_json::Value` tree. String and byte visitors
borrow straight out of the validated arena byte slab.

<a name="chunk-arena-serde"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-serde`</sub>

```rust {#arena-serde}
/// Error returned when deserializing a `serde::Deserialize` value directly from
/// a [`DatumRef`].
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ArenaDeError(pub String);

impl fmt::Display for ArenaDeError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

impl std::error::Error for ArenaDeError {}

impl serde::de::Error for ArenaDeError {
    fn custom<T: fmt::Display>(msg: T) -> Self {
        Self(msg.to_string())
    }
}

/// Deserialize any `T: serde::Deserialize<'de>` directly from a borrowed
/// [`DatumRef<'de>`] without allocating intermediate [`Datum`] or
/// `serde_json::Value` trees.
pub fn from_datum_ref<'de, T: serde::Deserialize<'de>>(
    value: DatumRef<'de>,
) -> Result<T, ArenaDeError> {
    T::deserialize(value)
}

struct ArenaSeqAccess<'de> {
    iter: ListIter<'de>,
}

impl<'de> serde::de::SeqAccess<'de> for ArenaSeqAccess<'de> {
    type Error = ArenaDeError;

    fn next_element_seed<T: serde::de::DeserializeSeed<'de>>(
        &mut self,
        seed: T,
    ) -> Result<Option<T::Value>, Self::Error> {
        match self.iter.next() {
            Some(item) => seed.deserialize(item).map(Some),
            None => Ok(None),
        }
    }

    fn size_hint(&self) -> Option<usize> {
        Some(self.iter.len())
    }
}

struct ArenaMapAccess<'de> {
    iter: MapIter<'de>,
    pending: Option<DatumRef<'de>>,
}

impl<'de> serde::de::MapAccess<'de> for ArenaMapAccess<'de> {
    type Error = ArenaDeError;

    fn next_key_seed<K: serde::de::DeserializeSeed<'de>>(
        &mut self,
        seed: K,
    ) -> Result<Option<K::Value>, Self::Error> {
        match self.iter.next() {
            Some((k, v)) => {
                self.pending = Some(v);
                seed.deserialize(serde::de::value::BorrowedStrDeserializer::<ArenaDeError>::new(k))
                    .map(Some)
            }
            None => Ok(None),
        }
    }

    fn next_value_seed<V: serde::de::DeserializeSeed<'de>>(
        &mut self,
        seed: V,
    ) -> Result<V::Value, Self::Error> {
        let val = self
            .pending
            .take()
            .ok_or_else(|| ArenaDeError("map value requested without key".into()))?;
        seed.deserialize(val)
    }

    fn size_hint(&self) -> Option<usize> {
        Some(self.iter.len())
    }
}

struct ArenaEnumAccess<'de> {
    variant: &'de str,
    value: Option<DatumRef<'de>>,
}

impl<'de> serde::de::EnumAccess<'de> for ArenaEnumAccess<'de> {
    type Error = ArenaDeError;
    type Variant = ArenaVariantAccess<'de>;

    fn variant_seed<V: serde::de::DeserializeSeed<'de>>(
        self,
        seed: V,
    ) -> Result<(V::Value, Self::Variant), Self::Error> {
        let val = seed.deserialize(serde::de::value::BorrowedStrDeserializer::<ArenaDeError>::new(
            self.variant,
        ))?;
        Ok((val, ArenaVariantAccess { value: self.value }))
    }
}

struct ArenaVariantAccess<'de> {
    value: Option<DatumRef<'de>>,
}

impl<'de> serde::de::VariantAccess<'de> for ArenaVariantAccess<'de> {
    type Error = ArenaDeError;

    fn unit_variant(self) -> Result<(), Self::Error> {
        match self.value {
            None => Ok(()),
            Some(v) if v.is_null() => Ok(()),
            Some(_) => Err(ArenaDeError("expected unit variant".into())),
        }
    }

    fn newtype_variant_seed<T: serde::de::DeserializeSeed<'de>>(
        self,
        seed: T,
    ) -> Result<T::Value, Self::Error> {
        let val = self
            .value
            .ok_or_else(|| ArenaDeError("expected newtype variant value".into()))?;
        seed.deserialize(val)
    }

    fn tuple_variant<V: serde::de::Visitor<'de>>(
        self,
        _len: usize,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        let val = self
            .value
            .ok_or_else(|| ArenaDeError("expected tuple variant value".into()))?;
        serde::Deserializer::deserialize_seq(val, visitor)
    }

    fn struct_variant<V: serde::de::Visitor<'de>>(
        self,
        _fields: &'static [&'static str],
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        let val = self
            .value
            .ok_or_else(|| ArenaDeError("expected struct variant value".into()))?;
        serde::Deserializer::deserialize_map(val, visitor)
    }
}

impl<'de> serde::Deserializer<'de> for DatumRef<'de> {
    type Error = ArenaDeError;

    fn deserialize_any<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.kind() {
            DatumKind::Null => visitor.visit_unit(),
            DatumKind::Bool => visitor.visit_bool(self.as_bool().unwrap_or(false)),
            DatumKind::Integer => {
                if let Some(i) = self.as_i64() {
                    visitor.visit_i64(i)
                } else if let Some(u) = self.as_u64() {
                    visitor.visit_u64(u)
                } else {
                    Err(ArenaDeError("integer out of 64-bit serde range".into()))
                }
            }
            DatumKind::Float => visitor.visit_f64(self.as_f64().unwrap_or(0.0)),
            DatumKind::Text => visitor.visit_borrowed_str(self.as_str().unwrap_or("")),
            DatumKind::Bytes => visitor.visit_borrowed_bytes(self.as_bytes().unwrap_or(&[])),
            DatumKind::List => {
                let iter = self
                    .iter_list()
                    .ok_or_else(|| ArenaDeError("expected list".into()))?;
                visitor.visit_seq(ArenaSeqAccess { iter })
            }
            DatumKind::Map => {
                let iter = self
                    .iter_map()
                    .ok_or_else(|| ArenaDeError("expected map".into()))?;
                visitor.visit_map(ArenaMapAccess {
                    iter,
                    pending: None,
                })
            }
            DatumKind::Reference => {
                Err(ArenaDeError("Datum reference cannot deserialize as plain serde value".into()))
            }
        }
    }

    fn deserialize_bool<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.as_bool() {
            Some(b) => visitor.visit_bool(b),
            None => Err(ArenaDeError(format!("expected bool, got {:?}", self.kind()))),
        }
    }

    fn deserialize_i8<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_i64(visitor)
    }

    fn deserialize_i16<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_i64(visitor)
    }

    fn deserialize_i32<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_i64(visitor)
    }

    fn deserialize_i64<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        if let Some(i) = self.as_i64() {
            visitor.visit_i64(i)
        } else if let Some(u) = self.as_u64() {
            visitor.visit_u64(u)
        } else {
            Err(ArenaDeError(format!("expected integer, got {:?}", self.kind())))
        }
    }

    fn deserialize_u8<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_u64(visitor)
    }

    fn deserialize_u16<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_u64(visitor)
    }

    fn deserialize_u32<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_u64(visitor)
    }

    fn deserialize_u64<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        if let Some(u) = self.as_u64() {
            visitor.visit_u64(u)
        } else if let Some(i) = self.as_i64() {
            visitor.visit_i64(i)
        } else {
            Err(ArenaDeError(format!("expected unsigned integer, got {:?}", self.kind())))
        }
    }

    fn deserialize_f32<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_f64(visitor)
    }

    fn deserialize_f64<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        if let Some(f) = self.as_f64() {
            visitor.visit_f64(f)
        } else if let Some(i) = self.as_i64() {
            visitor.visit_f64(i as f64)
        } else if let Some(u) = self.as_u64() {
            visitor.visit_f64(u as f64)
        } else {
            Err(ArenaDeError(format!("expected float, got {:?}", self.kind())))
        }
    }

    fn deserialize_char<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_str(visitor)
    }

    fn deserialize_str<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.as_str() {
            Some(s) => visitor.visit_borrowed_str(s),
            None => Err(ArenaDeError(format!("expected string, got {:?}", self.kind()))),
        }
    }

    fn deserialize_string<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_str(visitor)
    }

    fn deserialize_bytes<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.as_bytes() {
            Some(b) => visitor.visit_borrowed_bytes(b),
            None => self.deserialize_seq(visitor),
        }
    }

    fn deserialize_byte_buf<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        self.deserialize_bytes(visitor)
    }

    fn deserialize_option<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        if self.is_null() {
            visitor.visit_none()
        } else {
            visitor.visit_some(self)
        }
    }

    fn deserialize_unit<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        if self.is_null() {
            visitor.visit_unit()
        } else {
            Err(ArenaDeError(format!("expected null, got {:?}", self.kind())))
        }
    }

    fn deserialize_unit_struct<V: serde::de::Visitor<'de>>(
        self,
        _name: &'static str,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        self.deserialize_unit(visitor)
    }

    fn deserialize_newtype_struct<V: serde::de::Visitor<'de>>(
        self,
        _name: &'static str,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        visitor.visit_newtype_struct(self)
    }

    fn deserialize_seq<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.iter_list() {
            Some(iter) => visitor.visit_seq(ArenaSeqAccess { iter }),
            None => Err(ArenaDeError(format!("expected list, got {:?}", self.kind()))),
        }
    }

    fn deserialize_tuple<V: serde::de::Visitor<'de>>(
        self,
        _len: usize,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        self.deserialize_seq(visitor)
    }

    fn deserialize_tuple_struct<V: serde::de::Visitor<'de>>(
        self,
        _name: &'static str,
        _len: usize,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        self.deserialize_seq(visitor)
    }

    fn deserialize_map<V: serde::de::Visitor<'de>>(self, visitor: V) -> Result<V::Value, Self::Error> {
        match self.iter_map() {
            Some(iter) => visitor.visit_map(ArenaMapAccess {
                iter,
                pending: None,
            }),
            None => Err(ArenaDeError(format!("expected map, got {:?}", self.kind()))),
        }
    }

    fn deserialize_struct<V: serde::de::Visitor<'de>>(
        self,
        _name: &'static str,
        _fields: &'static [&'static str],
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        self.deserialize_map(visitor)
    }

    fn deserialize_enum<V: serde::de::Visitor<'de>>(
        self,
        _name: &'static str,
        _variants: &'static [&'static str],
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        if let Some(variant) = self.as_str() {
            return visitor.visit_enum(ArenaEnumAccess {
                variant,
                value: None,
            });
        }
        if let Some(mut iter) = self.iter_map() {
            let (variant, value) = iter
                .next()
                .ok_or_else(|| ArenaDeError("empty map for enum variant".into()))?;
            if iter.next().is_some() {
                return Err(ArenaDeError("multi-key map for enum variant".into()));
            }
            return visitor.visit_enum(ArenaEnumAccess {
                variant,
                value: Some(value),
            });
        }
        Err(ArenaDeError(format!(
            "expected string or single-entry map for enum, got {:?}",
            self.kind()
        )))
    }

    fn deserialize_identifier<V: serde::de::Visitor<'de>>(
        self,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        self.deserialize_str(visitor)
    }

    fn deserialize_ignored_any<V: serde::de::Visitor<'de>>(
        self,
        visitor: V,
    ) -> Result<V::Value, Self::Error> {
        visitor.visit_unit()
    }
}
```

## Module root

<a name="chunk-arena-module"></a><sub>[`src/arena.rs`](../../crates/x0k-datum/src/arena.rs) · `#arena-module` · assembles [arena-constants](#chunk-arena-constants) · [arena-builder](#chunk-arena-builder) · [arena-view](#chunk-arena-view) · [arena-serde](#chunk-arena-serde) · [arena-tests](#chunk-arena-tests)</sub>

```rust {#arena-module}
//! Flat, zero-copy binary slab for [`crate::Datum`] values.
//!
//! `@generated` from `corpora/x0k/implementation/platform/datum-arena.md`.

<<arena-constants>>

<<arena-builder>>

<<arena-view>>

<<arena-serde>>

<<arena-tests>>
```
