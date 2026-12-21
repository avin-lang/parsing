# parsing

Parser combinators for [Avin](https://github.com/avin-lang/avin). A grammar is a set of Avin values
joined by operators that read like the grammar itself: `p ~ q` is `p` then `q`, `p | q` is `p` or
else `q`, and `p ^^ f` turns what `p` read into a value.

A grammar reads text, or a sequence of tokens a lexer has already made: every combinator is written
once, against the `Reader` both kinds of input extend, and only the leaves differ.

The library is written as literate Avin. Its four source files are Markdown documents that explain
the design as they go, and are worth reading in this order:

1. [`input.lavin`](dev/avinlang/parsing/input.lavin): the reader, the text being parsed, positions,
   white space, and what a parse answers.
2. [`parser.lavin`](dev/avinlang/parsing/parser.lavin): the rule, every combinator, and running a
   grammar.
3. [`leaves.lavin`](dev/avinlang/parsing/leaves.lavin): the parsers that read text directly:
   characters, literals, names, numbers and strings.
4. [`tokens.lavin`](dev/avinlang/parsing/tokens.lavin): reading a token stream: the reader of
   tokens, the token leaves, and `TokenParsers`.

## Using it

Name it in your package's `avin.hocon`:

```hocon
dependencies {
  parsing { git = "github.com/avin-lang/parsing", version = "0.7.0" }
}
```

and import from the module `dev.avinlang.parsing`.

## An example

Arithmetic expressions, evaluated as they are parsed: `+` and `-` below `*` and `/`, below a
right-grouping `^`, with unary minus and parentheses. White space between tokens is skipped.

```avin
import dev.avinlang.parsing.{Error, Failure, Parser, Success, chainl1, chainr1, literal, parseAll, wholeNumber}

power(base: long, exponent: long) -> long
    var result: long = 1
    for _ in 0..<exponent
        result *= base
    result

// An operator: the literal, yielding the function it applies.
op(text: string, f: @sendable (long, long) -> long) -> Parser[(long, long) -> long] = literal(text) ^^^ f

lazy val number: Parser[long] = wholeNumber ^^ (s -> s.toLongOption().getOrElse(0))

lazy val atom: Parser[long] = number
    | literal("(") ~> expr <~ literal(")")
    | literal("-") ~> atom ^^ (n -> -n)

lazy val factor: Parser[long] = chainr1(atom, op("^", power), power, 1)

lazy val term: Parser[long] = chainl1(factor, op("*", (a, b) -> a * b) | op("/", (a, b) -> a / b))

lazy val expr: Parser[long] = chainl1(term, op("+", (a, b) -> a + b) | op("-", (a, b) -> a - b))

main()
    for text in ["1 + 2 * 3", "2 ^ 3 ^ 2", " -(2 + 3) * -2 ", "2 * (3 + 4", "1 + * 2"]
        parseAll(expr, text) match
            Success(n, _) -> println(s"$text = $n")
            Failure(msg, next) -> println(s"$text: ${next.pos()}: $msg")
            Error(msg, next) -> println(s"$text: ${next.pos()}: $msg")
```

```text
1 + 2 * 3 = 7
2 ^ 3 ^ 2 = 512
 -(2 + 3) * -2  = 10
2 * (3 + 4: 1:11: expected `^`, `*`, `/`, `+`, `-` or `)`, found end of input
1 + * 2: 1:5: expected whole number, `(` or `-`, found '*'
```

## Combinators

The methods of a parser:

| Form | Parses | Value |
| --- | --- | --- |
| `p ~ q` | `p` then `q` | `(a, b)` |
| `p ~> q` | `p` then `q` | `q`'s |
| `p <~ q` | `p` then `q` | `p`'s |
| `p ~! q` | `p` then `q`, committed: once `p` has succeeded, `q`'s failure fails the parse | `(a, b)` |
| `p \| q` | `p`, or else `q` from where `p` started | either's |
| `p \|\|\| q` | `p` and `q` from the same place, whichever reads further; `p` when they tie | either's |
| `p ^^ f`, `p.map(f)` | `p` | `f(a)` |
| `p ^^^ v` | `p` | `v` |
| `p ^? f` | `p`, failing where the `PartialFunction` `f` is not defined at its value | `f(a)` |
| `p.^?(f, error)` | the same, the failure expecting `error(a)` | `f(a)` |
| `p.flatMap(f)`, `p into f`, `p >> f` | `p`, then the parser `f(a)` | that parser's |
| `p.filter(pred)`, `p.withFilter(pred)` | `p`, failing where `pred` refuses its value | `p`'s |
| `p.named(n)` | `p`, which shows as `Parser (n)` | `p`'s |
| `p.withFailureMessage(msg)` | `p`, reported as expecting `msg` when it fails at its first character | `p`'s |
| `p.withErrorMessage(msg)` | `p`, reported as expecting `msg` when it fails past a commit point | `p`'s |

The functions that make a parser of others:

| Form | Parses | Value |
| --- | --- | --- |
| `rep(p)` | `p` as many times as it succeeds, none included | `List[T]` |
| `rep1(p)` | the same, at least once | `List[T]` |
| `rep1(first, p)` | `first`, then `p` as many times as it succeeds | `List[T]` |
| `repN(n, p)` | `p` exactly `n` times | `List[T]` |
| `repsep(p, q)` | `p` separated by `q`, none included | `List[T]` |
| `rep1sep(p, q)` | the same, at least one | `List[T]` |
| `opt(p)` | `p` or nothing | `Option[T]` |
| `chainl1(p, q)` | `p` separated by `q`, a `Parser[(T, T) -> T]`, combined from the left | `T` |
| `chainl1(first, p, q)` | `first`, then `p` after each `q`, a `Parser[(T, U) -> T]`, combined from the left | `T` |
| `chainr1(p, q, combine, first)` | `x₀ q₁ x₁ … qₙ xₙ`, folded from the right: `combine(x₀, f₁(x₁, … fₙ(xₙ, first)))` | `U` |
| `commit(p)` | `p`, whose failure fails the parse | `p`'s |
| `recover(p, sync, onError)` | `p`; where it fails, the error is kept and `sync` skips from it | `p`'s, or `onError(msg, pos)` |
| `positioned(p)` | `p`, after white space, its value (a `Positional`) positioned where `p` began unless it already has a position | `p`'s |
| `guard(p)` | `p`, reading nothing | `p`'s |
| `notFollowedBy(p)` | nothing, where `p` fails; what `p` expected is no part of a failure's message, and where `p` succeeds just after a `literal`, the failure expects that literal | `()` |
| `phrase(p)` | `p`, then white space, then the end of the text | `p`'s |
| `log(p, name)` | `p`, printing where it was tried and what it answered | `p`'s |
| `success(v)` | nothing | `v` |
| `failure(msg)` | nothing: fails, expecting `msg` | |
| `err(msg)` | nothing: fails past a commit point, expecting `msg` | |

Every name with a `~` in it binds tightest, then `^^`, `^^^` and `^?`, then `|` and `|||`, so a
rule reads as written: `a ~ b ^^ f | c ~ d` is `((a ~ b) ^^ f) | (c ~ d)`. A rule of several
alternatives spans lines, each line after the first indented and starting with its `|`.

## Leaf parsers

The character parsers read exactly what they are told to, white space included:

| Parser | Reads | Value |
| --- | --- | --- |
| `elem(kind, pred)` | one character `pred` accepts, described as `kind` | `char` |
| `elem(c)`, `accept(c)` | exactly the character `c` | `char` |
| `acceptIf(pred, err)` | one character `pred` accepts, failing as expecting `err(c)` | `char` |
| `acceptMatch(expected, f)`, `accept(expected, f)` | one character the `PartialFunction` `f` is defined at | `f(c)` |
| `acceptSeq(cs)`, `accept(list)` | exactly the characters given, in order | `List[char]` |

The token parsers skip white space first:

| Parser | Reads | Value |
| --- | --- | --- |
| `literal("text")` | exactly `text` | `string` |
| `ident` | a letter or `_`, then letters, digits and `_`; letters in any script | `string` |
| `wholeNumber` | an optional `-` and decimal digits | `string` |
| `decimalNumber` | digits with an optional `.` and digits, or `.` and digits | `string` |
| `floatingPointNumber` | an optional `-`, a decimal number, an optional exponent, an optional `f`, `F`, `d` or `D` | `string` |
| `stringLiteral` | a double-quoted string with `\"`, `\'`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX` | `string`, as written |

The numbers and strings answer their text, for the grammar to convert to the type it wants.
The character tests for `elem` and `acceptIf` are the core `char` methods: `c.isDigit`, `c.isLetter`, `c.isLetterOrDigit`, `c.isWhitespace`. A parser the library
does not offer is made by giving the function: `Parser(input -> …)`, using `input.atEnd()`,
`input.first()`, `input.offset`, `input.handleWhiteSpace()` and `input.fail(what)`. White space
can hold an error, so a parser that skips it checks: `if not input.handleWhiteSpace() then return
None`.

## Running a grammar, and white space

`parse(p, text)` reads as much of `text` as `p` takes. `parseAll(p, text)` is `parse(phrase(p),
text)`: it must read all of it, white space at the end included. Both answer a `ParseResult`:

| Case | Meaning |
| --- | --- |
| `Success(result, next)` | the value, and the input where the parser stopped |
| `Failure(msg, next)` | the message, and the input at the furthest place any alternative reached |
| `Error(msg, next)` | the same, past a commit point, so no other alternative was tried |

with `r.successful()`, `r.isEmpty()`, `r.get()` (which traps on a failure), `r.getOrElse(v)`,
`r.map(f)`, `r.next()`, whose `pos()` is the line and column, and `r.errors()`: every error the
parse met, as a `ParseError(msg, pos, committed)` that shows as `line:column: msg`, those `recover`
went on past and then the failure the parse ended in, empty when the text was right. A result shows as
`[1:3] parsed: 42`, ``[2:5] failure: expected `,` or `]`, found '4'`` or `[1:2] error: …`.

The message is the furthest place any alternative reached, every distinct thing expected there in
the order the grammar tried them, and what was found. `withFailureMessage("value")` reports a
failure that got no further than a rule's first character as expecting `value`. A commit point,
`p ~! q`, `commit(p)` or `err(msg)`, stops backtracking where the grammar knows which rule it is in,
so the error names what that rule expected.

White space belongs to the grammar. The module's `parse` and `parseAll` skip white space in any
script; a grammar that wants otherwise is an object that is a `RegexParsers`, overrides
`whiteSpace()` or `skipWhitespace()`, and is run with its own `parse` and `parseAll`:

```avin
object Config: RegexParsers
    // Comments run from `#` to the end of the line, and count as white space.
    override whiteSpace() -> Parser[unit] = rep(elem("white space", c -> c.isWhitespace) ^^^ () | literal("#") ~ rep(elem("comment", c -> c != '\n')) ^^^ ()) ^^^ ()

    lazy val entry: Parser[(string, string)] = ident ~ (literal("=") ~> ident)

