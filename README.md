# jinja

The text-template rendering bundle. It owns the conversion of a template
source plus a data map into text: scanning the three construct delimiters,
parsing the expression grammar and the statement tags, evaluating expressions
against a dynamic value model, and rendering the resulting tree. It includes
built-in filters and tests, macros, inclusion, inheritance, whitespace control,
and optional output escaping. It depends on nothing but the Silver standard
library.

## Ownership and layering

- **Layer:** shared text processing. It sits below the workflows that serve
  models and below any application that formats text. A client supplies the
  template source and a data map; it does not carry its own scanner or
  expression evaluator.
- **Depends on:** the Silver standard library only — `math` (rounding,
  absolute value, powers, floor) and `exception`. It does not depend on the
  numeric core or on any other bundle in the artificial stack.
- **Owns:** template delimiters and whitespace control, the token kinds, the
  parse tree, the expression precedence ladder, the statement grammar, the
  dynamic value model, scope chains, filter and test dispatch, macros,
  inclusion, inheritance with block overrides, and output escaping.
- **Must not duplicate:** any later library that renders text from a template
  must import `Environment`, `Template`, and `Value` from this bundle. A
  serving layer, a chat workflow, or a document generator must not keep a
  second scanner or a second expression evaluator.
- **Must not contain:** numerical or model-architecture code. There is no
  matrix, no embedding, and no attention here.

## Modules

| Module | Source file | Responsibility |
| --- | --- | --- |
| `values` | `src/values.sr` | The tagged dynamic value and its operations. |
| `nodes` | `src/nodes.sr` | Parse-tree node kinds and node constructors. |
| `lexer` | `src/lexer.sr` | Token kinds, token stream, and the template scanner. |
| `parser` | `src/parser.sr` | Statement and expression parsing. |
| `context` | `src/context.sr` | Scope chains over the caller's data map. |
| `filters` | `src/filters.sr` | Built-in filters and the shared HTML escaping helper. |
| `tests` | `src/tests.sr` | Built-in tests, including comparison spellings. |
| `engine` | `src/engine.sr` | Environment, template, renderer, and the public render functions. |

The bundle entry is `src/engine.sr`. Every module declares its own
`mod export <name>;`.

## Public API

### `values`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| Value kinds | `int` constants: `valueUndefined`, `valueNone`, `valueBoolean`, `valueInteger`, `valueFloat`, `valueString`, `valueSequence`, `valueMapping`, `valueMacro`, `valueLoop` | The kind stored in a `Value`. |
| `Value` | class with public properties `kind`, `integer`, `number`, `boolean`, `text`, `items`, `members`, `safe`, `body`, `parameters`, `name` | One tagged value. `items` holds sequence elements, `members` holds mapping entries and loop attributes, and `body`, `parameters`, and `name` describe a macro. |
| `undefinedValue`, `noneValue` | `Value undefinedValue()`, `Value noneValue()` | The undefined and none values. |
| `booleanValue`, `integerValue`, `floatValue`, `stringValue` | `Value booleanValue(bool)`, `Value integerValue(int)`, `Value floatValue(float64)`, `Value stringValue(string)` | Scalar values. |
| `safeStringValue` | `Value safeStringValue(string)` | A string marked as already escaped. |
| `sequenceValue`, `mappingValue` | `Value sequenceValue(Value[])`, `Value mappingValue(dict<string, Value>)` | Container values. |
| `macroValue`, `loopValue` | `Value macroValue(string, string[], Node)`, `Value loopValue(int, int)` | A callable macro and the loop attribute carrier. |
| `isUndefined`, `isNone` | `bool isUndefined(Value)`, `bool isNone(Value)` | Kind checks. A null value counts as undefined. |
| `isTrue` | `bool isTrue(Value)` | Template truth: false for undefined, none, false, zero, and empty containers; true otherwise. |
| `typeName` | `string typeName(Value)` | A descriptive kind name. |
| `valueText` | `string valueText(Value)` | Rendering text. Undefined is the empty string, none is `none`, booleans are `true` and `false`, floats keep a `.0` suffix for integral values, and sequences use a bracketed comma-separated form. |
| `valueLength` | `int valueLength(Value)` | The length of a string, sequence, or mapping; zero otherwise. |
| `valueAt`, `valueMember` | `Value valueAt(Value, int)`, `Value valueMember(Value, string)` | Indexed and named lookup. Out-of-range and missing lookups return undefined. |
| `valueEquals`, `valueNumber` | `bool valueEquals(Value, Value)`, `float64 valueNumber(Value)` | Equality with numeric coercion between integer and float, and numeric projection for arithmetic. |
| `numberText` | `string numberText(float64)` | Float text that keeps a `.0` suffix for integral values. |

