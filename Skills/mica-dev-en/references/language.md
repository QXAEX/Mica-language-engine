# Mica language reference

For Mica Engine **3.0.0-native-preview.6**. The examples target ordinary single-width console applications and assume built-in operators and type names. Check existing aliases or extensions before changing a project. Each `mica` block is a complete, separate source file with expected exit code **42**. Compile them individually to avoid duplicate entry points.

| Task | Sections |
|---|---|
| Start from an empty file, work with decimals and text | 1–3 |
| Initialize variables, resolve names, order operations and control execution | 4–5 |
| Define functions, pass arguments, find an original address and distinguish pointers from multiplication | 6–8 |
| Represent records, fixed storage, dynamic memory and shared views | 9–11 |
| Handle exceptions, clean up resources and transfer ownership | 12 |
| Reuse code, capture local values, call functions indirectly and update shared integers | 13–15 |
| Interpret diagnostics and check sources | 16–17 |

## 1. Write a program

Save this as UTF-8 `sample.mica`. A console application starts at `i32 main()` with no parameters. `return` supplies the process exit code. The example uses `ref` to change the caller's variable and prints nothing.

```mica
void add(ref i32 total, i32 delta) {
    total += delta;
}

i32 main() {
    i32 n = 40;
    add(n, 2);
    return n;
}
```

In a target environment where builds and execution are permitted, run the appropriate command from the Engine root. Choose a writable output location without a conflicting file. Verify that the compiler exited with 0 before launching the program. The nonzero value 42 is the expected application result in this guide.

```powershell
.\bin\mica.exe build sample.mica --modules modules --goal executable@1 -o sample.exe
if ($LASTEXITCODE -eq 0) {
    .\sample.exe
    $LASTEXITCODE
}
```

```sh
if ./bin/mica build sample.mica --modules modules --goal executable@1 -o sample --executable; then
    result=0
    ./sample || result=$?
    echo "$result"
fi
```

- Names are case-sensitive. Use an ASCII letter or `_` first, followed by letters, underscores or digits, up to 128 bytes. Use `//` and `/* ... */` for comments. Terminate declarations, assignments, returns and call statements with semicolons. Enclose conditional and loop bodies in braces.
- Organize code as functions. Common top-level declarations include functions, named aggregates, `using`, `constexpr`, `enum`, callback types, global pointers and `state`. Place ordinary local variables inside functions. Avoid assuming C++ headers, preprocessor macros, classes, `T&` reference syntax or standard library functions are available.
- All source files undergo syntax checks. `plan` resolves module dependencies only. For semantic inspection, change the goal and output in the build command to `--goal types@1 -o types.json` and omit `--executable`. Build the intended product to check all backend constraints.

## 2. Types, literals and conversions

| Canonical type | Bytes | Aliases and usage |
|---|---:|---|
| `i8`, `u8` | 1 | `sbyte` and `int8_t` map to `i8`. `char`, `char8`, `char8_t`, `byte` and `uint8_t` map to `u8` |
| `i16`, `u16` | 2 | `short` and `int16_t` map to `i16`. `ushort`, `uint16_t`, `char16` and `char16_t` map to `u16` |
| `i32`, `u32` | 4 | `int` and `int32_t` map to `i32`. `uint`, `uint32_t`, `char32` and `char32_t` map to `u32` |
| `i64`, `u64` | 8 | `int64_t`, `uint64_t` |
| `f32`, `f64` | 4, 8 | `float` and `double`, IEEE 754 single and double precision |
| `bool` | 4 | `true` and `false`, represented by 1 and 0 |
| `isize`, `usize` | 4 or 8 | `intptr_t` and `ptrdiff_t` map to `isize`. `uintptr_t` and `size_t` map to `usize` |
| `T*`, `void*` | 4 or 8 | Addresses in the active execution domain. `ptr` means `void*`. `ptr32` and `ptr64` are opaque 4-byte and 8-byte pointers respectively |
| `void` | None | Function without a result. Declaring a `void` object or querying `sizeof(void)` is invalid |

