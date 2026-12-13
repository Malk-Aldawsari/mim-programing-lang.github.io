# Error handling

## The idea in one line

**An error is a value the function returns, and you check it.** Nothing is thrown, and nothing is caught from far away.

A function that may fail returns two things: the result and the error. Where you call it, you take them both:

```meem
value, err = parse("42", i64)
if err != nil:
    print("not a number")
    value = 0
print(value)
```

```output
42
```

`err` is a value of type `error?`: either an error, or `nil`, which means it worked. That is all there is.

## Writing a function that may fail

Put `error?` last in the return type:

| Signature | Meaning |
|---|---|
| `func f() (i64, error?):` | Returns a number, and may fail |
| `func g() error?:` | Returns no value, and may fail |
| `func h() i64:` | Never fails |

In the body: `return error.name` on failure, and `return value, nil` on success.

```meem
errors:
    InsufficientBalance

func withdraw(balance i64, amount i64) (i64, error?):
    if amount > balance:
        return error.InsufficientBalance
    return balance - amount, nil

rest, err = withdraw(100, 30)
if err != nil:
    print("did not succeed")
    rest = -1
print(rest)
```

```output
70
```

`errors:` at the top of the file declares the errors of your program. On top of them there is a ready standard set: `NotFound`,
`PermissionDenied`, `AlreadyExists`, `NotAFile`, `NotADirectory`, `NotText`, `TooLarge`,
`InvalidFormat`, `OutOfRange`, `OutOfMemory` and `SystemFailure`.

## Three ways to deal with an error, and no fourth

**1. Check it here:**

```meem
value, err = parse("s", i64)
if err != nil:
    value = -1
print(value)
```

```output
-1
```

**2. Pass it on to your caller** (`return err`, in a function that itself returns `error?`):

```meem
func double_it(text str) (i64, error?):
    value, err = parse(text, i64)
    if err != nil:
        return err
    return value * 2, nil

n, err = double_it("21")
if err != nil:
    n = 0
print(n)
```

```output
42
```

**3. Drop it on purpose with `_`:**

```meem
value, _ = parse("s", i64)
print(value)
```

```output
0
```

## The rule the compiler enforces

**An error that is neither checked nor dropped with `_` is a compile error, not a warning.** Try forgetting it:

```meem
func store(n i64) error?:
    if n < 0:
        return error.OutOfRange
    return nil

err = store(5)
print("done")
```

```error
exit code: 2
--- stdout ---
--- stderr ---

[semantic error E0540] line 6:1 - the error in 'err' is never checked
   6 | err = store(5)
     | ^~~
  hint: write  if err != nil:  (or match err), or pass it on with  return err, or ignore it on purpose with  _  in place of the name
```

The same goes for calling it on a line of its own (`store(5)`), and for writing over an error you have not checked yet (`err = f()` and then
`err = g()`): all of them are compile errors. This is stricter than Go: there a forgotten error gets through, and here it does not.

## The value on failure: zeros

On failure, the value returned beside the error is **the zero of its type**: `0` for integers, `0.0` for floats, `false`,
`""` for strings, and a struct with zero fields. Nothing is allocated, and no garbage value can be read by accident.

Only lists and maps cannot be read on failure: nothing is allocated for them. If you read one before checking the error:

- **When the compiler can see the order** (the error has not been read yet on this path), it is a **compile error**, `E0560`.
- **When it cannot** (you checked the error inside a branch that may not run, or dropped it with `_`), it is a **runtime error**, `E0559`,
  that says the container came from a call that failed; never a crash or a random value.

Checking the error first makes it all come naturally:

```meem
func numbers(n i64) (list[i64], error?):
    if n < 0:
        return error.OutOfRange
    q list[i64] = []
    append(q, n)
    return q, nil

q, err = numbers(-1)
if err != nil:
    q = [0]                 // an explicit fallback before it is used
print(q, " ", len(q))
free(q)
```

```output
[0] 1
```

## When the errors differ: `match`

```meem
func to_number(text str) (i64, error?):
    value, err = parse(text, i64)
    if err != nil:
        return err
    return value, nil

for text in ["12", "s", "99999999999999999999"]:
    number, err = to_number(text)
    match err:
        case nil:
            print(text, " -> ", number)
        case error.InvalidFormat:
            print(text, " <- not a number")
        case error.OutOfRange:
            print(text, " <- too big to store")
        case _:
            print(text, " <- another error")
```

```output
12 -> 12
s <- not a number
99999999999999999999 <- too big to store
```

`case nil` is the success branch, and `case _` is for everything else. `match err` is a full check of the error, like `if err != nil`.

## What an error carries

| Form | What it gives |
|---|---|
| `print(err)` and `str(err)` | The whole error: `name: the message (system number n: its description) ← the cause` |
| `error_name(err)` | Its name alone |
| `message(err)` | Its message |
| `errno(err)` | The system error number, or 0 |
| `cause(err)` | The earlier error that caused it (`error?`) |

You add context when you return: `with` builds a message from values (like the arguments of `print`), and `from` keeps the earlier error.

```meem
import fs
errors:
    SettingsUnavailable

func load_settings() (str, error?):
    text, err = fs.read_file("/no/such/settings.txt")
    if err != nil:
        return error.SettingsUnavailable from err with "could not load"
    return text, nil

text, err = load_settings()
if err != nil:
    print(err)
    reason = cause(err)
    if reason != nil:
        print(error_name(reason), " | system number: ", errno(reason))
```

```output
SettingsUnavailable: could not load ← NotFound: /no/such/settings.txt (system number 2: no file or directory by this name)
NotFound | system number: 2
```

The context lives in a fixed store of 64 errors: it never allocates and is never freed. An old error, after 64 newer ones, keeps its **name**
intact and its message becomes «no longer available»; to keep the message for good, copy it at the time with `message(err, m)`.
A message is 256 bytes, cut on a character boundary.

## Clean-up (`closure`) and errors

A `closure` runs when the function is left, whether it succeeded or failed, in reverse order of declaration:

```meem
func work(fail_now bool) error?:
    closure print("cleaned up")
    if fail_now:
        return error.NotFound
    print("worked")
    return nil

err = work(true)
if err != nil:
    print("failed: ", error_name(err))
```

```output
cleaned up
failed: NotFound
```

Clean-up that may fail is a call like any other: either `closure _ = close(k)`, which drops its error on purpose, or move it into
a function that checks the error and write `closure cleanup(k)`.

## An unhandled error at the top level

An error returned from the top level is printed whole, with exit code 3, the place it was raised and the places that passed it on:

```
[runtime error E0353] line 26:5 - unhandled error: BadNumbers: the text is empty
  raised in: line 6 (third)
  then:      line 15 (second)
  then:      line 21 (first)
  then:      line 26
      return err
```

## Runtime errors are something else

An index outside the bounds, division by zero, overflow, a missing key, a full stack, `i64(f64)` out of
range, and running out of memory (except in `try_alloc`) are **programming mistakes**: they end the program with code 3, they are not handled,
and no `closure` runs with them (like `panic` in Zig), so a temporary file it would have deleted stays on disk
(`memory-safety.md` section 5 in the compiler repository). Clean-up that must happen needs an expected
error (`error?`), not a programming mistake.

## Coming from 0.18?

The error forms of 0.18 were all removed in 0.19.0, and their words are ordinary names now. The tool `scripts/err2go.py` in the compiler repository converts your programs;
the details are in [../migration/0.18-to-0.19.md](../migration/0.18-to-0.19.md), and the design decision is in `design-errors-go.md` in the compiler repository.
