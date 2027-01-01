# Rust core: scope of each course

The scope file of Rust core: what the module names do not show. Read by `ingrain-exercises` before it writes the exercises of a Rust core module. The modules themselves are in each `course.json`; this file holds only the scope (where a course stops) and the rules that follow from it. Terms: `docs/glossary.md`.

**Audience.** The reader already codes in another language and knows nothing about Rust. Every module teaches the Rust form and what differs from other languages, never a general idea.
Rules:
- An exercise uses what the module teaches and what the modules before it taught (the catalog order, `content/prod/rust/catalog.json`). A concept from a later course only when used simply and named as taught later (`writing-rules.md`, "Concepts taught later")
- A line here wins over what the module name suggests
- When a module is renamed, moved or removed, change its line here

There is no `functions` course (removed 2026-12-24): `syntax` teaches the basic form. Function pointers, nested functions and functions that never return have no module yet.

## Where each course stops
| Course | Leaves to |
|---|---|
| syntax | functions beyond the basic form, `String` beyond creating and growing it, `Vec`, enums and patterns (only the basic `match` of `match-basics`, and `Option` and `Result` as values you read) |
| ownership | references (borrowing), the `Drop` trait and `Rc` (smart-pointers) |
| borrowing | lifetime annotations, `RefCell`, `&str` slicing (strings-and-text) |
| strings-and-text | `Display` impls (standard-traits), `Cow` (smart-pointers) |
| collections | iterator adapters, `Hash` and `Ord` traits |
| structs-and-methods | trait definitions, lifetimes in structs, enums |
| enums | match patterns beyond the basics (pattern-matching), error idioms (error-handling) |
| pattern-matching | enum definitions |
| traits | generic parameters in depth (generics), std traits, `dyn` |
| generics | `dyn Trait`, lifetimes |
| standard-traits | smart-pointer behavior, error types |
| trait-objects | generics, `Rc<dyn>` |
| closures | iterator adapters, function pointers |
| iterators | closure mechanics, collection APIs |
| error-handling | the `Result` data shape (enums) |
| testing | cargo flags (tooling) |
| lifetimes | basic borrowing |
| smart-pointers | `Arc` and `Mutex` (concurrency) |
| modules-and-crates | cargo commands, features and workspaces (tooling) |
| macros | procedural macros (out of scope), derive |
| concurrency | `Rc` and `RefCell`, `async` |
| async | OS threads, runtimes such as tokio (ecosystem) |
| standard-library | collections, `Result` idioms |
| tooling | writing tests, module visibility |

## Rules per module
**syntax**
- A module covers what is specific to Rust (immutability and shadowing, expressions as values, no implicit conversion, overflow, exhaustive `match`) and shows the syntax forms dense and side by side (the loop forms, ranges, labels), never a concept from zero
- `printing`: the first module of the course, and it presents the language: the `fn main` program, `println!` with `{}` values, `use` and `std::` paths (`std::cmp::max`, `std::f64::consts::PI`), a few simple methods on a text literal (`to_uppercase`, `repeat`, `len`) as a taste, then the formatting forms (positional, `{:?}`, width, alignment, bases). No variables, `let`, `if` or loops. `format!` and real `String` work belong to strings-and-text
- `match-basics`: integers, literals and `_`; no enums. It is the first contact with `match`. Also `match` as a value, on a tuple, and on a `bool` or a `char`
- `expressions-and-statements`: its second session is the first contact with functions (argument and return types, `return`, the last line as the value, no `->` gives `()`)
- No exercise before that session needs a function other than `main`; none needs a `Vec`, and none before `string-and-str` needs a `String`
- `string-and-str`: the two text types, 2 sessions. `&str` first: `contains`, `starts_with`, `ends_with`, `trim`, `to_lowercase`, `replace` (the original stays the same), `&str` arguments. Then `String`: `String::from`, `to_string`, `String::new`, `push_str`, `push`, `is_empty`, `len` (bytes, not letters), and `&String` where `&str` is expected (deref coercion). No walking chars beyond counting them, no slicing, no splitting, no `format!`, no `+` (strings-and-text), no moves or `clone` (ownership), no `&mut str` (strings-and-text)
- `option`: the first contact with `Some` and `None`, called variants. First small functions of our own that return one or the other depending on a condition, then the sources in the standard library (`checked_`, `get`, `first`, `to_digit`). Reading with `match` and `Some(n)`, `unwrap_or`, `is_some`, `is_none`, and the panic of `unwrap` on `None` and `expect`, both typed. 3 sessions: return and read it, without `match`, and `?` (first met here, `result` shows it again). No `if let`, no combinators, no enum definitions. Functions are explained only as far as needed (`-> Option<u32>`, the last line is the returned value)
- `result`: 3 sessions. Return and read it (own functions first, `match`), without `match` (`unwrap`, `unwrap_or`, `expect`, `is_ok`, `is_err`, with `try_from` as the standard source), and `?`. No `parse` and no `::<>`, no custom errors, no mixing error types
- `constants-and-statics`: also type aliases. `&str` is used simply, as the type of quoted text (strings-and-text teaches it in depth). Also `&'static str`, as the full type of quoted text and in a function's return type; lifetimes in general belong to the lifetimes course. Also a `const fn` filling a `const`, one light exercise
- `tuples`: also a function returning two values
- `arrays`: also `usize` for indexes and lengths
- `if-expressions`: also `if` as a value (there is no ternary), and `if` on a `bool` or a `char`
- `loops-and-labels`: also `break` with a value
- `casts`: also `as`, `From` and `TryFrom`, floats to integers and back, and `char` to number (`as`, `to_digit`)
- `overflow`: also the `checked_`, `wrapping_` and `saturating_` methods
- `for-and-ranges`: also looping over an array

