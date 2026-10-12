# learn embr in 15 minutes

this is the walk-through for someone who just wants to write a script. it sits between the
[README](https://github.com/la-creatura/embr-lang#readme) (the pitch) and the reference pages (start at [home](home)). every
`embr-run` block below is executed by the test suite on every backend, so what you read here is what
the interpreter really prints.

to follow along, save a snippet as `try.embr` and run

```bash
embr try.embr
```

## 1. values

there are seven core types: int, float (called `num` in type annotations), string, array, map,
function and pointer. `/` always gives a float, `%` stays an int when both sides are ints.

```embr-run
import "embrlib"

print(7 / 2)
print(7 % 2)
print(type(5))
print(type(5.0))
print("a" + "b")
print([1, 2, 3])
print({name: "Ada", age: 36})
```
```output
3.5
1
int
number
ab
[1, 2, 3]
{age: 36, name: "Ada"}
```

`type()` comes from `embrlib`, the small standard library that most scripts import first.

strings, arrays and maps are values: handing one to a function or assigning it to another name gives
you a copy, not a shared object. `push` returns the new array instead of changing the old one.

```embr-run
import "embrlib"

a = [1, 2]
b = push(a, 3)
print(a)
print(b)
```
```output
[1, 2]
[1, 2, 3]
```

### no true, false or nil

there is no boolean or nil type in the core, on purpose (the [type system](type-system) page has the reasoning).
comparisons give the ints `1` and `0`, and zero, empty strings, empty arrays and empty maps count as false in
an `if`.

```embr-run
if 3 > 2
    print("yes")
end
if ""
    print("never")
end
print(3 > 2)
print(3 > 5)
```
```output
yes
1
0
```

if you really want `true`, `false` and `nil` (json needs them for `null`), `import "embrtypes"`.

## 2. variables and functions

assigning to a name creates it. if the name already exists in an enclosing scope (a function the
code is written inside, or a global), the assignment changes that one. a name first assigned inside a
function belongs to that one call: it does not leak out to the caller or the globals, and recursive
calls don't share it. a function can't see its caller's variables either, only its own, the ones around
where it was written, and the globals. pass a value as an argument to hand it over.

```embr-run
counter = 10

fn work()
    scratch = 99       # first assigned here, so local to this call
    counter = 11       # already exists outside, so this changes it
end

work()
print(counter)
try
    print(scratch)
catch e
    print(e["message"])
end
```
```output
11
undefined variable: scratch
```

a function can also be written as one expression, and functions are values:

```embr-run
square(x) = x * x
print(square(7))

fn apply_twice(f, x)
    return f(f(x))
end
print(apply_twice(square, 3))
```
```output
49
81
```

parameters and results can carry types. a wrong type is an error instead of limping on. when embr can see the mistake from the code alone, such as `area("three", 4)` here, it stops before the script runs. when the type of the value is not known until the script runs (here it is held as `any`), the check happens then and you can catch it:

```embr-run
fn area(w: num, h: num) -> num
    return w * h
end
print(area(3, 4))

local any word = "three"
try
    area(word, 4)
catch e
    print("rejected")
end
```
```output
12
rejected
```

### closures

a closure is a function plus the variables it captured. the captured variables are shared, not
copied, so two closures from the same call see each other's changes.

```embr-run
fn make_counter()
    n = 0
    return fn()
        n = n + 1
        return n
    end
end

c = make_counter()
c()
c()
print(c())
```
```output
3
```

## 3. control flow

```embr-run
for x in [10, 20, 30]
    print(x)
end

i = 0
while i < 10
    i += 1
    if i == 3
        continue
    end
    if i > 5
        break
    end
end
print(i)

grade = 72
if grade >= 90
    print("A")
elif grade >= 70
    print("C or better")
else
    print("study more")
end
```
```output
10
20
30
6
C or better
```

## 4. arrays and maps

maps use `{key: value}`, and `m.key` is sugar for `m["key"]`. the `embrlib` helpers do most of
the everyday work:

```embr-run
import "embrlib"

nums = [5, 2, 9, 1, 7]
print(sort(nums))
print(sum(nums))
print(filter(nums, fn(x) return x > 4 end))
print(reduce(nums, fn(acc, x) return acc + x end, 0))

ages = {"carol": 31, "alice": 30, "bob": 25}
print(keys(ages))
print(has(ages, "alice"))
print(join(["a", "b", "c"], "-"))
```
```output
[1, 2, 5, 7, 9]
24
[5, 9, 7]
24
["alice", "bob", "carol"]
1
a-b-c
```

## 5. errors

an error is a value you can catch. `e` is a map with the message, a kind, the line and a call-stack
trace (innermost call first).

```embr-run
import "embrlib"

fn parse_age(n)
    if n < 0
        error("age can't be negative")
    end
    return n
end

fn load_user(n)
    return parse_age(n)
end

try
    load_user(-4)
catch e
    print(e["message"])
    print(e["kind"])
    print(e["trace"][0]["fn"])
    print(e["trace"][1]["fn"])
end
```
```output
age can't be negative
error
parse_age
load_user
```
without a `try`, an uncaught error prints the message, the source line and the same trace, then
the script stops. a `catch` block lets the script carry on. `assert(cond, "message")` raises when
the condition is false.

## 6. modules and imports

`import "name"` loads a native plugin (`json`, `csv`, `str`, `fs`, `os`, `http`, ...) or, when the
name ends in `.embr`, another script. everything the module defines at its top level lands in your
scope, except names declared with `local`.

```embr
# greet.embr
local prefix = "hello, "
fn greet(name)
    return prefix + name
end
```

```embr
# main.embr
import "greet.embr"
print(greet("embr"))
```

plugins are found next to the script, next to the `embr` binary, in each directory listed in the
`EMBR_PATH` environment variable, and finally in the current directory. `load_module("x.embr")`
returns the module's names as a map instead of putting them in your scope.

command line arguments come after a bare `--`:

```bash
embr script.embr -- one two
```

```embr
import "os"
print(os_args())      # ["one", "two"]
```

## 7. using plugins

json and csv work on plain strings, so they are easy to try:

```embr-run
import "json"
import "csv"
import "embrlib"

doc = json_parse("{\"name\": \"embr\", \"tags\": [\"small\", \"fast\"]}")
print(doc.name)
print(len(doc.tags))
print(json_stringify({a: 1, b: [2, 3]}))

rows = csv_parse("name,score\nada,10\nbob,7\n")
print(rows[1][0])
print(csv_stringify([["x", "y"], ["1", "2"]]))
```
```output
embr
2
{"a":1,"b":[2,3]}
ada
x,y
1,2

```

files, processes and the network each have a plugin. these are not run by the test suite because
they touch your machine:

```embr
import "fs"
import "os"
import "http"

if fs_exists("notes.txt")
    print(len(fs_list_dir(".")))
end
print(os_platform())
print(http_get("https://example.com"))
```

every plugin has a page, and the [plugin reference](plugin-reference) lists them.

## 8. the vm and friends

embr runs a script on a bytecode vm. `embr --version` lists the backends your build has (today
just the vm, which is the default and the one coroutines need), and `--backend=NAME` picks one:

```bash
embr script.embr
embr --backend=vm script.embr
```

the exit status is `0` when the script runs to the end and `1` when it raises an error that nothing caught (or the file can't be read), so it works in shell scripts and ci. the same goes for a compiled `.vmbr` script.

a few more commands you will want:

```bash
embr check script.embr    # find syntax errors without running anything
embr fmt script.embr      # tidy the formatting
embr test                 # run every test_*.embr in this folder
embr --sandbox script.embr  # refuse plugins that touch files, processes or the network
```

## where next

- `examples/*.embr` in the repo are small complete programs, each with its expected output
- the reference pages for the exact rules (start at [home](home): scoping, equality, modules, backends)
- [writing plugins](writing-plugins) to add your own functions in C++
