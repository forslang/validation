# validation

Rules for a Fors struct's fields, written as one fluent chain. Each field is named once, and
the compiler checks the names and that each rule fits its field's type.

```fors fragment
use pkg.validation
use pkg.validation.{at_least, chars, done, email, field, not_blank}

struct NewUser { name: string, email: string, age: int }

fn rules(): validation.Rules[NewUser] {
  validation.of(NewUser)
    >> field("name") >> not_blank >> chars(1..=50)
    >> field("email") >> email
    >> field("age") >> at_least(13) >> validation.message("must be 13 or older")
    >> done
}

NewUser(name: " ", email: "ada", age: 7) >> validation.check(rules()) >> print
```

```text
[Invalid(path: "name", message: "is blank"), Invalid(path: "email", message: "isn't an email address"), Invalid(path: "age", message: "must be 13 or older")]
```

`field("nmae")` is a compile error (`NewUser has no field 'nmae'`), and so is a rule that
doesn't fit the field's type, such as `field("age") >> chars(1..3)`.

## Checking

- `value >> validation.check(rules)` gives every problem, not only the first, each an
  `Invalid` with the path to its field and a message.
- `value >> validation.validate(rules)` gives `Ok(value)`, or `Err` with the problems.
- A type that implements `validation.Validate` (`fn rules(): validation.Rules[Self]`) can be
  checked with `value >> validation.valid`, which finds its rules by itself.

## Rules

| Rule | For | Checks |
| --- | --- | --- |
| `not_blank` | text | not empty or only spaces |
| `chars(1..=50)` | text | its length in characters is in the range (`3..` has no top) |
| `email` | text | looks like an address: one `@`, a domain with a dot, no spaces |
| `matches(r"[a-z0-9-]+")` | text | the whole text matches the pattern, as `std.regex` reads it |
| `at_least(x)`, `at_most(x)` | anything ordered | numbers, text, dates |
| `within(0..=9)` | `int` | the number is in the range |
| `one_of([…])` | anything | the value is one of these |
| `items(0..=10)` | lists | the number of items is in the range |
| `nested(rules)` | a struct | checked with its own rules (`address.zip`) |
| `each(rules)` | a list of structs | each checked with its own rules (`items[2].name`) |
| `test(ok, message)` | anything | a rule of your own: `ok` says whether the value is fine |

After `field`, the rules are for that field until the next `field`. A field that is optional
(`string?`) is only checked when it holds a value.

`>> validation.message("…")` replaces the message of the rule right before it.

`>> validation.rule("end", fn(p) { p.end > p.start }, "must come after start")` checks the
whole value, for one field against another; the path is the one you give.

`matches` compiles its pattern when the rules are made, so a pattern that isn't one stops
the program there, saying why and where in the pattern. Write patterns as raw strings
(`r"…"`), so `{` and `\` mean what they mean to the regex.

`nested` and `each` take the rules *function*, not its result, so a type can hold itself:

```fors fragment
struct Node { value: int, children: [Node] = [] }

fn node_rules(): validation.Rules[Node] {
  validation.of(Node)
    >> field("value") >> within(0..=9)
    >> field("children") >> items(0..=10) >> each(node_rules)
    >> done
}
```

## Describing the rules

`rules >> validation.constraints` gives what the built-in rules check, as data, field by field
(`("name", Chars(min: 1, max: 50))`), for tools that describe the rules, such as an OpenAPI
document.

## Using it

In your `fors.project`:

```fors fragment
Project(
  name: "my_app",
  dependencies: ["validation": Dependency(git: "https://github.com/forslang/validation", version: "0.1.1")],
)
```

The tests are in `tests/`: `fors test tests` runs them.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