On Windows, `long` and `ulong` are 32-bit integers. On Linux they correspond to `isize` and `usize`. `wchar` and `wchar_t` correspond to `u16` on Windows and `i32` on Linux. Use explicit fixed-width types and byte order for portable file formats. `usize` and `u64` remain distinct even when both occupy eight bytes.

- Integers default to `i32`. Examples include `42`, `-128i8`, `0x2Au16`, `0b101010u32`, `42i64` and `42usize`. Leading zeros still indicate decimal. Attach the suffix directly to the number. Literals must fit their type. `i8(0xffu8)` explicitly interprets the byte as −1.
- Floating-point literals default to `f64`. Write `10.5`, `1.05e1f32` or `42f64`. A decimal point requires digits on both sides. `f32` has 24 bits of precision, `f64` has 53. Widen before arithmetic to reduce intermediate rounding. Floating-point division by zero follows IEEE 754.
- Assignments, arithmetic, comparisons, arguments and results generally require matching types. Convert explicitly by wrapping the expression in its target type, such as `i32(n)`, `f64(x)` or `bool(n)`. Narrowing integers keeps low bits. Floating-point to integer conversion truncates toward zero, clamps out-of-range values and maps NaN to 0. Only numeric zero converts to false.

```mica
i32 main() {
    auto sample = 1.05e1f32;
    const f64 gain = 4.0;
    if (sample < 0.0f32) { return 1; }
    return i32(f64(sample) * gain);
}
```

`sample` is an `f32` holding 10.5. Expand it to `f64` before multiplying by 4, then convert 42.0 to `i32`.

## 3. Characters, strings and writable copies

```mica
const char* A = "hello";

void mark(char* p) {
    *p = u8'*';
}

i32 main() {
    char buffer[8] = "hello";
    mark(&buffer[0]);
    if (*A != u8'h' || buffer[5] != 0u8) { return 1; }
    return i32(buffer[0]);
}
```

`A` points to read-only bytes in the loaded image. `buffer` owns eight bytes containing five letters, a terminator and two additional zero bytes. `mark` changes the copy. The ASCII value of `*` is 42. To also prevent rebinding `A`, write `const char* const A = "hello";`.

| Literal | Code units and result |
|---|---|
| `'A'`, `'字'`, `'\u{1F642}'` | One Unicode scalar, `u32` by default |
| `u8'A'`, `'A'u8` | Both equal `65u8`. The prefix requires one UTF-8 code unit. The suffix accepts scalar values from 0 to 255 |
| `"字"`, `u8"字"` | UTF-8, `const char*`, `sizeof("字")` is 4 |
| `u"🙂"` | UTF-16, `const char16*`, 6 bytes including a surrogate pair and terminator |
| `U"🙂"` | UTF-32, `const char32*`, 8 bytes including the terminator |
| `L"🙂"` | Native wide text, `const wchar_t*`, 6 bytes on Windows and 8 on Linux |

`sizeof("hello")` is 6. `sizeof(A)` gives the pointer size. `""` points to a zero code unit. `nullptr` is a null address. `"A\0B"` occupies four bytes while C string readers stop at the first zero byte. Escapes include `\\`, `\"`, `\'`, `\n`, `\r`, `\t`, `\0`, `\xHH`, `\uHHHH`, `\UHHHHHHHH` and `\u{1F642}`. Identical literals can share an address. Compare text by length and contents. Literal addresses remain valid only while their image is loaded.

## 4. Declarations, constants and scope