main()
    println(Config.parseAll(rep(Config.entry), "a = b  # one\nc = d"))
```

An `override skipWhitespace() -> bool = false` makes a grammar read every character itself.

Nothing white space expects is part of a message, but white space can be wrong: a comment never
closed. The white space parser says so with a commit point, and that is an error of the text,
reported as the last thing white space expected, where it expected it, so `err` reports its message
where it stands:

```avin
lazy val unclosed: Parser[unit] = guard(acceptSeq("/*".chars)) ~> err("`*/` to close the comment that begins here")
```

The token about to be read fails with the error, which is final.

## Recovering from errors

`recover(p, sync, onError)` lets a grammar report every mistake in a text rather than the first.
Where `p` fails, committed or not, the failure becomes an error with its message and position, the
input's record of what was expected and its commit are cleared, `sync` skips from where the error
was to a place the grammar can read from again, and the value is `onError(msg, pos)`, a node
standing for what could not be read. The result's `errors()` then lists every error in order:

```avin
import dev.avinlang.parsing.{Parser, elem, ident, literal, opt, parseAll, recover, rep}

lazy val stmt: Parser[string] = ident <~ literal(";")

lazy val toSemi: Parser[unit] = rep(elem("text", c -> c != ';')) ~ opt(elem(';')) ^^^ ()