### `nodes`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| Node kinds | `int` constants from `nodeTemplate`, `nodeText`, `nodeOutput` through `nodeConditional` and `nodeElse` | The tag of a parse-tree node. |
| Literal kinds | `int` constants `literalNone`, `literalBool`, `literalInteger`, `literalFloat`, `literalString` | The payload kind of a constant node. The numbers match the value kinds so the renderer needs no conversion table. |
| `Node` | class with `kind`, `literalKind`, `text`, `integer`, `number`, `boolean`, `args`, `body`, `otherwise`, `names` | One node. `args` holds expression operands, `body` holds statements, and `otherwise` holds conditional branches. |
| Constructors | `newNode`, `textNode`, `noneNode`, `boolNode`, `integerNode`, `floatNode`, `stringNode`, `nameNode`, `unaryNode`, `binaryNode`, `unaryKindNode` | Build the corresponding node. A binary node's `text` is the operator. |

### `lexer`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| Token kinds | `int` constants `tokenData`, `tokenName`, `tokenString`, `tokenInteger`, `tokenFloat`, `tokenOperator`, `tokenVariableBegin`, `tokenVariableEnd`, `tokenBlockBegin`, `tokenBlockEnd`, `tokenCommentBegin`, `tokenCommentEnd`, `tokenRawBegin`, `tokenRawEnd`, `tokenEnd` | The kind of a token. |
| `Token` | `construct(int kind, string text, int line)`, `bool isName(string)`, `bool isOperator(string)` | One token with a source line number. |
| `TokenStream` | `construct(Token[])`, `current`, `look(int)`, `advance`, `isEnd`, `atName`, `atOperator`, `skipName`, `skipOperator`, `expectName`, `expectOperator`, `expectKind`, `offset`, `rewind` | Forward-only token access with lookahead and checked expectations. A failed expectation throws an exception naming the line. |
| `Lexer` | public delimiter, trim, and newline properties; `Token[] scan(string)` | The scanner. Defaults are `{{ }}`, `{% %}`, and `{# #}`. `trimBlocks`, `lstripBlocks`, and `keepTrailingNewline` match the usual three settings. |
| `tokenize` | `Token[] tokenize(string)` | Scan with the default settings. |

The scanner emits tokens for names, quoted strings with backslash escapes,
decimal numbers with underscore separators and exponents, and operators.
Two-character operators (`==`, `!=`, `>=`, `<=`, `//`, `**`) win over single
characters. A `-` immediately after an opening delimiter strips whitespace
before the construct; a `-` immediately before a closing delimiter strips
whitespace after it. A `+` in either position disables the automatic trim
settings for that construct. Comments are skipped. A raw block is emitted as
one data token between `{% raw %}` and `{% endraw %}`.

### `parser`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| `Parser` | `construct(Token[])`, `Node parseTemplate()` | Parse a token array into a template tree. |
| `parseTokens`, `parseSource` | `Node parseTokens(Token[])`, `Node parseSource(string)` | Parse tokens, or scan default delimiters and parse in one call. |

Expression precedence, from weakest to strongest:

| Level | Syntax |
| --- | --- |
| conditional | `a if condition else b` |
| `or`, `and`, `not` | short-circuit boolean operators |
| comparison | `==`, `!=`, `>`, `>=`, `<`, `<=`, `in`, `not in`, `is`, `is not` |
| addition | `+`, `-` |
| concatenation | `~` |
| multiplication | `*`, `/`, `//`, `%` |
| power | `**`, left associative |
| unary | `-`, `+` |
| postfix | `.name`, `[index]`, `(call)`, `|filter` |
| primary | literals, names, lists, mappings, parenthesized expressions |

Statement tags: `if`/`elif`/`else`/`endif`, `for`/`else`/`endfor`, `set`
(assignment and block form), `include`, `extends`, `block`, `macro`, `filter`
block, `with`, `print`, `break`, and `continue`. A `set` with no `=` captures
its block text into the variable.

### `context`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| `Context` | `construct(Context parent)`, `resolve`, `set`, `has`, `child` | A scope chain. `resolve` walks outward and returns undefined for a missing name; `child` creates a nested scope. |
| `newContext` | `Context newContext(dict<string, Value>)` | Build the root scope from a caller's data map. |