- `i32 n;` introduces a variable. Numeric and Boolean locals must be assigned on every path reaching a read. `n++;`, `n += 2;`, `&n` and passing an argument require initialization. `sizeof(n)` does not read the value. Mutable pointers default to null. Records and fixed arrays default to zeroed fields or elements.
- `const i32 result;` permits one initial assignment in each of two alternative branches. Assigning twice on one path is invalid. A declaration inside a loop body creates a binding for each iteration. A `const` aggregate protects its fields and elements. Pointer access depends on the qualifier at the corresponding pointer level.
- `auto copy = value;` infers a local type and copies the value. `const auto x = 42;` fixes the local value. `auto x;`, bare `nullptr` and calls returning no result cannot supply an inferred type. Write `auto p = &n;` or `i32* p = nullptr;`. Avoid `auto* p`. `ref auto` denotes an alias.
- Parameters and outermost function locals share a scope. In a nested `{ i32 x = x + 1; }` the initializer reads the outer `x`. The new binding then becomes visible until block exit. Locals may shadow functions, imports or types. A variable introduced by a `for` initializer stays within that loop.
- `using Byte = u8;` gives an existing type another name. `constexpr i32 Count = 1 << 2;` defines a top-level fixed-width integer constant for array lengths and later integer constant expressions. Runtime calls, native widths and layout queries cannot participate. `enum Mode : Byte { Stop, Load = 2, Run, }` makes `Mode.Run` equal to `3u8`. The default underlying type is `i32`.
- For shared top-level data use declarations such as `state i32 calls;`, initialized to zero by default. Pair `state heap i32 total = 40;` with `state ref i32 view = total;` to share persistent storage through two names. `state ref` must resolve to `state heap` of the same type in the same domain. Ordinary addresses cannot be persisted.

## 5. Operators and control flow

With the built-in operators, member access, subscripting and calls bind most tightly. Next come prefix `! ~ + - & *`, followed by `* / %`, `+ -`, `<< >>`, `< <= > >=`, `== !=`, `&`, `^`, `|`, `&&`, `||` and `?:` in descending order. The conditional operator associates to the right. Write `(flags & mask) != 0u32` to make the grouping explicit. `^` denotes bitwise XOR.

- Integer addition, subtraction, multiplication, negation, increment and decrement wrap at the operand width. `255u8 + 1u8` produces `0u8`, while `u16(255u8) + 1u16` produces `256u16`. Integer division truncates toward zero. `-7 % 3` is −1. Shift counts may be any integer and are reduced modulo the left operand's bit width. Signed right shifts replicate the sign bit.
- Assignments, `+= -= *= /= %= &= |= ^= <<= >>=` and postfix `n++` or `n--` are statements. They can also appear in loop updates. Avoid `++n;`, `return n++;` and chained assignment. A standalone expression can discard its result.
- `if`, loop conditions, `!`, `&&`, `||` and conditional tests require `bool`. `&&`, `||` and `?:` evaluate only the required operands. The two alternative values need compatible types. Skipped code still undergoes static checks.
- `if (ok) { ... } else if (retry) { ... } else { ... }` tests conditions in order. `while (ok) { ... }` can run zero times. `do { ... } while (ok);` runs at least once. Each part of `for (i32 i = 0; i < n; i++) { ... }` can be omitted. A missing condition means true.
- `switch` evaluates its integer selector once. Use a colon and a braced block for each branch. A `case` takes one matching constant value, such as `case 2:`, `case 65u8:` or `case Mode.Run:`. Values must be unique. Supply at least one `case` and place the optional `default` last. The block end automatically exits the switch.

```mica
i32 main() {
    i32 n = 0;
    outer: for (i32 i = 0; i < 5; i++) {
        switch (i) {
            case 0: { continue; }
            case 1: { n += 40; break; }
            case 3: { break outer; }
        }
        n++;
    }
    return n;
}
```

At 0, `continue` reaches the `for` update. At 1, `break` leaves the nearest `switch` and `n++` brings the result to 41. At 2, no case matches and the increment brings it to 42. At 3, `break outer` exits the loop. Loop labels are unique in a function. `continue outer;` enters the specified `for` update, or the condition if targeting `while` or `do`.

## 6. Functions, visibility and arguments

Write `resultType name(type parameter, ...)`. Forward calls, recursion and mutual calls are supported. A by-value parameter is a local copy that can be modified inside the function. Every normal exit of a function returning a value must provide a matching result. `void reset() {}` and `void reset(void) {}` both have no parameters. A `void` function may finish naturally, use `return;` or forward another no-result call with `return reset();`.

