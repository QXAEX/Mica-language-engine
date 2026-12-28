# Mica 语言速查

适用版本为 Mica Engine **3.0.0-native-preview.6**。本文按普通单域控制台程序说明语法。代码采用内置运算符和类型名。若工程启用了扩展或声明了别名，先检查其定义。文中每个 `mica` 代码块都是独立源文件，预期退出码都是 **42**。不要把不同示例的入口拼在一起。

| 要解决的问题 | 查阅位置 |
|---|---|
| 从空文件写程序、处理小数和字符串 | 1–3 |
| 初始化、同名变量、运算顺序、分支与循环 | 4–5 |
| 写函数、传参、获得原变量地址、区分乘法与指针 | 6–8 |
| 表示结构、固定容量、动态内存或共享视图 | 9–11 |
| 异常、清理资源、移交所有权 | 12 |
| 复用代码、捕获局部变量、实现回调、并发更新 | 13–15 |
| 从错误代码反查原因、核对来源 | 16–17 |

## 1. 写一个程序

保存为 UTF-8 的 `sample.mica`。控制台入口是 `i32 main()`，不带参数。`return` 给出进程退出码。下例通过 `ref` 修改原变量，没有任何屏幕输出。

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

在允许构建和运行的目标环境中，从 Engine 根目录执行对应命令。选用没有同名文件的可写输出位置。先确认编译器退出码为 0 再执行程序。程序返回的非零值 42 是本页示例约定的结果。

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

- 标识符区分大小写，首字符为 ASCII 字母或 `_`，后面还可用数字，最长 128 字节。注释用 `//` 和 `/* ... */`。声明、赋值、返回和调用语句末尾写分号。条件与循环体写花括号。
- 程序从函数开始组织。常见顶层声明有函数、具名聚合类型、`using`、`constexpr`、`enum`、回调类型、全局指针和 `state`。需要普通局部变量时放入函数体。避免直接套用 C++ 的头文件、预处理宏、类、引用符号 `T&` 或标准库函数。
- 每个源文件都参与语法检查。`plan` 只解析模块依赖。检查语义可以把上面构建命令的目标和输出改成 `--goal types@1 -o types.json`，去掉 `--executable`。只有实际构建所需产物才能验证该后端的全部限制。

## 2. 类型、字面量和转换

| 规范类型 | 字节 | 常用别名或写法 |
|---|---:|---|
| `i8`、`u8` | 1 | `sbyte`、`int8_t` 对应 `i8`。`char`、`char8`、`char8_t`、`byte`、`uint8_t` 对应 `u8` |
| `i16`、`u16` | 2 | `short`、`int16_t` 对应 `i16`。`ushort`、`uint16_t`、`char16`、`char16_t` 对应 `u16` |
| `i32`、`u32` | 4 | `int`、`int32_t` 对应 `i32`。`uint`、`uint32_t`、`char32`、`char32_t` 对应 `u32` |
| `i64`、`u64` | 8 | `int64_t`、`uint64_t` |
| `f32`、`f64` | 4、8 | `float`、`double`，IEEE 754 单精度和双精度 |
| `bool` | 4 | `true`、`false`，数值表示为 1、0 |
| `isize`、`usize` | 4 或 8 | `intptr_t`、`ptrdiff_t` 对应 `isize`。`uintptr_t`、`size_t` 对应 `usize` |
| `T*`、`void*` | 4 或 8 | 当前执行域的地址。`ptr` 等价于 `void*`，`ptr32` 和 `ptr64` 分别是固定 4、8 字节的不透明指针 |
| `void` | 无 | 函数无返回值。不能声明 `void` 对象或查询 `sizeof(void)` |

Windows 的 `long`、`ulong` 是 32 位，Linux 分别对应 `isize`、`usize`。`wchar`、`wchar_t` 在 Windows 对应 `u16`，在 Linux 对应 `i32`。跨平台文件格式优先显式指定定宽类型和字节序。即使位数相同，`usize` 与 `u64` 仍是不同类型。