main()
    val r = parseAll(rep(recover(stmt, toSemi, (msg, at) -> "?")), "a; b c; 1; d;")
    println(r)
    for e in r.errors()
        println(e)
```

```text
[1:14] parsed: [a, ?, ?, d]
1:6: expected `;`, found 'c'
1:9: expected identifier, found '1'
```

The choices made, and why:

- **Named `recover`, its handler given the message and the position**, like `onError(msg, at)`
  everywhere else in the library's vocabulary: `Failure(msg, next)`, `err(msg)`. A `ParseError`
  carries the same two and whether the failure was past a commit point.
- **The errors live on the input, and `errors()` reads them from any result.** `Success`,
  `Failure` and `Error` keep their meaning and their fields, so a grammar written before reads
  exactly as it did; a successful parse that recovered is a `Success` whose `errors()` is not
  empty. The alternative, a fourth case, would have broken every `match` on a result.
- **`sync` skips from the error, not from where `p` began.** Going back over text that read
  correctly can stop early in a rule spread over lines, and loses nothing the error position does
  not already say. A grammar that wants to know where the rule began reads it first:
  `here.flatMap(at -> recover(p, skipFrom(at), …))`.
- **A `sync` that fails refuses the recovery**: the `recover` fails as `p` did, with everything
  `p` expected and its commit, as though it had not been tried. A grammar leaves an error to an
  outer rule this way: Kite's statement skip refuses at a line that begins a declaration, so a
  block left open is one error, its missing `}`.
- **Progress is guaranteed**: where `p` and `sync` together read nothing, one character is
  skipped. The skip is not taken when only `sync` read nothing, since a `sync` that stops in front
  of a closing `}` has done its job, and the `}` belongs to the block. A `recover` that fails again
  at the place of the error before it reports one error, not two.
- **The end of the text is not recovered from**: there is nothing after it to resume, so the
  failure goes on to the rules around and is the failure the parse ends in, with everything the
  grammar expected there.
- **An abandoned alternative takes its errors with it**: `|`, `|||`, `opt`, the repetitions and the
  look aheads drop the errors of a reading they go back from. Inside a look ahead and inside white
  space, a `recover` is only `p`.

## Parsing tokens

A language whose blocks are marked by indentation is easier to lex first and parse after: the lexer
decides once where a block opens and closes, and emits `Indent`, `Dedent` and `Newline` tokens for
the grammar to read. Such a grammar reads a `Tokens[E]` instead of text.

A rule is a `Rule[-I: Reader, +T]`: what it reads, and what it yields. `Parser[T]` is
`Rule[Input, T]`, a rule over text; a rule over tokens of type `E` is a `Rule[Tokens[E], T]`. The
combinators take rules over any reader, and `success`, `failure` and `err`, which read nothing, are
`Rule[Reader, T]`, so they join a rule over text or over tokens.

| API | Meaning |
| --- | --- |
| `Tokens(items, describe, span, end)` | the tokens `items` as a reader: `describe(t)` shows a token in a message, `span(t)` is where it begins in the source, `end` where the source ends |
| `token(t)` | the token `t` exactly, by `==`, expected as `describe(t)` |
| `token(what, p)` | a token the predicate `p` accepts, expected as `what` |
| `tokenMatch(what, f)` | what the `PartialFunction` `f` makes of a token it is defined at, expected as `what`: a token's payload |
| `trait TokenParsers[E]` | a grammar of tokens: overrides `describe` and `span` (and `endOf`, the end of input after the tokens), and has the three leaves and `parse(p, items[, end])`, `parseAll(p, items[, end])` |
| `parse(p, reader)`, `parseAll(p, reader)` | any rule over any reader |

```avin
object Blocks: TokenParsers[Tok]
  override describe(t: Tok) -> string = t.shown
  override span(t: Tok) -> Position = t.where
  lazy val name: Rule[Tokens[Tok], string] = tokenMatch("name", match Name(n, _) -> n)
  lazy val block: Rule[Tokens[Tok], List[string]] = token(Indent()) ~> rep1(name <~ token(Newline())) <~ token(Dedent())