| Purpose | Syntax and behavior |
|---|---|
| File-local helper | `hidden i32 inc(i32 x) { return x + 1; }`. Unqualified functions and `internal` also remain within the module |
| Calls between project files | Start a member file with `module calc;` and add `public i32 twice(i32 n) { return n * 2; }`. In the caller write `import calc;` before functions and use `calc.twice(21)`. Include the member in `sources` |
| External API | `export "Evaluate" i32 evaluate(i32 x) { return x + 2; }`. Mica code calls `evaluate`, external consumers look up the case-sensitive `Evaluate`. Omitting the quoted name exports the declared name |
| Borrow the caller's variable | Call `void add(ref i32 total, i32 delta)` with `add(n, 2)`. Pass a writable `i32` field directly as in `add(pair.left, 2)` to update the original field of `pair`. Use `ref const i32 n` for read-only access. Reference parameters are limited to internal calls in the same project and domain |
| Pass a nullable address | Call `void mark(char* p)` with `mark(&buffer[0])`. The caller and callee hold copies of an address. Writing through `*p` changes the original object |
| Constrain the call graph | `closed i32 f(i32 x) { return x; }` allows local recursion. All transitive targets must remain provably local. An indirect call cannot satisfy this constraint |

Arguments are evaluated once from left to right. Earlier value arguments retain their copies. Earlier references observe mutations that occur before function entry. `row[next()] += change();` computes the left address and index, checks bounds and reads the old value before the right side runs. If addressing fails, the right side is skipped. If the right side throws, this write is skipped while previous side effects remain.

## 7. Multiple pointer levels, aliases and lifetime

```mica
hidden i32** identity(i32** pair) {
    return pair;
}

i32 main() {
    i32 first = 7;
    i32 second = 40;
    i32* p = &first;
    i32* copy = p;
    ref i32* q = p;
    i32** pp = identity(&q);
    q = &second;
    **pp += 2;
    if (&q != &p || p != &second || copy != &first) { return 1; }
    return second;
}
```

Both the argument and result of `identity` are `i32**`. The parameter `pair` holds the address of the caller's pointer variable. Returning `pair` passes that same address back. `q` aliases `p`, so `&q == &p`. Assigning `q = &second;` changes the contents of `p`. The earlier `copy` still points to `first`. `*pp` accesses `p` and `**pp` accesses `second`.

- In `T* p` the star belongs to the type. Prefix `*p` dereferences, while infix `a * b` multiplies. A standalone `T * p;` is parsed as multiplication if `T` is a visible value. To declare a pointer unambiguously write `T* p = nullptr;`. Whitespace does not decide the meaning. Write `a * (*p)` to make multiplication by a dereferenced value clear even with extensions.
- `ref auto x = value;` gives one variable a second name. `ref auto x = row[i];`, `ref auto x = *p;` and `ref auto x = p->field;` select an address when bound. Later changes to `i` or `p` do not retarget `x`. Aliases retain the original type's support for `&`, `*`, `.`, `->` and subscripts.
- A simple local alias may precede the original's first assignment. `i32 n; ref auto v = n; v = 42;` is valid. Reference arguments must be initialized, bindable objects. Avoid binding literals, temporaries, globals, persistent state, `guard` or an array's `.length` directly.
- `const i32* p` protects `*p`, `i32* const p` fixes `p`, and `const i32* const p` protects both. Copying a pointer retains indirect read-only qualifiers. Typed pointers allow up to eight levels. Use `nullptr` for initialization and comparisons. Pointer arithmetic and integer–address conversions are invalid.
- `&obj.field`, `&row[i]`, `&p->field` and `&*p` require valid targets. Null access raises `E_NULL`. Do not return the address of a local, a by-value parameter or a local heap object. `return p;` and `return &p;` have different lifetimes. Storing a new pointer indirectly or via a reference parameter is subject to conservative escape checks. Clearing with `nullptr` is supported.

## 8. Opaque addresses and byte access

