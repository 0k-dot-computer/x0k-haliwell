# Declared inputs: the shape a control is generated from

```turtle folio:document
implementation:platform\/declared-inputs a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The shape of an input a program declares, the one vocabulary every face that writes at an address reads: a number of a kind with its range and step, a bool, a choice, a text, a value reference of a format, and, for motion, a window of two fractions with start before end, a curve named from its vocabulary, a part of a figure and a route of parts, each a choice where the figure declares its parts and a name otherwise. Whether a value of the data model, or a JSON value, fits a shape, and how it fails it: of another kind, out of range, off the step, none of the choices, or a window that ends before it starts. A folio:Parameter's kind read as a shape, an address as a node and an input, a patch as an edit against the revision it was made for, and the refusals of a write through a control: no input there, a value that does not fit, a stale base, or an input another of its node's excludes. Knows no program, scene or front end, and depends on nothing past the data model." ;
    x0k:concerns "values", "declared-structure", "controls", "malleability", "motion" ;
    x0k:cites implementation:platform\/runtime-contract,
        implementation:platform\/value-shapes,
        implementation:platform\/composition,
        implementation:tween\/lines,
        implementation:folio\/inline-entities ;
    x0k:constrainedBy architecture:value-shapes ;
    x0k:implements architecture:programs-editable-by-ui-and-by-code ;
    folio:tangleCrate "crates/x0k-runtime-contract" ;
    folio:tangleRoot "src/input.rs" .
```