```

Positions come from the tokens: a failure at a token is reported at `span` of it, the end of input
at `end`, so ``2:5: expected `=`, found 1`` points at the source, never at an index in the stream.
Messages, commit points, look aheads, `positioned` and `recover` work as they do on text; a
`recover` that reads nothing skips one token. A token stream has no white space, so nothing is
skipped between tokens.

`token(t)` compares by `==`, so a token type that carries its place in the source gives the place a
type whose values all compare equal, and a default: `token(Indent())` then reads an indent wherever
it stands. `tokens.lavin` shows it, and [`tests/blocks.avin`](tests/blocks.avin) is a whole
indentation language lexed and parsed this way.

## Blocks marked by indentation

An indentation language's lexer is written with the string combinators and keeps no offside
bookkeeping of its own: it marks where each line begins with a token holding the line's `Margin`,
and a `Layout` replaces the marks with the language's indent, dedent and newline tokens, reporting
every badly indented line while it carries on. [`layout.lavin`](dev/avinlang/parsing/layout.lavin)
is the rule in full.

| API | Meaning |
| --- | --- |
| `margin` | the spaces and tabs a line begins with, as a `Margin(width, tabbed, start, text)`; skips no white space and always succeeds |
| `lineBreak` | `\r\n` or `\n`, after white space, expected as `end of line` |
| `spanned(p)` | the value of `p` as a `Spanned(value, start, end)`: where it began, after white space, and where it ended |
| `trait Layout[E]` | a language's layout: overrides `lineStart(t)`, the margin a mark holds; `indentToken(m)`, `dedentToken(m)`, `newlineToken(at)`, the tokens it adds; `tokenEnd(t)`; and optionally `step()` (0, any deeper, by default), `continues(t)`, `opens(t)`, `closes(t)` and `trivia(t)` |
| `rules.layout(items, end)` | a `LaidOut(tokens, errors)`: the tokens laid out, and the `LayoutError`s in order of their lines |
| `TabIndent(m)`, `UnevenIndent(m, outer, step)`, `Misaligned(m, inner, outer)` | a tab in a margin; a block indented other than `step`; a line that lines up with no open block. Each has `margin()`, `pos()` (the start of its line), `message()`, and shows as `line:column: message` |

A line opens a block where it is indented further than its block, closes every block it leaves
where it is indented less, and ends the line above with a newline placed where that line's last
token ended; indents and dedents stand at the line's margin, and the end of the text ends the last
line and closes every open block there. A blank line, or one holding only trivia, is no line. A
line beginning with a token that `continues`, indented further than its block, carries on the line
above. Between a token that `opens` and one that `closes`, line ends are white space. A tab is
reported and the line read one step into its block, or in its block where it is not indented
further; a block indented other than `step` is reported and opens where its line is; a line between
its block and the one outside it is reported and stays in its block, which is indented as the line
is from then on.

```avin
object Lexer: RegexParsers
  override whiteSpace() -> Parser[unit] = rep(elem("space", c -> c == ' ' or c == '\t')) ^^^ ()
  lazy val word: Parser[Tok] = spanned(ident) ^^ (s -> Word(s.value, s.start, s.end))
  lazy val line: Parser[List[Tok]] = (margin ^^ (m -> Mark(m))) ~ rep(word) ^^ (match (m, ts) -> m :: ts)
  lazy val lines: Parser[List[List[Tok]]] = repsep(line, lineBreak)