**traits, standard-traits**
- `newtype-pattern`: a new type that cannot be mixed up with another, unlike a `type` alias
- `display`: `Display` for your own types
- `operator-overloading`: the operators on your own types

**tooling, unsafe-rust**
- `rustdoc`: doc comments (`///`)
- `static-mut`: `static mut`

**ownership, borrowing**
- `ownership-in-calls`: also returning ownership
- `borrow-rules`: also where a borrow ends
- ownership exercises use no references; borrowing starts the `&`
- `slices`: `&[T]` and `&mut [T]` only, not `&str`. Also part of an array (`&a[1..3]`)
- `moves`: one light example of a `for` loop that consumes an array of `String` (`for name in names`), with no `&`
- `copy-types`: only `Copy` types are copied automatically: numbers, `bool`, `char`, and tuples, arrays or `Option` of those. `&T` is `Copy` too, told in borrowing
- `shared-references`: `&` creates a reference in a type or an expression, and takes one apart in a pattern. Show `*value` and `for &value in` side by side
- `shared-references`: dereferencing does not always copy (`*total += 1` changes the original, `(*name).len()` only reads). Moving a `String` out from behind a reference is an error
- `shared-references`: `println!` borrows its arguments, so printing a reference needs no `*`
- `slices`: `for &value in values` works for `Copy` items; the items of a `&[String]` can only be borrowed or cloned
- `slices`: a function taking `&[T]` accepts a borrowed array or a borrowed `Vec` (`Vec` used simply) and cannot tell them apart: it gets the items in a row and how many there are
- `slices`: name the types: `[i32]` is the slice type, of no fixed size, and `&[i32]` a reference to it, which everyday Rust just calls a slice

**collections**
- `vec-access`, `hashmap`: use `Option` only to get the value out (`unwrap`, `unwrap_or` or `match`, as `syntax` showed them); no `if let`, which pattern-matching teaches
- `vec-access`: also safe reading with `get`
- `vec-basics`: the list that grows, after the fixed array in syntax
- `vec-basics`: the three loops over a `Vec<String>` side by side: borrow (`&names`), `clone` each item, consume (`names`)
- `sort-dedup-and-search`: only `sort`, `sort_unstable`, `dedup`, `binary_search`, `contains`; no closure-keyed variants

**strings-and-text**
- `syntax` showed `String` and `&str`, and `ownership` uses `String`, so each module here starts with a short recap and goes deeper
- `building-strings`: real `String` work
- `char`: walking the chars of a text
- `string-and-str`: a recap of `syntax`, then deeper: when a function should take or return `&str` or `String`. Clarifies that double quotes make a `&str` even with one letter (`"a"`), while single quotes make a `char` (`'a'`). Also explains `&mut str`: a view that changes text in place without changing its length (`make_ascii_uppercase`). It is rare, so one light mention, no module of its own. This is the only place it is taught: not `syntax`, `ownership` or `borrowing`
- `format-macro`: `format!` only, no `Display` impl
- `string-methods`: a recap of `contains`, `trim` and `replace` from `syntax`, then `find`, `split`, `split_whitespace`, `trim_start`, `strip_prefix`
- `parsing-numbers`: also text to number (`parse`), left out of `casts` in syntax
- `parsing-numbers`: use `Result` only to get the value out (`unwrap`, `unwrap_or` or `match`); no `if let`, no `?`

**structs-and-methods**
- `tuple-and-unit-structs`: tuple structs, after plain tuples in syntax
- `named-structs`: also the update syntax
- `methods`: also multiple `impl` blocks
- `methods`: the three receivers side by side: `&self` reads, `&mut self` changes, `self` takes the value, which the caller cannot use afterwards unless it is `Copy`
- `associated-functions`: also associated consts
- `associated-functions`: no `self` of any form, called as `Type::name`. `Self` is not a receiver but the name of the type inside `impl`, as in `fn new() -> Self`
- `derive-basics`: first contact with `#[derive]`; what each derived trait means is in standard-traits

**enums**
- Use `match` only as `match-basics` showed it; no guards or deep destructuring
- `option`, `result`: `syntax` showed both, so each starts with a recap (what it is, the variants, how to read it) and then goes deeper: how each is defined as an enum, holding values of your own types, and as a struct field. The data shape only, no combinators and no `?`
- error-handling does the same for `Option` and `Result`, and `the-question-mark` starts with a recap of `?` from `syntax`

