# 2. Lexical Grammar

### Tokens

`Identifier, Number, String, LParen, RParen, LBracket, RBracket, LCurly,
RCurly, Colon, Comma, Dot, Ellipsis, Plus, Minus, Star, Slash, PlusEq,
MinusEq, StarEq, SlashEq, Percent, Equal, EqualEqual, Greater, Less,
GreaterEqual, LessEqual, Bang, BangEqual, RArrow, And, Or, If, Elif, Else,
End, Fn, Return, While, For, In, Break, Continue, Import, Local, Auto, Try,
Catch, Eof`.

### Comments

- Line comment: `#` to end of line.
- Block comment: `#[ ... ]#` — **non-nesting** (the first `]#` closes it
  even if a `#[` appears inside). The two-character delimiters were chosen
  specifically so they can't collide with `[`/`]` (array/index syntax) or
  `#` (line comment) elsewhere in the grammar.

### Strings

Double-quoted only (`"..."`). Escapes: `\n \t \r \0 \" \\`, plus

- `\xNN` — one byte, exactly two hex digits (`"\xff"` is a single non-UTF-8 byte; strings are byte strings);
- `\uXXXX` and `\u{X...}` (1–6 hex digits) — a Unicode code point, stored UTF-8 encoded (`"\u00e9"`
  is `"é"`, two bytes; `"\u{1F600}"` is four). Surrogate halves (`D800`–`DFFF`) and values above
  `10FFFF` are lexer errors.

Any other `\x` raises a lexer error (`unknown escape \x`), as does a malformed `\x`/`\u` escape or an
unterminated string. A lexer error is reported like any other error (never a crash) on both backends.

### Numbers

Digits with at most one `.`; a second decimal point or a trailing decimal
point is a lexer error. An optional **exponent** (`e` or `E`, an optional sign, at least one digit:
`1e3`, `2.5e-3`, `1E+10`) makes the literal a float (`1e3` is the `Number` 1000, not an `Int`); a
literal whose value overflows a double (`1e999`) is a lexer error, and an `e` with no digits after it is
not an exponent (it starts an identifier, as before). No hex/octal/binary literals, no digit separators.

At **parse time**, a numeric literal with no `.` is parsed as an exact
`int64_t` (`IntExpr`, core type `Int`); one with a `.`, or one whose integer
parse overflows, is parsed as `double` (`NumberExpr`, core type `Number`).
So `5` and `5.0` are **different core types** at runtime — see §4.

**Integer arithmetic never overflows silently.** `+`, `-`, `*` and unary `-` on two
`Int`s whose exact result doesn't fit in `int64` produce a `Number` (double) instead —
the same rule as an overflowing literal — and `INT64_MIN % -1` is `0`. (Both backends
share `intAdd/intSub/intMul/intMod/intNeg` in `core/value.h`; plain C++ overflow is UB and
`INT64_MIN % -1` kills the process with SIGFPE.)

### Identifiers

`[A-Za-z_][A-Za-z0-9_]*`.

### Reserved keywords (18)

```
if  elif  else  end  fn  return  while  for  in  break  continue
import  local  auto  and  or  try  catch
```
Everything else lexes as `Identifier` — there is no other reserved-word
list; plugin-provided names like `true`, `false`, `nil`, `print` are
ordinary global bindings, not keywords (see §4, §10).

### Symbols

```
+  -  *  /  %  (  )  [  ]  {  }  ,  .  ...  :  =  ==  >  >=  <  <=  !  !=  ->  +=  -=  *=  /=
```
`..` alone (not `...`) is a lexer error ("did you mean `...`?").