object Lines: Layout[Tok]
  override lineStart(t: Tok) -> Option[Margin] = t match
    Mark(m) -> Some(m)
    _ -> None
  override indentToken(at: Margin) -> Tok = Indent(at.text)
  override dedentToken(at: Margin) -> Tok = Dedent(at.text)
  override newlineToken(at: Position) -> Tok = Newline(at)
  override tokenEnd(t: Tok) -> Position = t.end
  override step() -> int = 2

val laid = Lines.layout(Lexer.parseAll(Lexer.lines, text).get().flatMap(l -> l).toVector, endOfText)
```

`tests/blocks.avin` lexes Blocks this way, and `tests/layout_tests.avin` gives a second token type
a two-column step, `.` continuation lines, brackets and comments kept as trivia.

## Recursive grammars

Module-level rules are `lazy val`s, and they may refer to each other and to themselves in any
order: every combinator takes the parsers it is given by name, and reads one the first time the
parser it made runs, when every rule is complete. The receiver of a method is the exception, made
when the method is called, so a rule may not begin with itself, which would loop in any case.

Each level of nesting is a few calls deep, so the depth a text can nest is bounded by the stack of
the thread parsing it: a few thousand levels of parentheses on the main thread, more on a thread
spawned with a larger stack.

A grammar is sendable, so one held in a module-level value may be run by any thread. A parser holds
a `@sendable` function, and every combinator takes its parsers and functions `@sendable`, so what a
grammar captures is checked where it is written: an operator's function is `@sendable (long, long)
-> long` in `op` above, and a parser cannot yield a mutable value it shares, such as an `object`
with a `var`.

## Kite: a demo language

[`examples/kite`](examples/kite) is a small interpreted language, Kite, whose parser is written with
this library: [`SPEC.md`](examples/kite/SPEC.md) is its grammar, operator table and line-end rule,
and [`kite/grammar.lavin`](examples/kite/kite/grammar.lavin) is that grammar as a literate Avin
file. It shows a grammar owning its white space (nested comments, and line ends that end
statements except inside brackets or after an operator), a string's interpolation as a switch
between character parsers and token parsers, two modes of one set of expression rules, errors
that name the bracket left open, ``expected `)` to close `(` at 3:13``, and every syntax error in a
file reported, resynchronising at line ends, `}`, `fn` and `type`. Behind the parser are a checker,
which reports every mistake in a file, and a tree-walking evaluator. It is a package of its own, so
nothing that depends on this library compiles it:

```
cd examples/kite
avin test .
avin run . -- run samples/geometry.kite
avin run . -- check samples/geometry.kite
avin run . -- parse samples/geometry.kite
```

## Design notes

- A rule is `Rule[-I: Reader, +T]`, contravariant in what it reads, so a rule over any reader
  (`success`, `failure`, `err`) is a rule over text and over tokens. A combinator joining two rules
  is `[J: I]`: it reads what both read. **Review with the user:** the alternative, a separate
  family of combinators for tokens, would have doubled the library.
- `ParseResult.next()` answers a `Reader`, not an `Input`, so one result type serves both inputs;
  a program that read `next().first()` now reads `next().describeAt(at)` or matches on the reader.
  **Review with the user:** a `ParseResult[I, T]` keeping the reader's type would keep `first()`,
  at the price of a second type argument in every signature that names a result.
- A token's description and position are given to the reader, as `describe` and `span`, rather than
  asked of the token through a trait it implements, so a lexer's token type needs nothing added to
  it. **Review with the user:** a `Token` trait with `describe` and `span` would be shorter to set
  up, but would tie every token type to the library.
- `token(t)` reads by `==`. A token type that carries its source position makes the position's
  type compare equal for every value, and defaults it, so a grammar writes `token(Indent())`.
  **Review with the user:** the alternative, a `Tokens` holding positions beside the tokens
  (`Vector[(E, Position)]`), keeps tokens free of positions but splits what the lexer makes in two.
- The end of input after the last token defaults to that token's position, or `1:1` for an empty
  stream; `TokenParsers.endOf` or an `end` argument places it exactly.
- The layout reads the lexer's own token stream, in which a token of the language's type marks each
  line with its `Margin`, rather than a callback the lexer calls at each line. The lexer then stays
  a plain grammar of text, and the layout is a function of tokens, tested apart from any lexer.
  **Review with the user:** a callback would spare the mark case in the token type, but would tie
  the layout to the lexer's control flow.
- Bracket depth is kept by the layout, from `opens` and `closes` on tokens, so the lexer marks
  every line, inside brackets too, and the marks there are dropped. An unmatched closer leaves the
  depth at 0; a bracket never closed holds every line end to the end of the text. **Review with the
  user.**
- A line continues the one above only when its first token `continues` and it is indented further
  than its *block*, not than the line above, as fettle's rule has it. **Review with the user.**
- A tab counts one column in `Margin.width`, but the layout does not trust it: the line is read one
  `step` into its block where it is indented further, in its block otherwise (with a step of 0, at
  its counted width where that is deeper), so one tab is one error. **Review with the user.**
- A misaligned line stays in its inner block, whose indentation becomes the line's, so the lines
  after it at that indentation stay there without further errors. **Review with the user.**
- Every error is at the start of its line (`margin().start`), and keeps the margin, so a language
  can report the span from the line's start to its text, or name widths in its own words.
  **Review with the user.**
- Trivia on a line that holds other tokens stay where they are, before that line's newline; trivia
  on lines of their own are held and come after the newline ending the line above and before the
  next line's indents or dedents. **Review with the user.**
- Dedents at the end of the text stand at `end`, given to `layout`, as a `Margin` of width 0, not
  where the last line ended. **Review with the user.**
- `spanned(p)` answers a `Spanned(value, start, end)` rather than a tuple, so a lexer reads
  `s.start` and `s.end` by name; it is how a token of a `data` type, which cannot be `Positional`,
  is placed. **Review with the user.**

## Changes in 0.7.0

Needs avin 0.0.81, where `not` is an operator and so names no function.

| 0.6.1 | 0.7.0 |
| --- | --- |
| `not(p)` | `notFollowedBy(p)` |

## Changes in 0.6.1

New: `margin`, `lineBreak`, `Margin`, `trait Layout[E]`, `LaidOut`, `LayoutError` and `spanned`, as
*Blocks marked by indentation* describes. Nothing that compiled with 0.6.0 changes. The Blocks test
language's lexer is now written with the string combinators and a `Layout`; its comments run from
`#` to the end of the line, a tab between tokens is white space, and its last dedents stand at the
end of the text.