- 整数默认 `i32`。支持 `42`、`-128i8`、`0x2Au16`、`0b101010u32`、`42i64`、`42usize`。前导零仍为十进制。后缀紧贴数字。字面量须在类型范围内。用 `i8(0xffu8)` 可显式取同一位模式的有符号值 −1。
- 浮点默认 `f64`。可写 `10.5`、`1.05e1f32`、`42f64`，小数点两侧均需数字。`f32` 的有效精度是 24 个二进制位，`f64` 是 53 位。先转换再计算才能减少中间舍入。浮点除零遵循 IEEE 754。
- 一般赋值、算术、比较、实参和返回值要求类型匹配。用目标类型包住表达式进行转换，如 `i32(n)`、`f64(x)`、`bool(n)`。整数窄化保留低位，浮点转整数向零截断，超界取端点，NaN 转整数为 0。数值转 `bool` 时只有零为假。

```mica
i32 main() {
    auto sample = 1.05e1f32;
    const f64 gain = 4.0;
    if (sample < 0.0f32) { return 1; }
    return i32(f64(sample) * gain);
}
```

`sample` 的类型是 `f32`，值为 10.5。显式扩展为 `f64` 再乘 4，最后把 42.0 转为 `i32`。

## 3. 字符、字符串和可写副本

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

`A` 指向映像中的只读字节。`buffer` 有自己的 8 个字节，初值包含 5 个字母、尾零和两个补零。`mark` 改写副本，`*` 的 ASCII 值是 42。若要禁止重新给 `A` 赋值，用 `const char* const A = "hello";`。

| 字面量 | 码元和结果 |
|---|---|
| `'A'`、`'字'`、`'\u{1F642}'` | 一个 Unicode 标量，默认 `u32` |
| `u8'A'`、`'A'u8` | 都是 `65u8`。前缀要求单个 UTF-8 码元，后缀允许 0 至 255 的整数码值 |
| `"字"`、`u8"字"` | UTF-8，`const char*`，`sizeof("字")` 是 4 |
| `u"🙂"` | UTF-16，`const char16*`，含代理对与尾零，共 6 字节 |
| `U"🙂"` | UTF-32，`const char32*`，含尾零共 8 字节 |
| `L"🙂"` | 原生宽字符，`const wchar_t*`，Windows 为 6 字节，Linux 为 8 字节 |

`sizeof("hello")` 是 6，`sizeof(A)` 是指针宽度。`""` 指向一个零码元。`nullptr` 表示空地址。`"A\0B"` 在内存中有 4 个字节，按 C 字符串读取在第一个零字节处停止。常用转义有 `\\`、`\"`、`\'`、`\n`、`\r`、`\t`、`\0`、`\xHH`、`\uHHHH`、`\UHHHHHHHH`、`\u{1F642}`。相同文本的地址可能合并，比较内容时按长度逐码元比较。字面量地址仅在对应映像加载期间有效。

## 4. 声明、常量与作用域

- `i32 n;` 可先声明。数值和布尔局部变量在所有能到达读取点的路径上都要先赋值。`n++;`、`n += 2;`、`&n`、作为实参均要求已有值。`sizeof(n)` 不读取该值。可变指针省略初值为空，结构体和固定数组按字段或元素清零。
- `const i32 result;` 可以在 `if` 和 `else` 中各完成一次首次赋值。同一执行路径不能重复赋值。循环体内重新声明会创建本轮的绑定。`const` 作用于聚合对象时禁止修改其字段或元素。指针是否允许改写所指数据，由相应层级的 `const` 决定。
- `auto copy = value;` 从局部初值推导并按值复制。`const auto x = 42;` 固定局部值。不能单写 `auto x;`，不能从裸 `nullptr` 或无结果调用推导。使用 `auto p = &n;` 或 `i32* p = nullptr;`，不要写 `auto* p`。`ref auto` 表示别名。
- 形参与函数体最外层在同一作用域，不能重复声明。内层 `{ i32 x = x + 1; }` 的初值读取外层 `x`，初始化完成后内层名称生效。块结束后恢复外层绑定。局部变量也可能遮蔽同名函数、导入名或类型。`for` 的初始化变量仅在该循环有效。
- `using Byte = u8;` 给已有类型另一个名字。`constexpr i32 Count = 1 << 2;` 是顶层定宽整数常量。可用在数组长度和后续整数常量表达式中。依赖运行时调用、本机位宽和对象布局的表达式不适用。`enum Mode : Byte { Stop, Load = 2, Run, }` 使 `Mode.Run` 等于 `3u8`，枚举默认底层类型为 `i32`。
- 顶层需要共享标量时可写 `state i32 calls;`，省略初值为零。`state heap i32 total = 40;` 可配合 `state ref i32 view = total;`，让两个名字共享同一份持久存储。`state ref` 必须最终指向同域同类型的 `state heap`。普通地址不能持久化。