`void*` holds a writable data address in its domain. Use `const void*` for read-only data. One dereference of `void**` yields `void*`. `ptr*` is invalid syntax for a multilevel pointer. Ordinary global pointers follow the primary target. Locals and function signatures follow the function's execution width. Addresses and `ref` cannot serve as cross-process data.

```mica
extern "mica" i32* ptr_cast_i32(void* p);
extern "mica" const i32* ptr_view_i32(const void* p);

i32 main() {
    i32 value = 40;
    void* opaque = &value;
    *ptr_cast_i32(opaque) += 2;
    const i32* view = ptr_view_i32(opaque);
    return *view;
}
```

The `extern "mica"` declarations select compiler intrinsics by exact name and signature. Recover typed access only when the address belongs to a live and suitably aligned `i32` object. `ptr_view_i32` offers a read-only view. Ordinary assignment cannot recover a specific typed pointer from `void*`.

For unaligned byte spans declare `extern "mica" u32 memory_read_u32(const void* p, usize bytes, usize offset);` and `extern "mica" void memory_write_u32(void* p, usize bytes, usize offset, u32 value);`. Supply the true capacity and offset in bytes. Values follow target byte order. Out-of-range spans raise `E_BOUNDS` and nonempty null access raises `E_NULL`. `memory_move` supports overlapping regions. `memory_fill` repeats a byte.

## 9. Structures, inheritance, unions and layout

```mica
struct Base { i32 value; u8 tag; }
struct Child : Base { u8 extra; }

i32 main() {
    Child child = Child{Base{40, 1u8}, 2u8};
    Child* p = &child;
    Base* parent = &child.base;
    if (offsetof(Child, tag) != 4 || offsetof(Child, extra) != sizeof(Base)) {
        return 1;
    }
    p->value += i32(child.extra);
    return parent->value;
}
```

- `Base a;` and `Base a = Base{};` zero fields recursively. A nonempty constructor supplies all fields in declaration order with matching types. By-value calls, returns and whole-value assignments copy the fields. Pointer fields copy addresses. Different nominal types remain distinct even with identical layouts. Compare structures field by field.
- `child.value` and `child.base.value` refer to the same field. `p->value` means `(*p).value`. Structures support multiple levels of single inheritance, with the parent in the `base` field at offset 0. Pass `child.base` or `&child.base` explicitly to a base interface. Inheritance defines layout and field lookup. Section 14 shows dynamic dispatch with a callback table.
- `struct Node { Node* next; i32 value; }` can refer to itself. Direct or indirect containment by value is invalid. `sizeof(T)`, `alignof(T)` and `offsetof(T, inner.field)` return byte counts as `i32`. A visible variable name may replace the first type argument. Offset paths follow nested by-value fields only. Here `sizeof(Base)` is 8, `extra` begins at offset 8 and `sizeof(Child)` is 12.
- `array Bytes = u8[4]; union Word { u32 value; Bytes bytes; }` defines shared storage. `Word w = Word{40u32};` initializes the first member. `w.bytes[0] += 2u8;` makes `w.value` equal `42u32` on little-endian x86/x64. Members start at offset 0. Round the largest member size up to the largest alignment. Unions cannot contain pointers, callbacks, dynamic arrays or `bool`, including within other members. They cannot serve as persistent state.

## 10. Local arrays, named arrays and matrices

```mica
array Row = i32[3];
array Grid = Row[2];

i32 sum(Grid grid) {
    i32 total = 0;
    for (i32 i = 0; i < grid.length; i++) {
        for (i32 j = 0; j < grid[i].length; j++) {
            total += grid[i][j];
        }
    }
    return total;
}

i32 main() {
    Grid grid = Grid{Row{2, 4, 6}, Row{8, 10, 10}};
    grid[1][2] += 2;
    return sum(grid);
}
```