## Changes in 0.6.0

New: `recover(p, sync, onError)`, `r.errors()` and `ParseError`, as *Recovering from errors*
describes. A grammar that does not recover reads as before, with two exceptions:

| 0.5.1 | 0.6.0 |
| --- | --- |
| a commit inside the white space parser committed nothing and reported nothing | it is an error of the text, reported where white space last expected something |
| `input.handleWhiteSpace()` answered nothing | it answers `false` where white space held an error, and the parser skipping it fails |
| `literal(x) <~ not(y)` failing at `y` recorded nothing: ``unexpected 'f'`` | it expects `x` where `x` began: ``expected `if`, found 'i'`` |

[Kite](examples/kite) now reports every syntax error in a file, and its unclosed comment is an
error of its white space.

New: grammars of tokens, as *Parsing tokens* describes: `Rule[I, T]`, `Reader`, `Tokens`, `token`,
`tokenMatch`, `TokenParsers`, and `parse` and `parseAll` over any reader. A grammar of text compiles
as before, Kite unchanged, with these exceptions:

| 0.5.1 | 0.6.0 |
| --- | --- |
| `Parser[T]` a class | `Parser[T]` a name for `Rule[Input, T]`; `Parser(run, name)` makes one as before |
| `r.next()` and the input in `Success`, `Failure` and `Error` an `Input` | a `Reader`: `offset`, `pos()`, `atEnd()` and `describeAt(at)` are there, `first()` is an `Input`'s |