## 5. 运算顺序和控制流

默认内置运算符按结合强度从高到低排列。成员、下标和调用优先，接着是前缀 `! ~ + - & *`，然后依次为 `* / %`、`+ -`、`<< >>`、`< <= > >=`、`== !=`、`&`、`^`、`|`、`&&`、`||`、`?:`。三目表达式右结合。使用 `(flags & mask) != 0u32` 显式分组。`^` 表示按位异或。

- 整数加减乘、取负和增减按其位宽回绕。`255u8 + 1u8` 得 `0u8`，`u16(255u8) + 1u16` 得 `256u16`。整数除法向零截断，`-7 % 3` 是 −1。移位右侧可为任意整数，实际次数对左侧位数取模。有符号右移补符号位。
- 赋值、`+= -= *= /= %= &= |= ^= <<= >>=`、后缀 `n++` 与 `n--` 是语句，也能用于合适的循环更新位置。不要写 `++n;`、`return n++;` 或链式赋值。普通表达式可独立成句并丢弃结果。
- `if`、循环条件、`!`、`&&`、`||` 和三目条件需要 `bool`。`&&`、`||` 与 `?:` 只求值必要部分。三目两个分支的类型须兼容。未执行的代码也需通过静态检查。
- `if (ok) { ... } else if (retry) { ... } else { ... }` 按顺序判断。`while (ok) { ... }` 可执行零次。`do { ... } while (ok);` 至少执行一次。`for (i32 i = 0; i < n; i++) { ... }` 的三个部分均可省略，空条件视为真。
- `switch` 的整数选择值只计算一次。分支必须带冒号和花括号。`case` 使用同类型的单个常量值，如 `case 2:`、`case 65u8:` 或 `case Mode.Run:`。值不能重复。至少一个 `case`，可选 `default` 放在最后。块尾自动离开 `switch`，没有隐式贯穿。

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

第 0 轮 `continue` 转到 `for` 的步进。第 1 轮 `break` 退出最近的 `switch`，然后执行 `n++` 得 41。第 2 轮没有匹配，也会执行 `n++` 得 42。第 3 轮 `break outer` 退出外层循环。循环标签在函数内唯一。`continue outer;` 会先执行外层 `for` 的步进，若目标是 `while` 或 `do` 则进入条件判断。

## 6. 函数、可见性和传参

函数签名采用 `返回类型 名称(类型 参数名, ...)`。支持前向调用、递归和相互调用。按值形参是独立副本，可在函数内修改。带结果函数的正常退出路径都要返回匹配类型。`void reset() {}` 和 `void reset(void) {}` 均无参数，可自然结束、写 `return;` 或用 `return reset();` 转发无结果调用。

| 目的 | 写法与效果 |
|---|---|
| 文件内部的辅助函数 | `hidden i32 inc(i32 x) { return x + 1; }`。无修饰和 `internal` 也限制在本模块 |
| 同一工程的其他源文件调用 | 成员文件先写 `module calc;` 再写 `public i32 twice(i32 n) { return n * 2; }`。调用文件在函数之前写 `import calc;`，用 `calc.twice(21)` 调用。把成员文件列入 `sources` |
| 对外导出 | `export "Evaluate" i32 evaluate(i32 x) { return x + 2; }`。源代码用声明名 `evaluate`，外部按区分大小写的 `Evaluate` 查找。不指定字符串时以声明名导出 |
| 借用原变量 | `void add(ref i32 total, i32 delta)` 用 `add(n, 2)` 调用。可直接传入可写的 `i32` 字段，如 `add(pair.left, 2)`，修改的是 `pair` 中的原字段。只读借用用 `ref const i32 n`。`ref` 参数限同域工程内部调用 |
| 传递可空地址 | `void mark(char* p)` 用 `mark(&buffer[0])` 调用。调用者和函数各持有一份地址值。改写 `*p` 修改原对象 |
| 限制调用链 | `closed i32 f(i32 x) { return x; }` 可在同域递归，要求可证明所有传递调用目标闭合。不能指望用间接调用绕开检查 |