**pattern-matching**
- `if-let`: `if let` only, first met here (`syntax` never shows it)
- `while-let`: `while let` only, left out of `loops-and-labels` in syntax
- `let-else`: also refutability
- `enums-and-exhaustiveness`: matching on enums and exhaustiveness, not the first contact with `match`
- `guards`: `if` in a match arm, left out of `match-basics` in syntax
- `literal-and-range-patterns`: owns plain or-patterns (`1 | 2`) and ranges
- `nested-and-or-patterns`: patterns inside patterns, including or-patterns inside them (`Some(1 | 2)`); it never re-teaches plain `x | y`
- `references-in-patterns`: a short recap of `&` in a `for` pattern from borrowing, then `&` in tuples and `match` arms. Taking a value that is not `Copy` out of a reference is an error

**traits**
- `impl-trait`: the argument and return forms; `<T: Trait>` and `where` are taught in generics
- `associated-items`: associated consts and functions only; associated types stay in generics
- `trait-definitions`, `implementing-traits`: a short recap of `self`, `&self` and `&mut self` from structs-and-methods. In a trait, `Self` is whichever type implements it, and an `impl` keeps the receiver the trait declares

**generics**
- `generic-function-bounds`: teaches the `<T: Trait>` form and `where`
- `turbofish-and-inference`: `collect::<Vec<_>>()` and `parse::<i32>()` are the examples

**standard-traits**
- `from-and-into`: also `into()` on numbers, left out of `casts` in syntax
- `clone-and-copy-traits`: derive vs manual impl, and `Copy` requires `Clone`; move and copy semantics stay in ownership
- `deref`: the trait only, no `Rc` or `Box`

**closures**
- `closures-as-arguments`: include `sort_by`, `sort_by_key` and `binary_search_by` as examples
- No iterator adapters (iterators comes next)

**iterators**
- `the-three-iter-methods`: also `for` loops over iterators, and changing values while looping (`iter_mut`)
- `the-three-iter-methods`: `iter` borrows, `iter_mut` changes and `into_iter` consumes, tied to the loops of `vec-basics`
- `map-and-filter`: `&` in closure parameters (`|&x|`), and `filter` receiving a reference to each item
- `custom-iterators`: also `DoubleEndedIterator` and `ExactSizeIterator`
- `custom-iterators`, `returning-iterators`: owned data only; no `&'a [T]` struct and no `+ '_` (borrowed iterators belong to lifetimes)
- `enumerate-and-friends`: still covers `rev` and `chain` as ways of shaping which items you walk

**error-handling**
- Closures are allowed in the combinator modules: functional style comes first
- `panics`: `panic!` and when to panic, plus a recap of `unwrap` and `expect` from `syntax`
- error-handling also covers the `Result` of `try_from`, which `casts` only tests with `is_ok`
- `handling-results`: the decision to recover or propagate, not the `match` on `Ok`/`Err`
- `the-question-mark`: covers `?` on both `Result` and `Option`

**testing**
- `unit-test-modules`: the `#[cfg(test)] mod tests` + `use super::*` idiom; `mod`, `pub` and `use` were taught in modules-and-crates, which comes before
- `integration-tests`, `doc-tests`: no module concepts beyond that idiom
- `test-functions`: includes the `#[ignore]` attribute; the flags that run ignored tests belong to tooling `test-flags`

**macros**
- `std-macros-expanded`: how `println!`, `vec!` and `assert!` expand, not how to use them (their use was taught before); plus `todo!`, `unreachable!`, `matches!`, `dbg!`

**modules-and-crates**
- `re-exports-and-public-api`: `pub use` and shaping the crate's public surface
- `dependencies`: using an external crate's paths with `use`; `Cargo.toml` syntax, versions and features belong to tooling

**concurrency, smart-pointers**
- `arc` is here; `Rc`, `Weak` and `RefCell` are in smart-pointers, which never uses `Arc` or `Mutex`
- `channels`: also multiple producers
- `mutex`: also poisoning

**standard-library**
- `command-line-args`: also exit codes
- `once-lock-and-lazy-lock`: a `static` whose value is built at runtime, on first use. No threads, which concurrency owns

**tooling**
- `cargo-toml`: also editions, and turning overflow checks on in release builds (`overflow-checks`), left out of `overflow` in syntax

**async**
- `async-functions`: also `.await`
- No runtime crate: executors are hand-written (`wakers`, `block-on`, `task-queue`, `join`)

## Left out on purpose
No module teaches these, so no later draft adds them.
- `&&`, `||`, `!`: the same as in other languages
- `i128`, `isize`, a width taken from a value (`{:w$}`), the one-value tuple `(5,)`, `if` without `else` used as a value: too rare
- Bit operations: not everyday work
- `overflowing_add` and its family: too rare
- Sorting floats (`total_cmp`): needs a closure, and is not an everyday need