## Changes in 0.5.1

`Positional` holds the position itself, in a field, so a node class conforms to it and writes
nothing else:

```avin
class Name(val text: string): Positional
```

| 0.5.0 | 0.5.1 |
| --- | --- |
| each class kept a `var` and overrode `pos()` and `setPos(p)` | the trait's field `var pos: Option[Position]`, read as `n.pos` and assignable |
| `setPos(p)` set the position as each class wrote it | the trait's `setPos(p)` sets it only while there is none |

A trait holding a field is conformed to by a class or an object, so a positioned node type is a
class.

## Changes in 0.5.0

| 0.4.0 | 0.5.0 |
| --- | --- |
| `notFollowedBy(p)` | `not(p)` |
| `p into f` only | `p >> f` as well, at the precedence of a shift |
| `rep`, `rep1`, `repN`, `repsep`, `rep1sep` answer a `Vector[T]` | they answer a `List[T]`; the pairs of `~` are as before |
| `positioned(p)` answers `(T, Position)` | `positioned(p)` needs `T: Positional` and answers `T`, with its position set unless already set |
| `floatingPointNumber` ends at the exponent | it also takes a trailing `f`, `F`, `d` or `D` |
| `isDigit`, `isLetter`, `isSpace` exported | the core `char` methods `isDigit()`, `isLetter()`, `isLetterOrDigit()`, `isWhitespace()`; `isDigit` accepts a digit of any script |
| `print` in the examples | `println`, since `print` no longer ends the line |