| Form | Behavior |
|---|---|
| `int nums[3] = {40, 1};` | Local arrays zero-fill omitted trailing elements, yielding 40, 1, 0 |
| `int nums[] = {40, 2};` | Infers length 2. Omitting the length requires an initializer establishing a positive length |
| `char s[] = "hello";` | Includes the terminator. Both `s.length` and `sizeof(s)` equal 6 |
| `char16 s[] = u"你好🙂";` | Five UTF-16 code units including a surrogate pair and terminator, totaling ten bytes |
| `Row a = Row{};` | Zeroes the named fixed array. A nonempty constructor requires all elements |
| `Row b = a;` | Copies all elements. A named array remains distinct from a local anonymous array of the same shape |
| `Row* p = &a;` | Use `(*p)[i]` to access element `i`. Use `&a[0]` for the first element's address |

Fixed lengths range from 1 to 65,536. A constructor takes at most 255 explicit values, including the terminator of local text initializers. Zero large arrays first and populate them in a loop. `.length` is read-only. Indices and lengths use `i32`. Indices start at 0. Constant out-of-bounds indices fail at compile time. Use `catch (E_BOUNDS index)` for dynamic bounds failures. `Grid` has two rows of three `i32` values, totaling 24 bytes. Here `sum` receives a copy. Use `ref const Grid grid` to avoid the copy.

## 11. Local heap storage, dynamic arrays, slices and moves

```mica
array Buffer = i32[];

hidden void add(Buffer values, i32 delta) {
    for (i32 i = 0; i < values.length; i++) {
        values[i] += delta;
    }
}

i32 main() {
    heap Buffer data = Buffer{4};
    heap Buffer work = move data;
    Buffer middle = work.slice(1, 2);
    add(middle, 21);
    return work[0] + work[1] + work[2];
}
```

`Buffer{4}` allocates four zeroed integers. `slice(1, 2)` takes **two elements** starting at index 1. `middle` and `work` share element storage. After the call the values are 0, 21, 21, 0. `move` transfers responsibility for releasing storage without copying the integers.

- `heap i32 x = 40;` and `heap Pair p = Pair{40, 2};` still support ordinary value and field operations. `&x` and `&p` borrow addresses. Local `heap` requires an initializer and is automatically released at block exit. Never return its address.
- Create a named dynamic array with a `heap` owner. A `Buffer values` parameter already borrows elements. Use `const Buffer values` for read-only access. Create local views with `slice(start, count)`. Copying, replacing, returning or directly taking the address of a dynamic array descriptor is invalid. Individual elements can be passed by reference locally.
- Length, start, count and index use `i32`. Element storage is limited to 256 KiB. Zero length and `work.slice(work.length, 0)` are valid. `sizeof(Buffer)` measures the descriptor alone, 8 bytes at 32 bits and 16 at 64 bits. Dynamic arrays cannot be embedded in aggregates or persistent state. Avoid elements containing addresses.
- Move ownership only to a fresh declaration in the same block. Retire the previous name. Finish same-block slice, element-reference or pending-cleanup borrows first. Taking an element's address explicitly also blocks a move. Borrowed slices and parameters cannot be moved.

## 12. Exceptions, deferred cleanup and resource ownership

```mica
state i32 trace;

void mark(i32 n) {
    trace = trace * 10 + n;
}

i32 fail() {
    defer mark(4);
    throw 7, 42;
}

i32 main() {
    try {
        guard i32 first = 2 with mark;
        guard i32 active = move first;
        return fail();
    } catch (7 payload) {
        return trace == 42 ? i32(payload) : 1;
    }
}
```

`fail` throws tag 7 with integer payload 42. `defer mark(4)` runs first. Releasing `active` then calls `mark(2)`. By the time `catch` starts, `trace` is 42. The earlier `first` no longer owns cleanup after the move.