实参从左到右各求值一次。先传的值保留当时的副本，先绑定的引用会看到进入函数前对原对象的修改。`row[next()] += change();` 先确定左侧地址和下标、检查边界、读取旧值，再求右侧并写回。寻址失败时右侧不执行。右侧抛出异常时本次写回被跳过，已发生的其他副作用保留。

## 7. 多级指针、别名与生命周期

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

`identity` 的参数和返回类型均为 `i32**`。形参 `pair` 保存了调用者指针变量的地址。返回 `pair` 原样交回这个地址。`q` 是 `p` 的别名，`&q == &p`。赋值 `q = &second;` 改写 `p` 的内容，`copy` 仍指向 `first`。`*pp` 访问 `p`，`**pp` 访问 `second`。

- `T* p` 的星号构成类型，前缀 `*p` 解引用，中缀 `a * b` 相乘。普通独立语句 `T * p;` 若 `T` 为可见的值会按乘法解析。要明确声明指针，写 `T* p = nullptr;`。空格不决定含义。为消除潜在扩展歧义，把乘法与解引用写成 `a * (*p)`。
- `ref auto x = value;` 给已有变量增加名字。`ref auto x = row[i];`、`ref auto x = *p;` 与 `ref auto x = p->field;` 在绑定时确定目标。之后改变 `i` 或 `p` 不会重新选择目标。通过别名可继续用原类型允许的 `&`、`*`、`.`、`->` 和下标。
- 普通局部别名本身可先于原变量的首次赋值，`i32 n; ref auto v = n; v = 42;` 合法。引用实参必须是已初始化的可绑定对象。不能直接绑定字面量、临时值、全局、持久状态、`guard` 或数组 `.length`。
- `const i32* p` 限制 `*p`，`i32* const p` 限制 `p`，`const i32* const p` 同时限制两者。复制指针不会消除间接只读限定。普通类型化指针最多八层。可用 `nullptr` 初始化和比较，禁止地址加减、整数与地址互转。
- `&obj.field`、`&row[i]`、`&p->field`、`&*p` 都要求目标有效。访问空指针触发 `E_NULL`。禁止返回当前局部对象、按值形参或局部堆对象的地址。`return p;` 和 `return &p;` 的寿命不同。通过二级指针或引用形参写入新地址会受保守的逃逸检查限制，清空时可显式写 `nullptr`。

## 8. 不透明地址和字节访问

`void*` 可以保存本域的可写数据地址。只读地址用 `const void*`。`void**` 可以解引用一层得到 `void*`。`ptr*` 不是多级指针的合法拼写。函数外的普通全局指针跟随主目标，局部指针和签名跟随函数的执行位宽。不能把地址或 `ref` 当作跨进程数据。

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

上述 `extern "mica"` 按名称和精确签名声明编译器原语。已知地址确实属于有效、对齐且仍然存活的 `i32` 对象，才可恢复这种类型的访问。`ptr_view_i32` 提供只读视图。不能靠普通赋值把 `void*` 还原为具体指针。

处理非对齐字节区时，可声明 `extern "mica" u32 memory_read_u32(const void* p, usize bytes, usize offset);` 和 `extern "mica" void memory_write_u32(void* p, usize bytes, usize offset, u32 value);`。容量和偏移按字节计，使用真实长度，数值按目标字节序表示。越界报 `E_BOUNDS`，非零长度访问空地址报 `E_NULL`。`memory_move` 支持区域重叠，`memory_fill` 重复写入一个字节。

## 9. 结构体、继承、联合体和布局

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