### `filters`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| `applyFilter` | `Value applyFilter(string, Value, Value[])` | Apply a named filter. Unknown names return the input unchanged. |
| `hasFilter` | `bool hasFilter(string)` | Whether the name is one of the built-in filters. |
| `escapeHtml` | `string escapeHtml(string)` | Escape `&`, `<`, `>`, `"`, and `'`. |

Built-in filters: `abs`, `attr`, `capitalize`, `count`, `d`, `default`,
`e`, `escape`, `first`, `float`, `forceescape`, `int`, `items`, `join`,
`last`, `length`, `list`, `lower`, `max`, `min`, `replace`, `reverse`,
`round`, `safe`, `sort`, `string`, `sum`, `title`, `tojson`, `trim`,
`unique`, `upper`, and `wordcount`. `d` aliases `default`, `e` and
`forceescape` alias `escape`, and `count` aliases `length`. `replace` accepts
an optional maximum replacement count. `default` accepts the usual boolean
flag that also replaces a falsy value.

### `tests`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| `applyTest` | `bool applyTest(string, Value, Value[])` | Apply a named test. Unknown names are false. |
| `hasTest` | `bool hasTest(string)` | Whether the name is one of the built-in tests. |

Built-in tests: `defined`, `undefined`, `none`, `boolean`, `true`, `false`,
`integer`, `float`, `number`, `string`, `sequence`, `mapping`, `iterable`,
`callable`, `even`, `odd`, `divisibleby`, `lower`, `upper`, `escaped`,
`filter`, `test`, `sameas`, `in`, and the comparison spellings `==`, `eq`,
`equalto`, `!=`, `ne`, `>`, `gt`, `greaterthan`, `>=`, `ge`, `<`, `lt`,
`lessthan`, `<=`, `le`.

### `engine`

| Type or function | Signature | Behavior |
| --- | --- | --- |
| `Environment` | public delimiter, escape, strictness, trim, and source-map properties; `addTemplate`, `hasTemplate`, `parse`, `templateFromString`, `templateByName`, `renderString`, `renderTemplate` | Configuration plus a map of named template sources. `parse` uses the configured delimiters. |
| `Template` | `construct(Environment, Node)`, `render(dict<string, Value>)` | A parsed template bound to an environment. Each render creates a fresh scope chain. |
| `Renderer` | `construct(Environment)`, `render`, `renderNodes`, `evaluate` | The tree walker. `evaluate` is public so a client can inspect an expression against its own context. |
| `renderTemplateString` | `string renderTemplateString(string, dict<string, Value>)` | Render one source string with default settings. |

A `for` loop binds the loop variable and a `loop` value with `index`,
`index0`, `revindex`, `revindex0`, `first`, `last`, and `length`. A macro call
binds its positional arguments, fills missing arguments from defaults, and
returns its rendered body as a value marked safe. `include` renders a named
source from the environment's map with the current scope. `extends` renders
the named parent with the child's blocks as overrides, and `super()` inside an
override yields the parent block's text.

## Build and test

The compiler is the bootstrap compiler in `silverc-rs`. The manifests live at
the project root, one per artifact: `jinja.srp` builds the bundle and
`jinja_checks.srp` builds the check program. A manifest may not name a path
outside its own project root, so every path in it is relative to this folder.

```powershell
# rebuild the bundle
& "E:\silver\silverc-rs\target\release\silverc.exe" "E:\silver\artificial\jinja\jinja.srp"

# compile the check program against the bundle
& "E:\silver\silverc-rs\target\release\silverc.exe" "E:\silver\artificial\jinja\jinja_checks.srp"

# run the checks
Set-Location "E:\silver\artificial\jinja\tests"; & ".\output\jinja_checks.exe"
```

Notes on the build:

- **The bundle build is not the validation gate.** Packing a bundle parses
  each module but does not type-check: its standard-library imports resolve
  only when a consumer links it. The check project is the real gate.
- A source-level project that lists these `src` files directly, instead of the
  bundle, cannot resolve the `math` calls inside library modules. Build the
  bundle and compile consumers against it.
- The check program writes nothing to disk; it only prints.

## Validation performed

`tests/jinja_checks.sr` is the check program for this bundle. It prints
values; it does not assert them, and it exits `0` regardless of what it
prints. A passing run means the bundle compiles, links, and runs — the printed
lines still have to be read. Both the bundle build and the check build were
run with the bootstrap compiler, and the check program was executed.

