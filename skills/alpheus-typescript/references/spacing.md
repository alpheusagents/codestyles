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

```ts
// ✗ incorrect
const createArchive = (options: ArchiveOptions): Archive => {
    const isPublished: boolean = options.isPublished;
    const report: Report = createReport({
        title: options.title,
        maxLength: 4000,
        includeCharts: true,
    });
    return { report, isPublished };
};
```

```ts
// ✓ correct
const createArchive = (options: ArchiveOptions): Archive => {
    const isPublished: boolean = options.isPublished;

    const report: Report = createReport({
        title: options.title,
        maxLength: 4000,
        includeCharts: true,
    });

    return { report, isPublished };
};
```

Both sides of the multiline `const report` need a blank line: one before it, one after it.

```ts
// ✗ incorrect
const buildSummary = (options: ReportOptions): Summary => {
    const report: Report = createReport({
        title: options.title,
        maxLength: 4000,
        includeCharts: true,
    });
    const summary: Summary = summarizeReport({
        report,
        includeBody: false,
    });

    return summary;
};
```

```ts
// ✓ correct
const buildSummary = (options: ReportOptions): Summary => {
    const report: Report = createReport({
        title: options.title,
        maxLength: 4000,
        includeCharts: true,
    });

    const summary: Summary = summarizeReport({
        report,
        includeBody: false,
    });

    return summary;
};
```

## Return Statements

A `return` follows the same rule as any other statement.

| Previous statement | Single-line return | Multiline return |
| ------------------ | ------------------ | ---------------- |
| single-line        | optional           | required         |
| multiline          | required           | required         |

A blank line above a single-line return is optional after a single-line statement, and required after a multiline statement. A multiline return always gets a blank line above it.

```ts
// ✓ allowed: the blank line above the return is optional
const resolveLabel = (options: ReportOptions): string => {
    const title: string = options.title;
    return options.isPublished ? title : "draft";
};
```

```ts
// ✗ incorrect
const buildReport = (options: ReportOptions): Report => {
    const title: string = options.title;
    return createReport({
        title,
        maxLength: 4000,
        includeCharts: true,
    });
};
```

```ts
// ✓ correct
const buildReport = (options: ReportOptions): Report => {
    const title: string = options.title;

    return createReport({
        title,
        maxLength: 4000,
        includeCharts: true,
    });
};
```

Adding the blank line above the `return` in `resolveLabel` is equally valid.

## Single-Line Statements

Adjacent single-line statements may stay adjacent. A blank line between them is optional and may group different logic. Use at most one blank line.

```ts
// ✓ allowed
const resolveFlags = (options: FlagOptions): Flags => {
    const isReady: boolean = options.isReady;
    const isPretty: boolean = options.isPretty;
    return { isReady, isPretty };
};
```

```ts
// ✓ allowed
const resolveFlags = (options: FlagOptions): Flags => {
    const isReady: boolean = options.isReady;
    const isPretty: boolean = options.isPretty;

    const isStrict: boolean = options.isStrict;
    const label: string = options.label;

    return { isReady, isPretty, isStrict, label };
};
```

## Comments

A blank line that introduces a comment is allowed. Put the blank line above the comment, not between the comment and the statement it documents.

```ts
// ✓ allowed
const resolveFlags = (options: FlagOptions): Flags => {
    const isReady: boolean = options.isReady;

    // Pretty output is opt-in for CLI runs.
    const isPretty: boolean = options.isPretty;

    return { isReady, isPretty };
};
```

## General

Applies to every statement form: `const` / `let` with multiline initializers, multiline `return` and expression statements, and block statements such as `if`, `for`, `while`, and `try`.

Does not apply:

- before the first statement in a block — the braces already separate it
- inside a single statement — object-literal properties, array elements, function arguments, method chains, and JSX children stay glued
- between a comment and the statement it documents — put the blank line above the comment

Use at most one blank line. Judge "multiline" by the formatted result: a formatter that wraps a statement does not insert the blank line for you.

## See Also

- Functions: [`functions.md`](./functions.md)
- Patterns: [`patterns.md`](./patterns.md)
- Comments: [`comments.md`](./comments.md)
