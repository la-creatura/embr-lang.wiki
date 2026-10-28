# 2. lexical grammar

### tokens

`Identifier, Number, String, RawString, LParen, RParen, LBracket, RBracket, LCurly,
RCurly, Colon, Comma, Dot, Ellipsis, Plus, Minus, Star, Slash, PlusEq,
MinusEq, StarEq, SlashEq, Percent, Equal, EqualEqual, Greater, Less,
GreaterEqual, LessEqual, Bang, BangEqual, RArrow, And, Or, If, Elif, Else,
End, Fn, Return, While, For, In, Break, Continue, Import, Local, Const, Auto, Try,
Catch, Eof`.

### c text

`"""` starts a raw string: everything up to the next `"""`, as written, with no escapes. the parser only accepts it after a bare `c` at the start of a statement (`c """ ... """`, text for the aembr compiler). anywhere else it is a syntax error.

### comments

- line comment: `#` to the end of the line.
- block comment: `#[ ... ]#`, which does **not nest** (the first `]#` closes it, even if a `#[` shows up inside). the delimiters are two characters on purpose, so they can't clash with `[`/`]` (array/index syntax) or `#` (line comment) anywhere else in the grammar.

### strings

double-quoted only (`"..."`). escapes: `\n \t \r \0 \" \\`, plus

- `\xNN`: one byte, exactly two hex digits (`"\xff"` is a single non-UTF-8 byte, strings are byte strings)
- `\uXXXX` and `\u{X...}` (1–6 hex digits): a unicode code point, stored UTF-8 encoded (`"\u00e9"` is `"é"`, two bytes, and `"\u{1F600}"` is four). surrogate halves (`D800`–`DFFF`) and values above `10FFFF` are lexer errors.

any other `\x` raises a lexer error (`unknown escape \x`), and so does a malformed `\x`/`\u` escape or an unterminated string. a lexer error is reported like any other error (never a crash).

### numbers

digits with at most one `.`. a second decimal point or a trailing decimal point is a lexer error. an optional **exponent** (`e` or `E`, an optional sign, at least one digit: `1e3`, `2.5e-3`, `1E+10`) makes the literal a float (`1e3` is the `Number` 1000, not an `Int`). a literal that overflows a double (`1e999`) is a lexer error, and an `e` with no digits after it isn't an exponent (it starts an identifier). an integer can also be written in hex (`0x1F`) or binary (`0b101`), with no sign and no point or exponent. one that does not fit in 63 bits (above `0x7fffffffffffffff`) is a lexer error, and so is `0x` with no digits. there are no octal literals and no digit separators.

at **parse time**, a numeric literal with no `.` is parsed as an exact `int64_t` (`IntExpr`, core type `Int`). one with a `.`, or one whose integer parse overflows, is parsed as `double` (`NumberExpr`, core type `Number`). so `5` and `5.0` are **different core types** at runtime, see the [type system](type-system).

**integer arithmetic never overflows silently.** `+`, `-`, `*` and unary `-` on two `Int`s whose exact result doesn't fit in `int64` give a `Number` (double) instead, the same rule as an overflowing literal, and `INT64_MIN % -1` is `0`. (`intAdd/intSub/intMul/intMod/intNeg` in `core/value.h` do this for every backend. plain C++ overflow is undefined behavior, and `INT64_MIN % -1` kills the process with SIGFPE.)

### identifiers

`[A-Za-z_][A-Za-z0-9_]*`.

### reserved keywords (18)

```
if  elif  else  end  fn  return  while  for  in  break  continue
import  local  const  and  or  try  catch
```
everything else lexes as `Identifier`. there is no other reserved-word list: names a plugin provides, like `true`, `false`, `nil` and `print`, are ordinary global bindings, not keywords (see the [type system](type-system) and the [plugin reference](plugin-reference)).

### symbols

```
+  -  *  /  %  (  )  [  ]  {  }  ,  .  ...  :  =  ==  >  >=  <  <=  !  !=  ->  +=  -=  *=  /=  &  |  ^  ~  <<
```
`&` is also the in-out marker in a call (`append(&list, x)`): it is a prefix there and a bit operator after a value. `>>` has no token of its own, it is two `>` (the parser reads them as a shift), because `arr<arr<int>>` has to close two types. `..` on its own (not `...`) is a lexer error ("did you mean `...`?"). a number does not take the dots of `...` for a decimal point, so `0...10` is `0`, `...`, `10`. `...` is a rest parameter (`fn f(...rest)`) and the range separator in `[a...b]`.