- `throw 7;` uses payload 0. `throw 7, expr;` accepts an integer. The handler receives `i64`. Use nonnegative decimal tags up to `9223372036854775807`. `catch (7)` ignores the payload. Include at least one handler, matched in order. Place `catch (*)` last. Handle explicit throws before leaving `main`, an export or a cleanup boundary.
- Runtime faults include `E_DIVZERO`, `E_OVERFLOW`, `E_BOUNDS`, `E_NULL` and `E_ALLOC`. Integer division or remainder by zero, and the signed minimum divided by or reduced modulo −1, carry the dividend as payload. `catch (*)` cannot recover a system failure such as process termination.
- `defer f(x);` binds names when registered and reads their values on block exit. Cleanup runs last-in first-out after the return value has been evaluated and saved. Registered actions run on normal exit, early return, loop jumps and exceptions leaving the block. `defer { ... }` accepts calls, assignments, nested blocks and conditions. Declarations, loops, further registrations and jumps are invalid there.
- `guard T a = expr with release;` registers one release after successful initialization. The release function takes one `T` by value in the same domain and returns `void` or `i32`. Read scalars with `a.value` or select accessible fields of an aggregate. `guard T b = move a;` transfers responsibility to the new position. Retire `a`. Same-block `guard` and `defer` actions execute in reverse registration order before local heap release.

## 13. Generics and local lambdas

```mica
generic<T> struct Pair {
    T x;
    T y;
}
specialize Pair<i32> as Point;

generic<T> T sum(T a, T b) { return a + b; }

i32 main() {
    Point p = Point{19, 21};
    i32 offset = 2;
    lambda i32 adjust(i32 n) = n + offset;
    offset = 100;
    return adjust(sum(p.x, p.y));
}
```

`sum` infers its parameter type from two `i32` values and returns 40. `adjust` captured 2 at declaration time, so the program returns 42. Changing it to `lambda i32 adjust[&offset](i32 n) = n + offset;` reads 100 at call time and changes the result to 140.

- Define a generic before specializing it in the same file. `specialize sum<i32> as sum32;` produces a concrete function name. Generic structures require explicit specialization. Reuse one specialization's type identity with `using Other = Point;`.
- Inference applies to direct same-file function calls. Every argument matched to one type parameter must agree. Specialize explicitly for parameters appearing only in the result, missing pointee information with bare `nullptr`, cross-module use or taking a function address. Avoid assuming C++ style `sum<int>(a, b)` call syntax.
- `lambda resultType name[&variable](parameters) = expression;` declares a named local function. It automatically captures referenced locals by value and can explicitly capture by reference. Copying a pointer copies the address. Use one expression and direct invocation. Do not take the lambda's address, pass it as a callback, return it, recurse or capture another local function. Prefer explicitly typed captures to avoid unresolved `auto` types.

## 14. Function pointers and explicit context

```mica
callback Step = i32(i32*, i32);
struct Counter { i32* value; Step apply; }

i32 add(i32* p, i32 n) {
    *p += n;
    return *p;
}

i32 main() {
    i32 n = 40;
    Counter c = Counter{&n, &add};
    return c.apply(c.value, 2);
}
```

`Step` describes a callback signature, `&add` supplies the code address and `c.value` carries explicit context. Another function with the same signature can replace `c.apply`. The default convention is C, also written `callback Step = "C" i32(i32*, i32);`. Keep the address, context and image valid during calls.

Callback parameter types, result and convention must match. Typical parameters include built-in scalars, local pointers to built-in scalars and `void*`. Reference parameters, nested callbacks, aggregates and pointers to aggregates are invalid. Invoking a null callback raises `E_NULL`. Indirect calls are unavailable in `closed` call chains and in current native dual-width workers. If a native API saves a callback, arrange unregistration, wait for active calls and then release the context.

## 15. Shared addresses and atomic synchronization

```mica
extern "mica" i32 atomic_fetch_add_i32_relaxed(i32* cell, i32 delta);
extern "mica" i32 atomic_load_i32_acquire(const i32* cell);

i32 main() {
    i32 count = 40;
    ref auto alias = count;
    i32 before = atomic_fetch_add_i32_relaxed(&alias, 2);
    if (before != 40) { return 1; }
    return atomic_load_i32_acquire(&count);
}
```

`&alias` and `&count` give the same address. `fetch_add` returns the old value and `load` reads the new value. This example exercises a read-modify-write on one object. `ref`, ordinary pointers and `counter++` provide no thread synchronization by themselves. Coordinate conflicting accesses to shared data with suitable atomics or the same synchronization mechanism.