- `Base a;` 与 `Base a = Base{};` 递归清零。非空构造按声明顺序给出全部字段，类型必须匹配。按值传参、返回和整值赋值复制字段。指针字段只复制地址。不同名义类型即便布局一致也不能直接赋值。比较结构体时逐字段比较。
- `child.value` 等价于 `child.base.value`。`p->value` 等价于 `(*p).value`。结构体可多层单继承，基类存放在偏移 0 的 `base` 字段中。传递基类值或指针时显式选择 `child.base` 或 `&child.base`。继承定义数据布局和字段查找，动态分派可用第 14 节的回调表。
- `struct Node { Node* next; i32 value; }` 可引用本类型。字段不能按值直接或间接包含自身。`sizeof(T)`、`alignof(T)`、`offsetof(T, inner.field)` 均返回按字节计的 `i32`。也可以传入可见变量名作为第一个参数。偏移路径只沿按值字段深入。上例 `sizeof(Base)` 为 8，`extra` 在偏移 8，`sizeof(Child)` 为 12。
- `array Bytes = u8[4]; union Word { u32 value; Bytes bytes; }` 定义共享存储。`Word w = Word{40u32};` 用首个成员初始化，`w.bytes[0] += 2u8;` 在 x86/x64 小端目标上使 `w.value` 为 `42u32`。所有成员偏移为 0，大小按最大成员的大小和最大对齐计算。联合体中禁止直接或间接包含指针、回调、动态数组和 `bool`，也不能持久化。

## 10. 局部数组、具名数组和矩阵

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

| 写法 | 行为 |
|---|---|
| `int nums[3] = {40, 1};` | 局部数组允许省略末尾元素并自动补零，得到 40、1、0 |
| `int nums[] = {40, 2};` | 由初值推导长度 2。省略长度时需有能确定正长度的初值 |
| `char s[] = "hello";` | 数组含尾零，`s.length` 和 `sizeof(s)` 都是 6 |
| `char16 s[] = u"你好🙂";` | 5 个 UTF-16 码元，包含代理对和尾零，共 10 字节 |
| `Row a = Row{};` | 具名定长数组清零，非空构造必须提供完整元素列表 |
| `Row b = a;` | 整体复制。具名数组与同形状的匿名局部数组仍有类型区别 |
| `Row* p = &a;` | 用 `(*p)[i]` 访问第 `i` 项。需要首元素地址时用 `&a[0]` |

固定长度范围为 1 至 65,536。单次构造最多显式列出 255 项，局部文本初值的尾零也计入。大数组可先清零再按下标填充。`.length` 只读，下标和长度为 `i32`。下标从 0 开始，常量越界会在编译期拒绝，动态越界可用 `catch (E_BOUNDS index)` 捕获。`Grid` 包含 2 行、每行 3 个 `i32`，总共 24 字节。上例 `sum` 收到副本。要避免复制可接收 `ref const Grid grid`。

## 11. 局部堆、动态数组、切片和移交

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

`Buffer{4}` 分配 4 个清零的整数。`slice(1, 2)` 从下标 1 开始取 **2 个元素**。`middle` 与 `work` 共用元素区，写入后得到 0、21、21、0。`move` 移交释放责任，不复制这 4 个整数。

- `heap i32 x = 40;` 与 `heap Pair p = Pair{40, 2};` 仍通过值和字段操作，`&x`、`&p` 取得借用地址。局部 `heap` 必须写初值。离开所属块时自动释放，不能返回其地址。
- 具名动态数组由 `heap` 所有者创建。`Buffer values` 形参已经借用元素，读接口写 `const Buffer values`。局部视图用 `slice(start, count)`。禁止整体复制、替换、返回或直接取动态数组描述符的地址。可以传递同域的元素引用。
- 长度、起点、数量和下标均用 `i32`。元素区最多 256 KiB。允许零长度，`work.slice(work.length, 0)` 合法。`sizeof(Buffer)` 仅计描述符，32 位为 8、64 位为 16 字节。动态数组不能嵌入其他聚合或持久状态，避免使用含地址的元素。
- 所有权只能在同一块中移交给新声明。移交后不能使用旧名。仍有同块切片、元素引用或待执行清理借用时，先结束借用再移交。显式取出元素地址后编译器也会阻止移交。不能移动借用的切片和形参。

## 12. 异常、延迟清理和资源所有权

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

