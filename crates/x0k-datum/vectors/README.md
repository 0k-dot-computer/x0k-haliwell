# The x0k-datum conformance vectors

These files say what an implementation of the value model must do: the exact
bytes of each value's one canonical CBOR encoding, the input it must refuse,
and what a shape takes and refuses. Any implementation, in any language, runs
the same files. x0k's run is `tests/suite/conformance.rs`:
`cargo test -p x0k-datum --test suite conformance`.

Each file holds the vectors for one check:

- `clause`: the part of the contract the vectors hold to;
- `check`: what an implementation does with each vector's input;
- `about`: the claim;
- `vectors`: each a `name`, an `input` and the `expect`ed answer.

| File | Check | What it holds |
|---|---|---|
| `cbor-values.json` | `cbor.decode` | values with their exact canonical bytes |
| `cbor-refusals.json` | `cbor.decode` | input spelled one wrong way, and the byte refused |
| `shape-check.json` | `shape.check` | values a shape takes, and the place one misfits |
| `shape-read.json` | `shape.read` | shapes the language refuses to build, and where |
| `json-values.json` | `json.spell` | values with their JSON spelling, and JSON a reader takes |

## The checks

**`cbor.decode`.** Decode `input.bytes` (hex). When `expect` names a `value`,
the bytes decode to that value, and encoding that value gives `input.bytes`
back, byte for byte. Run both directions: a decoder that accepts and an
encoder that writes the same bytes are separate claims. When `expect` names
`refused`, decoding refuses the bytes, and `at` is the offset of the byte where
the input stops being some value's encoding. A value nested deeper than 256
lists or maps is refused, not read.

**`shape.check`.** Read `input.shape` as a shape and compile it for
`input.use`: `argument`, `answer` or `stored`, which decides whether a struct or
an enum that does not say is open. Check the value against it: `input.value`
in the JSON view below, or, when the vector has `input.value_cbor`, the value
those canonical bytes encode. The answer is `{"fits": true}` or
`{"misfit": {"at", "fails"}}`, where `at` is the place in the value, a path like
`$.children[0].name`.

**`shape.read`.** Read and compile `input.shape` for `input.use`. The answer is
`{"compiles": true}` or `{"refused": {"at", "why"}}`. A fault in how the shape
is written names a path into its spelling (`$.fields.a`). One found when the
shape is compiled names a path into the values it would check (`$.move`).
A default that does not fit its field is the exception: it names the field in
words (`the field n`), so its vector compares only `why`.

**`json.spell`.** When `input.value` is given, write that value in the JSON
face's spelling (below); it must equal `expect.json`, and reading `expect.json`
must give back a value with the same canonical bytes. When `input.json` is
given, reading it must give `expect.value`: JSON a reader takes that no writer
writes, such as a tag whose content is malformed, which reads as a plain map.
Compare by canonical bytes, not by JSON equality, which holds `-0.0` equal to
`0.0`.

## Matching an answer

An expectation names one outcome (`value`, `refused`, `fits`, `misfit`,
`compiles`), and under it the fields it holds the answer to. A field it leaves
out is not compared.

The place, `at`, is what an implementation must agree on. `why` and `fails` are
x0k's words for the rule broken. x0k's own run compares them too, but another
implementation may word its refusals its own way.

## Spelling a value

JSON has one number type and no bytes, so a CBOR vector cannot write its value
as plain JSON. The `cbor.decode` vectors spell a value as a tagged JSON tree:

| Value | Spelled |
|---|---|
| null, true, false | `null`, `true`, `false` |
| text | a JSON string |
| a list | a JSON array |
| an integer | `{"int": "<decimal>"}`, of any size |
| a float | `{"float": <number>}`, or `{"float": "NaN"}`, `"Infinity"`, `"-Infinity"` |
| bytes | `{"bytes": "<hex>"}` |
| a map | `{"map": {<key>: <value>, ...}}` |
| a value reference | `{"reference": {"identity": ..., "format": ...}}` |
| a capability | `{"capability": <handle>}` |

Read a float's number with a correctly rounded parser, as JavaScript's
`JSON.parse` is. One that is not, such as `serde_json` without its
`float_roundtrip` feature, reads some of these floats one bit off.

Two values are equal when their canonical bytes are. So the one NaN equals
itself, and `-0.0` is not `0.0`: `{"float": -0.0}` and `{"float": 0.0}` are
different values.

The `shape.*` vectors spell shapes and values in the JSON view instead, the way
an operation's JSON face does: an object is a map, an array a list, a string
text, and a number an integer when it has no fraction or exponent. A value may
instead be given as `value_cbor`, its canonical bytes. Every
float a shape vector checks is given that way, because a JSON parser that reads
every number as a double cannot tell `3` from `3.0`.

## The JSON face

A value crossing a JSON face is spelled so that every value has exactly one
spelling a writer writes. Null, booleans, text, lists and maps are themselves.
An integer that fits 64 bits (signed or unsigned) and a finite float are JSON
numbers; a float is always written with a fraction or an exponent. Every other
value is a one-entry object keyed by a tag:

| Value | JSON |
|---|---|
| an integer past 64 bits | `{"$int": "<decimal>"}` |
| a float that is not finite | `{"$float": "NaN"}`, `"Infinity"` or `"-Infinity"` |
| bytes | `{"$bytes": "<base64>"}`: RFC 4648 standard alphabet, padded, no bits set past the bytes |
| a value reference | `{"$reference": {"identity": ..., "format": ...}}` |
| a capability | `{"$capability": <handle>}` |
| a map whose JSON would read as one of the above | `{"$map": {<key>: <value>}}` |

A map is escaped exactly when its plain JSON would read as a tag: one entry,
keyed by a tag, holding what that tag holds. Inside `$map` the entries are
keys, never tags. Every other map is written as itself, so JSON that holds no
well-formed tag reads and writes back unchanged.

A reader never refuses. It also takes `{"$int": "<decimal>"}` for any canonical
integer and `{"$float": <number>}` for any float, for writers that cannot hold
a large integer or tell `3` from `3.0`. A one-entry object whose key starts
with `$` but is no tag, or whose content is not what its tag holds, reads as
the map it spells.