Integer atomic operations require alignment to the type's size. `relaxed` suits an independent counter. Publish other writes with a `release` store and a corresponding `acquire` load observing that publication. `acq_rel` combines the two semantics for a read-modify-write. `seq_cst` supplies a consistent total order for those operations. One atomic operation cannot maintain an invariant across several fields or extend storage lifetime.

## 16. Common mistakes and corrections

These are fragments showing where a mistake occurs. Distinguish build diagnostics from runtime faults. Address the first diagnostic and check again before interpreting later errors.

| Invalid form or condition | Typical diagnostic | Correction |
|---|---|---|
| `u8 n = 42;` or `i32 n = 1.0;` | `E_TYPE` | Use `42u8` or `i32(1.0)` to express the desired type |
| `256u8`, `u8'字'` or `u'🙂'` | `E_LITERAL` | Choose a wider integer or a suitable character encoding |
| `if (1) { ... }` | `E_TYPE` | Use a Boolean condition such as `if (n != 0)` |
| `i32 n; n++;` or taking `&n` before initialization | `E_UNINITIALIZED` | Assign once on each path before reading |
| `auto p = nullptr;` | `E_AUTO` | Write `i32* p = nullptr;` |
| `const char* a = "hi"; *a = 0u8;` | `E_CONST` | Copy into `char a[] = "hi";` and write to `a[0]` |
| `char a[5] = "hello";` | `E_ARITY` | Allow room for the terminator with `char a[6]` or infer with `[]` |
| `i32 f(bool b) { if (b) { return 1; } }` | `E_RETURN` | Supply a result on the false path |
| `return 1; return 2;` | `E_UNREACHABLE` | Remove the unreachable statement or add a conditional branch |
| `++n;` or `case 1: return 1;` | `E_SYNTAX` | Write `n++;` or `case 1: { return 1; }` |
| `i32 x = 1; i32 x = 2;` at the same level | `E_BINDING` | Reassign the existing variable or introduce a nested block |
| `ref i32 v = 42;` or passing a literal to a `ref` parameter | `E_REF` | Initialize a bindable variable first or pass by value |
| `void* p = nullptr; return *p;` | `E_TYPE` | Retain the correct pointer type and check for null before dereferencing |
| `i32* f(i32 n) { return &n; }` | `E_POINTER_ESCAPE` | Return a value or let the caller own and pass the object |
| `struct Node { Node next; }` | `E_LAYOUT_CYCLE` | Use `Node* next;` and manage the target's lifetime |
| `Row{1, 2}` after `array Row = i32[3];` | `E_ARITY` | Supply the third item or zero-initialize the whole named array |
| `i32 a[2]; return a[2];` | `E_BOUNDS` | Check `0 <= i && i < a.length` before indexing |
| `heap i32 x;` | `E_HEAP` | Provide an initializer such as `heap i32 x = 0;` |
| Using `a` after `heap Buffer b = move a;` | `E_MOVE` | Use the new owner only. End outstanding borrows before moving |
| `defer { return; }` | `E_DEFER` | Return outside the cleanup block and retain only permitted actions |
| `sum(1, 2u8)` for a shared generic parameter | `E_GENERIC` | Convert explicitly to one type |
| Returning a local lambda's address | `E_LAMBDA` | Use an ordinary named function and separate context as in section 14 |

Investigate `W_LAYOUT_WIDTH` by comparing layouts and offsets. For `W_PLATFORM_NAME` check whether a shared name denotes a type on one target and a value on another. Apply `allow(platform_name)` to a conditional variable or function only when that difference is intentional. `allow(unused)` covers unused declarations only. Width checks normally focus on use sites. `mica.strict-widths` includes unused declarations. Type, initialization, escape and API checks still apply.

## 17. Sources

In the distribution, `USAGE.en.md` covers language basics in section 2, multi-file projects in section 4, exports and callbacks in section 5, and diagnostics in section 8. `native-products.md` explains how different products use the same source.

