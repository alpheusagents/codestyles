# Spacing

## When to Add a Blank Line

A statement that spans multiple lines is a visual block. Separate it from the statements above and below with one blank line.

| Previous statement | Next statement | Blank line |
| ------------------ | -------------- | ---------- |
| single-line        | single-line    | optional   |
| single-line        | multiline      | required   |
| multiline          | single-line    | required   |
| multiline          | multiline      | required   |

Only a pair of single-line statements may stay adjacent. A blank line between them is optional and may group different logic.

```rust
// ✗ incorrect
fn create_client(options: ClientOptions) -> Client {
    let timeout: Duration = Duration::from_secs(5);
    let client: Client = Client {
        base_url: options.base_url,
        timeout,
        is_pretty: true,
    };
    client
}
```

```rust
// ✓ correct
fn create_client(options: ClientOptions) -> Client {
    let timeout: Duration = Duration::from_secs(5);

    let client: Client = Client {
        base_url: options.base_url,
        timeout,
        is_pretty: true,
    };

    client
}
```

Both sides of the multiline `let client` need a blank line: one before it, one after it.

```rust
// ✗ incorrect
fn log_report(report: &Report) {
    let title: String = report
        .title
        .trim()
        .to_owned();
    let body: String = report
        .body
        .trim()
        .to_owned();

    println!("{title}\n{body}");
}
```

```rust
// ✓ correct
fn log_report(report: &Report) {
    let title: String = report
        .title
        .trim()
        .to_owned();

    let body: String = report
        .body
        .trim()
        .to_owned();

    println!("{title}\n{body}");
}
```

## Return Statements

A `return` follows the same rule as any other statement. In Rust, a block's final expression follows the same rule.

| Previous statement | Single-line return | Multiline return |
| ------------------ | ------------------ | ---------------- |
| single-line        | optional           | required         |
| multiline          | required           | required         |

A blank line above a single-line return or tail expression is optional after a single-line statement, and required after a multiline statement. A multiline return or tail expression always gets a blank line above it.

```rust
// ✓ allowed: the blank line above the tail expression is optional
fn resolve_label(options: LabelOptions) -> String {
    let label: String = options.label.clone();
    label
}
```

```rust
// ✗ incorrect
fn build_report(options: ReportOptions) -> Report {
    let title: String = options.title;
    Report::new(
        title,
        options.body,
    )
}
```

```rust
// ✓ correct
fn build_report(options: ReportOptions) -> Report {
    let title: String = options.title;

    Report::new(
        title,
        options.body,
    )
}
```

Adding the blank line above the single-line tail expression in `resolve_label` is equally valid.

## Single-Line Statements

Adjacent single-line statements may stay adjacent. A blank line between them is optional and may group different logic. Use at most one blank line.

```rust
// ✓ allowed
fn resolve_flags(options: FlagOptions) -> Flags {
    let is_ready: bool = options.is_ready;
    let is_pretty: bool = options.is_pretty;
    Flags::new(is_ready, is_pretty)
}
```

```rust
// ✓ allowed
fn resolve_flags(options: FlagOptions) -> Flags {
    let is_ready: bool = options.is_ready;
    let is_pretty: bool = options.is_pretty;

    let is_strict: bool = options.is_strict;
    let label: &str = &options.label;

    Flags::new(is_ready, is_pretty, is_strict, label)
}
```

## Comments

A blank line that introduces a comment is allowed. Put the blank line above the comment, not between the comment and the statement it documents.

```rust
// ✓ allowed
fn resolve_flags(options: FlagOptions) -> Flags {
    let is_ready: bool = options.is_ready;

    // Pretty output is opt-in for CLI runs.
    let is_pretty: bool = options.is_pretty;

    Flags::new(is_ready, is_pretty)
}
```

## General

Applies to every statement form: `let` with multiline initializers, multiline `return` and tail expressions, and block-like constructs such as `if`, `for`, `while`, `match`, and `loop`.

Does not apply:

- before the first statement in a block — the braces already separate it
- inside a single statement — struct-literal fields, array elements, function arguments, and method chains stay glued
- between a comment and the statement it documents — put the blank line above the comment

Use at most one blank line. Judge "multiline" by the formatted result: rustfmt preserves blank lines but does not insert them.

## See Also

- Functions: [`functions.md`](./functions.md)
- Patterns: [`patterns.md`](./patterns.md)
- Comments: [`comments.md`](./comments.md)