`fail` 抛出标签 7 和整数载荷 42。先执行 `defer mark(4)`，再释放 `active` 并调用 `mark(2)`。进入 `catch` 时 `trace` 已经是 42。原来的 `first` 移交后不再负责释放。

- `throw 7;` 的默认载荷为 0。`throw 7, expr;` 接受整数，处理分支中的载荷是 `i64`。标签为非负十进制整数，最大为 `9223372036854775807`。`catch (7)` 可省略载荷。至少写一个 `catch`，按顺序匹配，`catch (*)` 放到最后。显式抛出的异常必须在离开 `main`、导出或清理边界前处理。
- 可捕获 `E_DIVZERO`、`E_OVERFLOW`、`E_BOUNDS`、`E_NULL` 和 `E_ALLOC` 等运行时故障。整数除零及最小有符号值除以 −1 或对 −1 取余时，载荷为被除数。`catch (*)` 无法恢复进程退出等系统级故障。
- `defer f(x);` 在登记时绑定变量，退出块时读取当时的值。多个清理动作按后进先出执行，先求出并保存返回值，再执行清理。正常结束、提前返回、循环跳转与异常离开块时，均会执行已经登记的动作。`defer { ... }` 可含调用、赋值、嵌套块和条件，禁止声明、循环、另行登记或跳转。
- `guard T a = expr with release;` 在初始化成功后登记一次释放。释放函数在同域按值接收一个 `T`，返回 `void` 或 `i32`。用 `a.value` 读取标量，聚合继续选择可读字段。`guard T b = move a;` 把责任移到新位置，禁止再次使用 `a`。同块 `guard` 与 `defer` 按登记位置逆序执行，然后释放局部堆对象。

## 13. 泛型和局部 Lambda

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

`sum` 由两个 `i32` 实参推导类型，得到 40。`adjust` 捕获声明时的 2，最终返回 42。改成 `lambda i32 adjust[&offset](i32 n) = n + offset;` 后，调用时读取 100，结果变为 140。

- 定义和实例化放在同一文件，先定义再实例化。`specialize sum<i32> as sum32;` 产生可按普通函数调用的具体名字。泛型结构体需要显式实例化。想复用某次实例的类型身份，用 `using Other = Point;`。
- 函数推导仅用于同文件直接调用。同一类型参数的实参须一致。仅出现在返回类型的参数、裸 `nullptr` 缺少的指向类型、跨文件导出或需要取址的具体目标，宜显式实例化。禁止凭空生成 C++ 风格的 `sum<int>(a, b)` 调用。
- `lambda 返回类型 名称[&变量](参数列表) = 表达式;` 是具名局部函数。自动按值捕获用到的局部变量，可选择显式按引用捕获。复制指针只复制地址。当前支持单表达式和直接调用。不要取其地址、传给回调、返回函数本身、自递归或捕获另一局部函数。捕获变量优先显式声明类型，避免尚未完成推导的 `auto`。

## 14. 函数指针与显式上下文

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

`Step` 声明回调签名，`&add` 提供函数地址，`c.value` 显式携带上下文。可把同签名的另一个函数赋给 `c.apply`。默认使用 C 调用约定，也可写 `callback Step = "C" i32(i32*, i32);`。调用前保证地址、上下文和所属映像仍然有效。

回调类型要求参数、结果和调用约定匹配。常见参数是内置标量、指向内置标量的本域指针或 `void*`。禁止 `ref`、嵌套回调、聚合值或指向聚合的指针。空回调调用触发 `E_NULL`。间接调用不适用于 `closed` 调用链和当前原生双域工作进程。原生 API 保存回调时，应用负责注销、等待调用结束和释放上下文。

## 15. 共享地址与原子同步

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

`&alias` 和 `&count` 是同一地址。`fetch_add` 返回旧值，`load` 读取新值。示例验证单个对象的读改写语义。`ref`、普通指针和 `counter++` 本身都不提供线程同步。对共享对象的冲突访问要统一使用适当的原子操作或同一同步机制。