| Area | What is printed |
| --- | --- |
| Printing and literals | Interpolation of a string, an undefined name, and a mapping attribute; list and mapping literal text. |
| Expressions | Arithmetic, string concatenation, comparisons, conditional selection, boolean operator results, and attribute and index access. |
| Statements | If/elif/else, a loop with all `loop` attributes, the empty-loop branch, break, nested loops, both `set` forms, and `with` scope exit. |
| Filters and tests | Case filters, capitalization, joining, length, integer conversion, rounding, two chained filters, `default` with and without the falsy flag, counted replacement, sorting, reversing, JSON rendering, and six tests. |
| Macros and text | A macro with a default argument and an explicit override, a filter block, a skipped comment, a raw block, and explicit whitespace trimming. |
| Sources | Inclusion through the source map and inheritance with two block overrides plus `super()`. |
| Options and errors | HTML escaping with a safe value, custom delimiters for both printed expressions and statements, strict undefined, and a syntax error carrying a line number. |

Not covered by the check program: the `continue` statement, the `print` tag,
`trimBlocks` and `lstripBlocks`, many of the built-in filters and tests, macro
definitions with more than two parameters, and include inside a loop.

## Known limitations

- **A module-level variable is immutable.** The library keeps mutable state in
  class instances (the environment's source map, the renderer's overrides,
  scope dictionaries, and value containers) rather than module globals.
- **No function values or virtual dispatch.** A caller cannot register a
  custom filter, test, loader callback, or macro as a behavior. Filters and
  tests are dispatched by name through the two shared tables, and template
  sources are supplied as a `dict<string, string>` map. This is recorded in
  `artificial/language gaps/caller_supplied_behavior.md`.
- **No sandbox.** Templates are rendered with the same authority as the caller.
  Do not render an untrusted template in a context that holds secrets.
- **Inheritance is one level deep.** A child can override the blocks of one
  parent. A parent that itself extends another template loads that other
  template independently, and a block override is not forwarded through two
  levels. `super()` is a safe string value rather than a block-reference object.
- **Include uses the source map only.** There is no built-in file loader; a
  client that wants files reads them and calls `Environment.addTemplate`. An
  unknown template name renders as empty text.
- **Raw blocks need the exact end spelling.** The scanner looks for the text
  `{% endraw %}` with single spaces. Whitespace-control variants and custom
  delimiters are not applied to the end tag.
- **Line statements and line comments are not supported.** Only the three
  paired delimiters are recognized.
- **No `import` or `from` tags and no call blocks.** Macros are defined and
  called in the same template. Recursive loops, `loop.cycle`, `loop.changed`,
  `loop.previtem`, and `loop.nextitem` are not provided.
- **No `for ... if` filtering and no tuple assignment.** A `for` binds one
  variable; a `set` binds one name. The `autoescape` tag and per-template
  escaping switches are not supported; escaping is an environment-wide
  setting.
- **Dotted filters and tests are parsed but not registered.** A name such as
  `a.b` reaches the dispatcher; no built-in uses a dotted name.
- **Power always yields a float.** `2 ** 3` renders as `8.0`, while integer
  addition, subtraction, and multiplication keep integer results. Integer
  division uses floor division (`//`).
- **Mapping values render as `{...}`.** Their contents are available through
  `tojson`, `items`, `keys`, `values`, and attribute or index access, but the
  default text form is deliberately short.
- **String positions are byte positions.** Indexing, slicing, and `length`
  are byte based. A multi-byte character occupies several positions.
- **Undefined values are permissive by default.** They render as empty text
  and are falsy. `strictUndefined` raises only when an undefined *name* is
  evaluated; arithmetic, tests, and filters on an undefined value still use
  the permissive rules. Filtering and arithmetic never raise for an unknown
  filter or test name.
- **The expression evaluator is an interpreter.** There is no generated code
  and no compiled template cache. A bundle already ships minified source, so
  a separate bytecode cache would add no execution path.
- **No internationalization, async rendering, optimizer, or extensions.**
  Those capabilities depend on host-language facilities this design does not
  use.

## Ownership notes and future work

- Any client that formats text from a template imports `Environment` and the
  `Value` constructors from this bundle. It builds the data map and, when it
  needs named templates, fills the environment's source map. It must not
  carry a second scanner or expression interpreter.
- HTML escaping lives in `filters.escapeHtml`; a workflow that needs the same
  escaping for text outside a template must import it instead of writing a
  second escaper.
- The value model is the shared home for dynamic values. A later library that
  needs a tagged scalar, sequence, or mapping can reuse `Value` and its
  helpers rather than defining its own.
- Capabilities that belong here but are not written yet: another inheritance
  level, file and composed loaders, import tags, call blocks, line statements,
  `for` filtering, loop helper attributes, more filters and tests, and a
  native rendering mode.