A control is generated from the shape of the input it writes, and a value
written through it is refused when it does not fit that shape
(`programs-editable-by-ui-and-by-code` § "Two faces, both generated, both
editing addresses"). The shape is therefore the one word every face shares:
a step graph's control face (`x0k:implementation/platform/composition`),
a figure's panel on a page (`x0k:implementation/document-editing/scene-controls`),
and any text front end that later writes the same addresses. This chapter
holds that word where all of them can read it: beside the data model in
`x0k-runtime-contract`, which a compiled page in a browser tab depends on
as readily as the REPL session does. Nothing here knows a program, a scene,
PLAN or a front end.

Take slide 24 of the study, where the part at value path `1` fades in. Its
motion line says `"fade": [0.6, 0.9]`: from 60% of the crossing to 90%. A timeline bar for that window writes `[0.5, 0.9]` and is taken. It
cannot write `[0.9, 0.5]`, which ends before it starts, or `[0.5, 1.2]`,
which runs past the crossing, and each refusal says which it is, because a
bar answers each differently: it swaps its ends for one and clamps for the
other.

## The shapes

A shape is spelled in `folio:Parameter`'s words, the vocabulary a literate
document's parameter panel uses (`x0k:implementation/folio/inline-entities`):
a number of the `folio:kind` `float`, `int` or `uint`, with a `folio:min`,
`folio:max` and `folio:step` where it states them. To those it adds the
words a panel lacks: a choice among named values, a text, and a value
reference of a stated format, which is `value-shapes`' `value`.

The decision names four inputs whose shape alone does not choose a
control: a curve, a window on a timeline, a part of a figure, and a colour.
Motion needs the first three, so they are shapes here, each as narrow as
the motion lines of `x0k:implementation/tween/lines` read them:

- a **window** is two fractions of a crossing, `[start, end]`, with
  `0 ≤ start ≤ end ≤ 1`;
- a **curve** is one of the names a curve vocabulary writes. The shape
  carries the names it was given, so the vocabulary they come from stays
  the only list of them: a host builds the shape from `x0k-tween`'s
  `Ease::NAMED`, and a curve that vocabulary gains is a choice here with no
  edit to this chapter;
- a **part** is a part of a figure, by name, and a **route** is parts in
  order. A figure that declares its parts makes either one a choice among
  them. A figure that does not is taken at its word: any name fits, and the
  figure refuses one it does not draw when it reads it.

A kind a figure names for itself, such as `paths` or `transition`, is
checked only by that figure, and has no shape here. Its input opens in code.

<a name="chunk-input-shape"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-shape`</sub>

```rust {#input-shape}
/// The shape of a declared input, in `folio:Parameter`'s words and the
/// words motion adds: a number of its kind with its range and step, a
/// bool, a choice, a text, a value reference of a format, a window, a
/// curve, a part or a route of parts, or any value.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum InputShape {
    /// Any value: an input declared by its name alone.
    Any,
    /// A number of `kind`, from `min` to `max` where they are stated, on a
    /// whole number of `step`s from `min`, or from zero, where it is.
    Number { kind: Numeric, min: Option<Bound>, max: Option<Bound>, step: Option<Bound> },
    Bool,
    /// One of these names, held as a text.
    Choice(Vec<String>),
    Text,
    /// A value reference of this format.
    Value { format: String },
    /// Two fractions `[start, end]` of a span, `0 ≤ start ≤ end ≤ 1`.
    Window,
    /// A curve, by one of the names its vocabulary writes it by.
    Curve { named: Vec<String> },
    /// A part of a figure by its name: one of `among` where the figure
    /// declares its parts, else any name.
    Part { among: Option<Vec<String>> },
    /// Parts of a figure in order, each as `Part` takes it.
    Route { among: Option<Vec<String>> },
}
```

A bound or a step is a float. A shape compares by what it states, so two
bounds are equal when their bits are; that also makes a refusal that names
a shape comparable.

<a name="chunk-input-number"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-number`</sub>

```rust {#input-number}
/// A number's `folio:kind`.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Numeric {
    Float,
    Int,
    Uint,
}

/// A bound or a step a shape states, equal to another when their bits are.
#[derive(Clone, Copy, Debug)]
pub struct Bound(pub f64);

impl PartialEq for Bound {
    fn eq(&self, other: &Bound) -> bool {
        self.0.to_bits() == other.0.to_bits()
    }
}

impl Eq for Bound {}
```

A `folio:Parameter` is read as a shape by its kind alone, once, here. A
`duration` is a float of milliseconds; its range is the parameter's. Every
other kind is the figure's own.

<a name="chunk-input-folio"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-folio`</sub>

```rust {#input-folio}
impl InputShape {
    /// The shape a `folio:Parameter` of `kind`, with its range and step,
    /// declares; `None` for a kind a figure names for itself, which only
    /// that figure checks.
    pub fn of_folio_kind(kind: &str, min: Option<f64>, max: Option<f64>, step: Option<f64>) -> Option<InputShape> {
        let number = |kind| InputShape::Number { kind, min: min.map(Bound), max: max.map(Bound), step: step.map(Bound) };
        Some(match kind {
            "float" | "duration" => number(Numeric::Float),
            "int" => number(Numeric::Int),
            "uint" => number(Numeric::Uint),
            "bool" => InputShape::Bool,
            _ => return None,
        })
    }
}
```

## Fitting

A value **fits** a shape when, read as the data model, it is of the
shape's kind, within its range, on its step and among its choices. Each
failure is told apart, since a control answers each one differently: a
slider clamps a value out of range and snaps one off its step, a menu
offers only its choices, and a timeline bar swaps the ends of a window
that ends before it starts.

<a name="chunk-input-misfit"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-misfit`</sub>

```rust {#input-misfit}
/// How a value fails a shape.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Misfit {
    /// It is not a finite number of the shape's kind, a bool, a text, a
    /// reference of its format, a pair of numbers or a list of names.
    Kind,
    /// It is a number, or a window's end, outside the shape's range.
    Range,
    /// It is a number off the shape's step.
    Step,
    /// It is a text naming none of the shape's choices, curves or parts.
    Choice,
    /// It is a window whose start is after its end.
    Reversed,
}
```

A number of the kind `float` is a float, and an `int` or `uint` an integer,
a `uint` not below zero. A step is matched to within a billionth of a step,
because a step such as `0.05` has no exact binary float. A window's ends
are numbers of either kind, since `0` and `1` are written as integers as
often as not.

<a name="chunk-input-fit-number"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-fit-number`</sub>

```rust {#input-fit-number}
impl Numeric {
    /// The number `datum` is when it is one of this kind.
    fn number_in(self, datum: &Datum) -> Option<f64> {
        match (self, datum) {
            (Numeric::Float, Datum::Float(x)) => Some(*x),
            (Numeric::Int, Datum::Integer(n)) => n.as_decimal().parse().ok(),
            (Numeric::Uint, Datum::Integer(n)) if !n.is_negative() => n.as_decimal().parse().ok(),
            _ => None,
        }
    }
}

/// Whether `number` lies from `min` to `max` on a whole number of `step`s.
fn number_in_range(number: f64, min: Option<Bound>, max: Option<Bound>, step: Option<Bound>) -> Result<(), Misfit> {
    if !number.is_finite() {
        return Err(Misfit::Kind);
    }
    if min.is_some_and(|min| number < min.0) || max.is_some_and(|max| number > max.0) {
        return Err(Misfit::Range);
    }
    match step {
        Some(Bound(step)) if step > 0.0 => {
            let steps = (number - min.map_or(0.0, |min| min.0)) / step;
            ((steps - steps.round()).abs() <= 1e-9 * steps.abs().max(1.0)).then_some(()).ok_or(Misfit::Step)
        }
        _ => Ok(()),
    }
}
```

The shape is matched against the datum once. A window checks its ends'
range before their order, so `[0.9, 1.2]` is out of range, not reversed.
A route fails as its first part does.

<a name="chunk-input-fit"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-fit`</sub>

```rust {#input-fit}
impl InputShape {
    /// Whether `datum` fits the shape, or how it fails it.
    pub fn fits(&self, datum: &Datum) -> Result<(), Misfit> {
        let among = |names: &[String], name: &str| names.iter().any(|held| held == name).then_some(()).ok_or(Misfit::Choice);
        let part = |parts: &Option<Vec<String>>, name: &Datum| match (parts, name) {
            (_, Datum::Text(name)) if name.is_empty() => Err(Misfit::Kind),
            (Some(parts), Datum::Text(name)) => among(parts, name),
            (None, Datum::Text(_)) => Ok(()),
            _ => Err(Misfit::Kind),
        };
        match (self, datum) {
            (InputShape::Any, _) | (InputShape::Bool, Datum::Bool(_)) | (InputShape::Text, Datum::Text(_)) => Ok(()),
            (InputShape::Choice(names), Datum::Text(name)) | (InputShape::Curve { named: names }, Datum::Text(name)) => among(names, name),
            (InputShape::Value { format }, Datum::Reference(Reference::Value { format: held, .. })) if held == format => Ok(()),
            (InputShape::Number { kind, min, max, step }, _) => number_in_range(kind.number_in(datum).ok_or(Misfit::Kind)?, *min, *max, *step),
            (InputShape::Window, Datum::List(ends)) => {
                let end = |end: &Datum| Numeric::Float.number_in(end).or_else(|| Numeric::Int.number_in(end)).ok_or(Misfit::Kind);
                let [start, stop] = ends.as_slice() else { return Err(Misfit::Kind) };
                let (start, stop) = (end(start)?, end(stop)?);
                let unit = (Some(Bound(0.0)), Some(Bound(1.0)), None);
                number_in_range(start, unit.0, unit.1, unit.2).and(number_in_range(stop, unit.0, unit.1, unit.2))?;
                (start <= stop).then_some(()).ok_or(Misfit::Reversed)
            }
            (InputShape::Part { among: parts }, name) => part(parts, name),
            (InputShape::Route { among: parts }, Datum::List(names)) => names.iter().try_for_each(|name| part(parts, name)),
            _ => Err(Misfit::Kind),
        }
    }
}
```

A host that holds its values as JSON, as a page does, asks the same
question of a JSON value. JSON has one kind of number, so where the shape
takes a float any finite JSON number is read as one: a scene that states
`figure:camera_duration 1450` states a float duration, though its
literal is an integer. An integer shape still refuses `1.5`.

<a name="chunk-input-fit-json"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-fit-json`</sub>

```rust {#input-fit-json}
impl InputShape {
    /// Whether the JSON value `json` fits the shape, a number read as a
    /// float where the shape takes a float.
    pub fn fits_json(&self, json: &serde_json::Value) -> Result<(), Misfit> {
        match (self, json.as_f64()) {
            (InputShape::Number { kind: Numeric::Float, .. }, Some(x)) => self.fits(&Datum::Float(x)),
            _ => self.fits(&Datum::from_json(json)),
        }
    }
}
```

## Addresses, patches and refusals

A control writes at an **address**: a node of the program, by its name,
and one of its inputs. The address is the node's key and the input's
name, never a text position (§ "Text is a view"), so a control stays bound
through every edit that keeps the node and input, in every view of the
program. What a node is depends on the program: a step graph's node, or a
scene and the parts its motion lines direct.

A write is a **patch**: an edit against the revision it was made for,
named by that revision (§ "Every edit is a patch with a base"). The edit
is the program's own; the base is what every face shares.

<a name="chunk-input-address"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-address`</sub>

```rust {#input-address}
/// Where a control writes: a node of a program, by its name, and one of
/// its inputs.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Address {
    pub node: String,
    pub input: String,
}

/// An edit against the revision it was made for, named by that revision.
#[derive(Clone, Debug, PartialEq)]
pub struct Patch<E> {
    pub base: String,
    pub edit: E,
}
```

A write through a control is refused, and the refusal names the input:

- when no control is at the address;
- when the value does not fit the input's shape, naming the shape and
  how the value fails it;
- when the patch was made against another revision than the one it is
  applied to, which is never merged silently;
- when the input excludes another input of its node that is set: two
  inputs that set one property, as a motion line's `fade` and its `keys`
  both set its part's opacity.

<a name="chunk-input-refused"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-refused`</sub>

```rust {#input-refused}
/// Why a write through a control was refused.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum WriteRefused {
    /// No control is at the address.
    NoSuchInput(Address),
    /// The value does not fit the input's shape.
    Unfit { address: Address, shape: InputShape, misfit: Misfit },
    /// The patch was made against the revision `base`, and the program is
    /// at `at`.
    Stale { base: String, at: String },
    /// The input sets what `set`, another input of its node that is set,
    /// already does.
    Excludes { address: Address, set: String },
}
```

The rest is how each is told: a shape in the words a refusal reads in,
a misfit as what the value does.

<a name="chunk-input-display"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-display`</sub>

```rust {#input-display}
impl fmt::Display for InputShape {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let parts = |f: &mut fmt::Formatter<'_>, among: &Option<Vec<String>>| match among {
            Some(names) => write!(f, ", one of {}", names.join(", ")),
            None => Ok(()),
        };
        match self {
            InputShape::Any => f.write_str("any value"),
            InputShape::Number { kind, min, max, step } => {
                f.write_str(match kind {
                    Numeric::Float => "a float",
                    Numeric::Int => "an int",
                    Numeric::Uint => "a uint",
                })?;
                for (word, bound) in [("from", min), ("to", max), ("by", step)] {
                    if let Some(Bound(bound)) = bound {
                        write!(f, " {word} {bound}")?;
                    }
                }
                Ok(())
            }
            InputShape::Bool => f.write_str("a bool"),
            InputShape::Choice(names) => write!(f, "one of {}", names.join(", ")),
            InputShape::Text => f.write_str("a text"),
            InputShape::Value { format } => write!(f, "a value reference of the format {format}"),
            InputShape::Window => f.write_str("a window [start, end] from 0 to 1, start before end"),
            InputShape::Curve { named } => write!(f, "a curve, one of {}", named.join(", ")),
            InputShape::Part { among } => f.write_str("a part's name").and_then(|()| parts(f, among)),
            InputShape::Route { among } => f.write_str("a list of parts' names").and_then(|()| parts(f, among)),
        }
    }
}

impl fmt::Display for Misfit {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(match self {
            Misfit::Kind => "is not of its kind",
            Misfit::Range => "is out of its range",
            Misfit::Step => "is off its step",
            Misfit::Choice => "names none of its choices",
            Misfit::Reversed => "starts after it ends",
        })
    }
}

impl fmt::Display for WriteRefused {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            WriteRefused::NoSuchInput(Address { node, input }) => write!(f, "`{node}` has no control at `{input}`"),
            WriteRefused::Unfit { address: Address { node, input }, shape, misfit } =>
                write!(f, "`{node}`'s `{input}` takes {shape}, and the value {misfit}"),
            WriteRefused::Stale { base, at } => write!(f, "the write was made against {base}, not {at}"),
            WriteRefused::Excludes { address: Address { node, input }, set } =>
                write!(f, "`{node}`'s `{input}` sets what its `{set}` already does"),
        }
    }
}

impl std::error::Error for WriteRefused {}
```

<a name="chunk-input-module"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-module` · assembles [input-shape](#chunk-input-shape) · [input-number](#chunk-input-number) · [input-folio](#chunk-input-folio) · [input-misfit](#chunk-input-misfit) · [input-fit-number](#chunk-input-fit-number) · [input-fit](#chunk-input-fit) · [input-fit-json](#chunk-input-fit-json) · [input-address](#chunk-input-address) · [input-refused](#chunk-input-refused) · [input-display](#chunk-input-display) · [input-tests](#chunk-input-tests)</sub>

```rust {#input-module}
//! Declared inputs: the shape a generated control is chosen by, whether a
//! value fits it, and the address and base a write through a control
//! carries (`x0k:implementation/platform/declared-inputs`). Knows no
//! program, scene or front end.
use std::fmt;

use crate::{Datum, Reference};

<<input-shape>>

<<input-number>>

<<input-folio>>

<<input-misfit>>

<<input-fit-number>>

<<input-fit>>

<<input-fit-json>>

<<input-address>>

<<input-refused>>

<<input-display>>

<<input-tests>>
```

## What the tests pin

Slide 24's window is the carried case: it fits, and each way a bar could
write it wrong is told apart. A curve is one of the names it was given and
nothing else; a part is any name until the figure declares its parts, and
then one of them; a route fails as its first part does. A JSON integer is
a float duration and not an int's `1.5`. Each `folio:kind` a figure on the
study page declares reads as the shape its control takes, and a kind the
figure names for itself reads as none.

<a name="chunk-input-tests"></a><sub>[`src/input.rs`](../../crates/x0k-runtime-contract/src/input.rs) · `#input-tests`</sub>

```rust {#input-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use serde_json::json;

    fn window(json: serde_json::Value) -> Result<(), Misfit> {
        InputShape::Window.fits_json(&json)
    }

    #[test]
    fn a_window_is_two_fractions_in_order_and_each_way_it_fails_is_told_apart() {
        assert_eq!(window(json!([0.6, 0.9])), Ok(()));
        assert_eq!(window(json!([0, 1])), Ok(()), "integer ends are fractions");
        assert_eq!(window(json!([0.5, 0.5])), Ok(()), "a window of no width is a handover");
        assert_eq!(window(json!([0.9, 0.5])), Err(Misfit::Reversed));
        assert_eq!(window(json!([0.5, 1.2])), Err(Misfit::Range));
        assert_eq!(window(json!([0.9, 1.2])), Err(Misfit::Range), "range before order");
        assert_eq!(window(json!([-0.1, 0.5])), Err(Misfit::Range));
        assert_eq!(window(json!([0.5])), Err(Misfit::Kind));
        assert_eq!(window(json!(["0", 0.5])), Err(Misfit::Kind));
        assert_eq!(window(json!(0.5)), Err(Misfit::Kind));
    }

    #[test]
    fn a_curve_is_a_name_it_was_given_and_a_part_one_the_figure_declares() {
        let curve = InputShape::Curve { named: vec!["linear".into(), "cubic-in-out".into()] };
        assert_eq!(curve.fits_json(&json!("cubic-in-out")), Ok(()));
        assert_eq!(curve.fits_json(&json!("bounce")), Err(Misfit::Choice));
        assert_eq!(curve.fits_json(&json!(1)), Err(Misfit::Kind));
        let (open, declared) = (InputShape::Part { among: None }, InputShape::Part { among: Some(vec!["ring".into(), "out".into()]) });
        assert_eq!(open.fits_json(&json!("letter-a")), Ok(()), "a figure that declares no parts is taken at its word");
        assert_eq!(open.fits_json(&json!("")), Err(Misfit::Kind));
        assert_eq!(declared.fits_json(&json!("out")), Ok(()));
        assert_eq!(declared.fits_json(&json!("letter-a")), Err(Misfit::Choice));
        assert_eq!(declared.fits_json(&json!(["out"])), Err(Misfit::Kind), "a part is one name");
        let route = InputShape::Route { among: Some(vec!["ring".into(), "out".into()]) };
        assert_eq!(route.fits_json(&json!(["ring", "out", "ring"])), Ok(()));
        assert_eq!(route.fits_json(&json!(["ring", "in", 3])), Err(Misfit::Choice), "a route fails as its first part does");
        assert_eq!(route.fits_json(&json!("ring")), Err(Misfit::Kind));
    }

    #[test]
    fn a_json_number_is_a_float_where_the_shape_takes_one_and_an_int_stays_whole() {
        let duration = InputShape::of_folio_kind("duration", Some(0.0), Some(10000.0), None).expect("a duration is a float");
        assert_eq!(duration.fits_json(&json!(1450)), Ok(()));
        assert_eq!(duration.fits_json(&json!(10001)), Err(Misfit::Range));
        assert_eq!(duration.fits_json(&json!("1450")), Err(Misfit::Kind));
        let levels = InputShape::of_folio_kind("uint", Some(2.0), Some(8.0), None).expect("a uint");
        assert_eq!(levels.fits_json(&json!(4)), Ok(()));
        assert_eq!(levels.fits_json(&json!(1.5)), Err(Misfit::Kind));
        assert_eq!(levels.fits_json(&json!(-4)), Err(Misfit::Kind));
        let start = InputShape::Number { kind: Numeric::Float, min: Some(Bound(0.0)), max: Some(Bound(1.0)), step: Some(Bound(0.05)) };
        assert_eq!(start.fits_json(&json!(0.35)), Ok(()), "on its step to within a billionth");
        assert_eq!(start.fits_json(&json!(0.33)), Err(Misfit::Step));
    }

    #[test]
    fn a_folio_kind_reads_as_the_shape_its_control_takes_or_as_the_figures_own() {
        let shown = |kind: &str| InputShape::of_folio_kind(kind, Some(0.0), Some(1.0), None).map(|shape| shape.to_string());
        assert_eq!(shown("float").as_deref(), Some("a float from 0 to 1"));
        assert_eq!(shown("duration").as_deref(), Some("a float from 0 to 1"));
        assert_eq!(shown("int").as_deref(), Some("an int from 0 to 1"));
        assert_eq!(shown("bool").as_deref(), Some("a bool"));
        for own in ["paths", "lines", "transition", "station-names", "callouts"] {
            assert_eq!(shown(own), None, "{own} is the figure's own kind");
        }
    }
}
```

## What is hard

A shape here says what a value is, and `value-shapes`' `Shape` says what a
value crossing an interface is; the two overlap on numbers, texts and
references and differ on everything a control needs and a wire does not:
a step, a curve, a part. They are two readers of one family of words, and
the declared input's shape does not yet compile to a `Shape` a cog could
check a stored program's binding against. A colour, the fourth input the
decision names, has no shape until something declares one.

A part's shape is only as narrow as the figure makes it. A figure whose
parts include the value paths of the data it is fed cannot list them ahead
of the data, so its part references are names, and the figure, which
reads them against what it draws, is where an unknown one is refused.