整数原语要求地址按类型大小对齐。`relaxed` 适合独立计数。需要发布其他写入时，使用匹配的 `release` 存储和读到发布值的 `acquire` 加载。`acq_rel` 用于兼具两种语义的读改写。`seq_cst` 为相关操作提供一致全序。单次原子操作不保证多个字段的一致性，也不延长存储寿命。

## 16. 错误示例与替代写法

下表只展示错误所在的片段。错误诊断与运行期故障分开处理。检测到多处错误时先修复首条，重新检查后再判断其他问题。

| 错误写法或触发条件 | 常见诊断 | 修正方向 |
|---|---|---|
| `u8 n = 42;` 或 `i32 n = 1.0;` | `E_TYPE` | 用 `42u8` 或 `i32(1.0)` 明确类型 |
| `256u8`、`u8'字'`、`u'🙂'` | `E_LITERAL` | 选择更宽的整数或合适的字符编码 |
| `if (1) { ... }` | `E_TYPE` | 明确布尔条件，如 `if (n != 0)` |
| `i32 n; n++;` 或初始化前 `&n` | `E_UNINITIALIZED` | 先完成每条路径的首次赋值 |
| `auto p = nullptr;` | `E_AUTO` | 写 `i32* p = nullptr;` |
| `const char* a = "hi"; *a = 0u8;` | `E_CONST` | 复制到 `char a[] = "hi";`，再改 `a[0]` |
| `char a[5] = "hello";` | `E_ARITY` | 保留尾零空间，写 `char a[6]` 或用 `[]` 推导 |
| `i32 f(bool b) { if (b) { return 1; } }` | `E_RETURN` | 补齐假分支的返回路径 |
| `return 1; return 2;` | `E_UNREACHABLE` | 删除无前驱语句或改成条件分支 |
| `++n;` 或 `case 1: return 1;` | `E_SYNTAX` | 改为 `n++;` 或 `case 1: { return 1; }` |
| `i32 x = 1; i32 x = 2;` 在同一层 | `E_BINDING` | 给已有变量赋值或创建独立的内层块 |
| `ref i32 v = 42;` 或把字面量传给 `ref` 参数 | `E_REF` | 先声明并初始化可绑定变量，或改为按值形参 |
| `void* p = nullptr; return *p;` | `E_TYPE` | 显式保留正确的指针类型，解引用前检查空值 |
| `i32* f(i32 n) { return &n; }` | `E_POINTER_ESCAPE` | 返回值，或让调用者持有并传入目标地址 |
| `struct Node { Node next; }` | `E_LAYOUT_CYCLE` | 改为 `Node* next;` 并管理目标寿命 |
| `array Row = i32[3];` 后使用 `Row{1, 2}` | `E_ARITY` | 补全具名数组的第三项或整体清零 |
| `i32 a[2]; return a[2];` | `E_BOUNDS` | 使用 `0 <= i && i < a.length` 的受检下标 |
| `heap i32 x;` | `E_HEAP` | 提供初值，如 `heap i32 x = 0;` |
| `heap Buffer b = move a;` 后使用 `a` | `E_MOVE` | 后续只使用新的所有者 `b`，并在移交前结束相关借用 |
| `defer { return; }` | `E_DEFER` | 将返回移到清理块外，块内仅保留允许的动作 |
| 同一泛型参数匹配 `sum(1, 2u8)` | `E_GENERIC` | 先显式转换为统一类型 |
| 返回局部 Lambda 的地址 | `E_LAMBDA` | 使用第 14 节的具名普通函数和独立上下文 |

`W_LAYOUT_WIDTH` 要核对布局与字段偏移。`W_PLATFORM_NAME` 要核对同一名称在不同目标上作为类型或值时是否改变语义。确实需要保留差异时，才在相应的条件变量或函数上添加 `allow(platform_name)`。`allow(unused)` 仅针对未使用声明。默认位宽策略检查实际使用点，`mica.strict-widths` 也检查未使用声明。位宽检查不会取代类型、初始化、逃逸或接口检查。

## 17. 参考依据

发行包的 `USAGE.zh-CN.md` 第 2 节覆盖基础语法，第 4 节介绍多文件工程，第 5 节介绍导出与回调，第 8 节介绍诊断。`native-products.md` 说明不同产物如何使用同一份源码。