## Changes in 0.4.0

The library's names now follow the standard vocabulary of parser combinators. A grammar written for
0.3.0 changes as follows.

| 0.3.0 | 0.4.0 |
| --- | --- |
| `p.parse(text)` → `Result[T, ParseError]` | `parseAll(p, text)` → `ParseResult[T]` |
| `p.parsePrefix(text)` → `Result[(T, int), ParseError]` | `parse(p, text)`, whose `next().offset` is where it stopped |
| `ParseError(position, expected, found)` | `Failure(msg, next)` and `Error(msg, next)`, `next.pos()` the position |
| `chainLeft(p, op)` | `chainl1(p, op)` |
| `chainRight(p, op)` | `chainr1(p, op, combine, first)`, folding into `first` |
| `repSep`, `rep1Sep` | `repsep`, `rep1sep` |
| `p.label(what)` | `p.withFailureMessage(what)` |
| `p.filter(what, pred)` | `p.filter(pred).withFailureMessage(what)` |
| `p.opt()`, `p.commit()`, `p.positioned()` | `opt(p)`, `commit(p)`, `positioned(p)` only |
| `lit("text")` | `literal("text")`, which skips white space first |
| `lit('c')` | `elem('c')` or `accept('c')` |
| `satisfy(what, pred)` | `elem(what, pred)` |
| `takeWhile(pred)`, `takeWhile1(what, pred)`, `digits` | `rep(elem(what, pred))`, `rep1(elem(what, pred))` |
| `integer`, `decimal` | `wholeNumber`, `floatingPointNumber`, answering the text |
| `stringLiteral`, answering the decoded text | `stringLiteral`, answering the text as written |
| `token(p)`, `symbol("text")`, `whitespace` | white space skipped by the token parsers, set by a `RegexParsers` |
| `eof` | `phrase(p)` |
| `input.text`, `input.current()` | `input.source`, `input.first()` |

New: `p ||| q`, `p ^? f`, `p into f`, `p.withFilter(f)`, `p.named(n)`, `p.withErrorMessage(msg)`,
`rep1(first, p)`, `repN(n, p)`, `chainl1(first, p, q)`, `phrase(p)`, `log(p, name)`, `err(msg)`,
`elem`, `accept`, `acceptIf`, `acceptMatch`, `acceptSeq`, `decimalNumber`,
`RegexParsers` with `whiteSpace()` and `skipWhitespace()`, and `ParseResult` with `Success`,
`Failure` and `Error`.

## Tests

```
avin test .
```
