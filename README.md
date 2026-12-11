# js2cpp

[English](#english) | [简体中文](#简体中文)

---

&lt;a id=&quot;english&quot;&gt;&lt;/a&gt;

## English

**JavaScript (ES5/ES6–ES2024) to semantically-equivalent C++17 transpiler.**

`js2cpp.js` is a zero-dependency, single-file Node.js CLI tool that parses JavaScript, performs lexical/closure scope analysis, and emits a self-contained C++17 source file bundled with a complete ECMAScript & Node.js compatibility runtime.

### Features

- **Single-File Output**: Emits one standalone `.cpp` file containing both the transpiled program and the full C++ runtime—no external C++ libraries required.
- **Broad ECMAScript Support (ES5 – ES2024)**:
  - **Core & Scoping**: `var`/`let`/`const` (with TDZ), closures, Annex B block functions, `with`, destructuring, spread/rest, default parameters, optional chaining (`?.`), nullish coalescing (`??`), logical assignment (`&&=`, `||=`, `??=`).
  - **Classes**: `class`, `extends`, `super()`, `super.prop`, getters/setters, ES2022 private fields/methods/accessors (`#x`, `#m()`, `#x in obj`), static fields, and `static {}` initialization blocks.
  - **Control Flow & Async**: `try`/`catch`/`finally`, labeled `break`/`continue`, `for...in`, `for...of`, `for await...of`, generators (`function*`, `yield`, `yield*`), `async`/`await`, async generators (`async function*`), and Top-Level Await (TLA).
  - **Runtime `eval()` & `Function()`**: Built-in runtime JS lexer, recursive-descent parser, and tree-walking interpreter supporting direct/indirect `eval` and `new Function(...)`.
  - **ES2024 Builtins**: `BigInt`, `ArrayBuffer` (`resize`, `transfer`, `transferToFixedLength`), `SharedArrayBuffer` (`grow`), `DataView` (incl. `Float16`), TypedArrays (incl. `Float16Array`, `BigInt64Array`, `BigUint64Array`), `Atomics` (`wait`, `waitAsync`, `pause`), `Promise` (`allSettled`, `any`, `withResolvers`), `Proxy`, `Reflect`, `Map`/`Set`/`WeakMap`/`WeakSet`, `WeakRef`, `FinalizationRegistry`, `AggregateError`, `Object.groupBy`, `Map.groupBy`, `Array.fromAsync`, `toReversed`/`toSorted`/`toSpliced`/`with`, `String.prototype.isWellFormed`/`toWellFormed`.
  - **ES2024 RegExp Engine**: Custom backtracking engine with lookbehind, named capture groups, `d` indices, `u`/`v` unicode & set operations, and `\p{...}` / `\P{...}` Unicode property escapes.
- **Auto-Bundling & ES Modules**:
  - Automatically bundles relative/npm dependencies via `esbuild` into an IIFE (preserving module-local `__dirname`/`__filename` and rewriting `require.main === module` entry guards).
  - Native multi-module ES Module pipeline with live bindings, circular dependency initialization, and Top-Level Await support.
- **Node.js / CommonJS Shims**:
  - Globals: `require`, `module`, `exports`, `__filename`, `__dirname`, `global`, `globalThis`, `process`, `Buffer`, `console`, `setTimeout`, `setInterval`, `setImmediate`, `queueMicrotask`, `performance`, `atob`/`btoa`, `TextEncoder`/`TextDecoder`.
  - Built-in modules (`node:` prefix supported): `fs` (sync & `fs.promises`), `path`, `os`, `util`, `events`, `assert` (incl. `assert.strict`), `buffer`, `tty`, `url`, `http`, `https` (backed by system `curl`), `process`.

### Requirements

- **Node.js** (to run `js2cpp.js`)
- **C++17 compiler** (`g++` or `clang++`) to compile the generated `.cpp` output
- **esbuild** *(optional)*: Required only when transpiling projects with third-party `node_modules` or mixed CommonJS/ESM dependencies (`npm install esbuild` or `esbuild` on `PATH`)
- **curl** *(optional)*: Required at runtime only if the transpiled program uses `require("http")` or `require("https")`

### Usage

```bash
node js2cpp.js <input.js> [options]
```

#### CLI Options

| Option | Description |
| :--- | :--- |
| `-o, --output <file>` | Output C++ file path (default: `<input>.cpp`) |
| `--compile` | Compile the generated `.cpp` to a `.bin` executable using `g++ -O1` |
| `--run` | Compile and immediately execute the resulting binary |
| `--std <std>` | C++ standard passed to `g++` (default: `c++17`) |
| `--no-bundle` | Disable automatic `esbuild` bundling for `require()` / `import` |
| `--save-bundle [path]` | Save the intermediate `esbuild` IIFE bundle to a file |
| `-h, --help` | Display help information |

#### Examples

Transpile `app.js` to `app.cpp`:

```bash
node js2cpp.js app.js
```

Transpile, compile, and run in one step:

```bash
node js2cpp.js app.js --run
```

Transpile to a custom C++ path and compile with C++20:

```bash
node js2cpp.js app.js -o build/app.cpp --compile --std c++20
```

### Architecture

`js2cpp.js` is organized as a self-contained distribution containing:

1. **Parser**: Inlined `@babel/parser` configured with `sourceType: "unambiguous"`.
2. **Bundler / Module Resolver**:
   - Detects `require()` and `import`/`export` usage.
   - Uses `esbuild` (when available and not disabled via `--no-bundle` or blocked by Top-Level Await) to inline dependencies into a single IIFE, or falls back to the native ES module pipeline (`generateModules`).
3. **Scope Analysis (`ScopeBuilder`)**:
   - Builds a lexical/variable scope tree (`function`, `program`, `module`, `block`, `catch`, `with`, `loophead`, `for`, `switch`).
   - Resolves closure capture depths, TDZ checks, `arguments` usage, `eval` tainting, and class-private name slots.
4. **C++ Code Emitter (`Emitter`)**:
   - Emits static C++ functions (`jsf_*` / `jsm*_init` / `jsm*_body`) using `JS::Value`, `JS::Frame`, `JS::Env`, and structured completion unwinding (`JS::Comp`) for `try`/`finally` and iterator closing.
5. **Inlined C++ Runtime (`RUNTIME_SOURCE`)**:
   - Reference-counted object/value model (`JS::Ref<T>`), property descriptors, prototypes, builtins, BigInt, RegExp engine, Promise/microtask/timer loop, CommonJS shims, and portable coroutines.

### Coroutine Backends & Tuning

Generators, `async`/`await`, and Top-Level Await use stackful coroutines. The runtime automatically selects the best backend at C++ compile time:

| Macro | Mechanism | Default Platforms |
| :--- | :--- | :--- |
| `JS2CPP_CORO_UCONTEXT` | `getcontext` / `makecontext` / `swapcontext` | glibc, macOS, BSDs, Android API ≥ 29 |
| `JS2CPP_CORO_ASM` | Inline assembly `za_swap` (x86-64 / aarch64) | musl, Android API < 29 (e.g., Termux) |
| `JS2CPP_CORO_THREAD` | `std::thread` / `pthread` handshake fallback | Windows, 32-bit, or other architectures |

You can force a specific backend at compile time with `-DJS2CPP_CORO_ASM`, `-DJS2CPP_CORO_UCONTEXT`, or `-DJS2CPP_CORO_THREAD`.

#### Runtime Environment Variables

- `JS2CPP_GENSTACK`: Coroutine stack size in bytes (default: `524288` / 512 KB, minimum: `65536`).
- `JS2CPP_MAXDEPTH`: Maximum JS call stack depth before throwing `RangeError` (default: `10000`).
- `JS2CPP_DBG`: Set to a non-empty value when running `js2cpp.js` to print module AST debug info to `stderr`.

### Known Limitations

- **Dynamic `import()` & `import.meta`**: Not supported; throws an error during transpilation.
- **Unbundled Module Specifiers**: Without `esbuild` bundling, native ESM imports only resolve relative paths (`./`, `../`).
- **Runtime `eval()` / `Function()`**: The built-in interpreter supports ES5/ES6+ expressions, classes, destructuring, and generators, but does not support `async`/`await`, `for await`, or `import`/`export` inside dynamically evaluated strings.
- **HTTP/HTTPS Shim**: `http.request` / `https.request` execute synchronously inside `.end()` via the system `curl` binary rather than using non-blocking sockets.

---

&lt;a id=&quot;简体中文&quot;&gt;&lt;/a&gt;

## 简体中文

**将 JavaScript（ES5/ES6–ES2024）转译为语义等价 C++17 的转译器。**

`js2cpp.js` 是一个零依赖、单文件的 Node.js 命令行工具，能够解析 JavaScript 代码、执行词法与闭包作用域分析，并生成自带完整 ECMAScript 与 Node.js 兼容运行时的独立 C++17 源码文件。

### 核心特性

- **单文件输出**：生成单个独立的 `.cpp` 文件，同时包含转译后的程序逻辑与完整 C++ 运行时，无需链接外部 C++ 库。
- **广泛的 ECMAScript 支持（ES5 – ES2024）**：
  - **核心语法与作用域**：`var`/`let`/`const`（含暂时性死区 TDZ）、闭包、Annex B 块级函数、`with`、解构赋值、展开/剩余参数、默认参数、可选链（`?.`）、空值合并（`??`）、逻辑赋值（`&&=`、`||=`、`??=`）。
  - **类（Class）**：`class`、`extends`、`super()`、`super.prop`、getter/setter、ES2022 私有字段/方法/访问器（`#x`、`#m()`、`#x in obj`）、静态字段以及 `static {}` 静态初始化块。
  - **控制流与异步**：`try`/`catch`/`finally`、带标签的 `break`/`continue`、`for...in`、`for...of`、`for await...of`、生成器（`function*`、`yield`、`yield*`）、`async`/`await`、异步生成器（`async function*`）以及顶层 `await`（TLA）。
  - **运行时 `eval()` 与 `Function()`**：内置运行时 JS 词法分析器、递归下降解析器与树遍历解释器，支持直接/间接 `eval` 和 `new Function(...)`。
  - **ES2024 内置对象**：`BigInt`、`ArrayBuffer`（`resize`、`transfer`、`transferToFixedLength`）、`SharedArrayBuffer`（`grow`）、`DataView`（含 `Float16`）、TypedArray（含 `Float16Array`、`BigInt64Array`、`BigUint64Array`）、`Atomics`（`wait`、`waitAsync`、`pause`）、`Promise`（`allSettled`、`any`、`withResolvers`）、`Proxy`、`Reflect`、`Map`/`Set`/`WeakMap`/`WeakSet`、`WeakRef`、`FinalizationRegistry`、`AggregateError`、`Object.groupBy`、`Map.groupBy`、`Array.fromAsync`、`toReversed`/`toSorted`/`toSpliced`/`with`、`String.prototype.isWellFormed`/`toWellFormed`。
  - **ES2024 正则引擎**：自研回溯正则引擎，支持后行断言（lookbehind）、命名捕获组、`d` 索引标志、`u`/`v` Unicode 与集合运算，以及 `\p{...}` / `\P{...}` Unicode 属性转义。
- **自动打包与 ES 模块**：
  - 自动通过 `esbuild` 将相对路径及 npm 依赖打包为 IIFE（保留模块局部 `__dirname`/`__filename`，并改写 `require.main === module` 入口判断）。
  - 原生多模块 ES Module 管线，支持实时绑定（live bindings）、循环依赖初始化以及顶层 `await`。
- **Node.js / CommonJS 垫片**：
  - 全局对象：`require`、`module`、`exports`、`__filename`、`__dirname`、`global`、`globalThis`、`process`、`Buffer`、`console`、`setTimeout`、`setInterval`、`setImmediate`、`queueMicrotask`、`performance`、`atob`/`btoa`、`TextEncoder`/`TextDecoder`。
  - 内置模块（支持 `node:` 前缀）：`fs`（同步与 `fs.promises`）、`path`、`os`、`util`、`events`、`assert`（含 `assert.strict`）、`buffer`、`tty`、`url`、`http`、`https`（基于系统 `curl`）、`process`。

### 环境要求

- **Node.js**（用于运行 `js2cpp.js`）
- **C++17 编译器**（`g++` 或 `clang++`），用于编译生成的 `.cpp` 文件
- **esbuild** *（可选）*：仅在转译包含第三方 `node_modules` 或混合 CommonJS/ESM 依赖的项目时需要（`npm install esbuild` 或确保 `esbuild` 在 `PATH` 中）
- **curl** *（可选）*：仅在转译后的程序运行时使用了 `require("http")` 或 `require("https")` 时需要

### 使用方法

```bash
node js2cpp.js <input.js> [options]
```

#### 命令行参数

| 参数 | 说明 |
| :--- | :--- |
| `-o, --output <file>` | 指定输出 C++ 文件路径（默认：`<input>.cpp`） |
| `--compile` | 使用 `g++ -O1` 将生成的 `.cpp` 编译为 `.bin` 可执行文件 |
| `--run` | 编译并立即运行生成的可执行文件 |
| `--std <std>` | 传递给 `g++` 的 C++ 标准（默认：`c++17`） |
| `--no-bundle` | 禁用针对 `require()` / `import` 的自动 `esbuild` 打包 |
| `--save-bundle [path]` | 将 `esbuild` 生成的中间 IIFE 打包文件保存到指定路径 |
| `-h, --help` | 显示帮助信息 |

#### 使用示例

将 `app.js` 转译为 `app.cpp`：

```bash
node js2cpp.js app.js
```

一步完成转译、编译与运行：

```bash
node js2cpp.js app.js --run
```

输出到指定 C++ 路径并使用 C++20 标准编译：

```bash
node js2cpp.js app.js -o build/app.cpp --compile --std c++20
```

### 架构设计

`js2cpp.js` 采用单文件自包含分发结构，内部由以下模块组成：

1. **解析器（Parser）**：内联 `@babel/parser`，默认配置为 `sourceType: "unambiguous"`。
2. **打包器与模块解析器（Bundler / Module Resolver）**：
   - 自动检测 `require()` 与 `import`/`export` 用法。
   - 在可用且未被 `--no-bundle` 禁用或顶层 `await` 阻断时，调用 `esbuild` 将依赖内联为单个 IIFE；否则回退至原生 ES 模块管线（`generateModules`）。
3. **作用域分析（`ScopeBuilder`）**：
   - 构建词法/变量作用域树（`function`、`program`、`module`、`block`、`catch`、`with`、`loophead`、`for`、`switch`）。
   - 解析闭包捕获深度、TDZ 检查、`arguments` 使用情况、`eval` 污染标记以及类私有名称槽位。
4. **C++ 代码生成器（`Emitter`）**：
   - 生成静态 C++ 函数（`jsf_*` / `jsm*_init` / `jsm*_body`），基于 `JS::Value`、`JS::Frame`、`JS::Env` 以及结构化完成记录展开（`JS::Comp`）实现 `try`/`finally` 与迭代器关闭语义。
5. **内联 C++ 运行时（`RUNTIME_SOURCE`）**：
   - 包含引用计数对象/值模型（`JS::Ref<T>`）、属性描述符、原型链、内置对象、BigInt、正则引擎、Promise/微任务/定时器事件循环、CommonJS 垫片以及跨平台协程。

### 协程后端与调优

生成器、`async`/`await` 与顶层 `await` 基于有栈协程实现。运行时会在 C++ 编译期自动选择最佳后端：

| 宏定义 | 实现机制 | 默认适用平台 |
| :--- | :--- | :--- |
| `JS2CPP_CORO_UCONTEXT` | `getcontext` / `makecontext` / `swapcontext` | glibc、macOS、BSD 系列、Android API ≥ 29 |
| `JS2CPP_CORO_ASM` | 内联汇编 `za_swap`（x86-64 / aarch64） | musl、Android API < 29（如 Termux） |
| `JS2CPP_CORO_THREAD` | `std::thread` / `pthread` 握手切换回退 | Windows、32 位或其他架构 |

编译时可通过 `-DJS2CPP_CORO_ASM`、`-DJS2CPP_CORO_UCONTEXT` 或 `-DJS2CPP_CORO_THREAD` 强制指定协程后端。

#### 运行时环境变量

- `JS2CPP_GENSTACK`：协程栈大小（单位：字节，默认 `524288` / 512 KB，最小 `65536`）。
- `JS2CPP_MAXDEPTH`：触发 `RangeError` 前的最大 JS 调用栈深度（默认 `10000`）。
- `JS2CPP_DBG`：运行 `js2cpp.js` 时设为非空值，可在 `stderr` 输出模块 AST 调试信息。

### 已知限制

- **动态 `import()` 与 `import.meta`**：暂不支持，转译阶段会直接报错。
- **未打包的模块说明符**：在不使用 `esbuild` 打包时，原生 ESM 导入仅支持解析相对路径（`./`、`../`）。
- **运行时 `eval()` / `Function()`**：内置解释器支持 ES5/ES6+ 表达式、类、解构和生成器，但不支持在动态求值字符串中使用 `async`/`await`、`for await` 或 `import`/`export`。
- **HTTP/HTTPS 垫片**：`http.request` / `https.request` 在调用 `.end()` 时通过系统 `curl` 二进制同步执行，而非基于非阻塞套接字。
