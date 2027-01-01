[English](README.md) | 简体中文

# memoize-one

一个只缓存最近一次调用参数对应结果的记忆化（memoization）库。

[![npm](https://img.shields.io/npm/v/memoize-one.svg)](https://www.npmjs.com/package/memoize-one)
![types](https://img.shields.io/badge/types-typescript-blueviolet)
[![Downloads per month](https://img.shields.io/npm/dm/memoize-one.svg)](https://www.npmjs.com/package/memoize-one)

## 设计初衷

记忆化是一种通过缓存结果来避免函数重复执行相同工作的技术。你是用内存（缓存的结果）换取执行速度（无需重新计算结果）。记忆化缓存可能迅速占用大量内存，因此记忆化库通常会提供清除旧缓存值的机制（例如 `maxAge`、`maxSize`、`exclusions` 等等）。

`memoize-one` 采用了一种更简单的思路：只记住_最近一次_的参数及其结果。如果函数以与之前相同的参数再次被调用，则直接返回之前计算出的结果。这种方式确保无需担心内存开销失控，也让本库能够保持极小的体积 🙌。

`memoize-one` 出人意料地覆盖了记忆化的大量真实使用场景——但在某些场景下，更通用的记忆化库会是更好的选择（比如当你希望一个函数同时缓存多组参数及其结果时）。

如果你用过 [`useMemo`](https://react.dev/reference/react/useMemo) 和 [`useCallback`](https://react.dev/reference/react/useCallback)，那么你已经熟悉 `memoize-one` 的工作方式了。

## 用法

```js
import { memoizeOne } from 'memoize-one';

function add(a, b) {
  return a + b;
}
const memoizedAdd = memoizeOne(add);

memoizedAdd(1, 2);
// add function: is called
// [new value returned: 3]

memoizedAdd(1, 2);
// add function: not called
// [cached result is returned: 3]

memoizedAdd(2, 3);
// add function: is called
// [new value returned: 5]

memoizedAdd(2, 3);
// add function: not called
// [cached result is returned: 5]

memoizedAdd(1, 2);
// add function: is called
// [new value returned: 3]
// 👇
// While the result of `add(1, 2)` was previously cached
// `(1, 2)` was not the *latest* arguments (the last call was `(2, 3)`)
// so the previous cached result of `(1, 2)` was lost
```

你也可以使用默认导出：

```js
import memoizeOne from 'memoize-one';
```

## 安装

```bash
npm install memoize-one
```

## 支持的环境

- `memoize-one@7+` 是一个[纯 ES 模块包](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- **浏览器**：所有支持 ES2022 的浏览器
- **Node.js**：`import` 在所有受支持的版本中均可使用。`require()` 在 Node.js 20.19+ 和 22.12+ 中可用（通过 [`require(esm)`](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require)）
- **编译为 CommonJS 的 TypeScript 项目**：使用 `"module": "nodenext"`（TypeScript 5.8+）或 `"module": "node20"`（TypeScript 5.9+）。使用 `node16` 或 `node18` 时，TypeScript 会对 ES 模块的 `require()` 报错 TS1479。你可以改用动态 `import()`
- **Jest**：需要额外配置（参见[从 v6 升级](#从-v6-升级)）

```js
// ES modules
import { memoizeOne } from 'memoize-one';

// CommonJS (Node.js 20.19+ and 22.12+)
const { memoizeOne } = require('memoize-one');
```

如果你需要支持更旧的环境，请使用 `memoize-one` v6。

## 函数参数相等性判断

默认情况下，我们会应用自己编写的_快速_且_相对朴素_的相等性判断函数（`areInputsEqual`），来确定传入函数的参数是否相等。你可以在这里查看完整代码：[memoize-one.ts](https://github.com/alexreardon/memoize-one/blob/master/src/memoize-one.ts)。

（默认情况下）满足以下条件时，函数参数被视为相等：

1. 参数的数量相同
2. 根据 [`Object.is`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is) 判断，每个新参数都与之前的参数值相同

`Object.is` 与严格相等（`===`）相同，但有两个特殊情况：

- `NaN` 等于 `NaN`
- `+0` 和 `-0` 不相等

这与 React 用于 hook 依赖（如 `useMemo` 中）的比较方式相同。

实际效果如下：

```js
import { memoizeOne } from 'memoize-one';

// add all numbers provided to the function
const add = (...args = []) =>
  args.reduce((current, value) => {
    return current + value;
  }, 0);
const memoizedAdd = memoizeOne(add);
```

> 1. 参数的数量相同

```js
memoizedAdd(1, 2);
// the amount of arguments has changed, so add function is called
memoizedAdd(1, 2, 3);
```

> 2. 根据 `Object.is` 判断，每个新参数都与之前的参数值相同

```js
memoizedAdd(1, 2);
// each argument is the same value as the last argument, so cache is used
memoizedAdd(1, 2);
// second argument has changed, so add function is called again
memoizedAdd(1, 3);
// the first value is not the same value as the previous first value (1 !== 3)
// so add function is called again
memoizedAdd(3, 1);
```

> **【特殊情况】** `NaN` 等于 `NaN`

```js
memoizedAdd(NaN);
// Even though NaN !== NaN, Object.is(NaN, NaN) is true
// so the cache is used
memoizedAdd(NaN);
```

> **【特殊情况】** `+0` 和 `-0` 不相等

```js
memoizedAdd(0);
// Even though 0 === -0, Object.is(0, -0) is false
// so add function is called again
memoizedAdd(-0);
```

## 自定义相等性判断函数

你也可以传入一个自定义函数来检查两组参数是否相等

```js
const memoized = memoizeOne(fn, isEqual);
```

如果参数相等，相等性判断函数应返回 `true`。返回 `true` 时，被包装的函数将不会被调用。

**提示**：自定义相等性判断函数需要比较 `Array`。`newArgs` 数组每次都是一个新的引用，因此简单的 `newArgs === lastArgs` 判断将永远返回 `false`。

如果函数的 `this` 上下文发生变化，相等性判断函数不会被调用（见下文）。

下面的示例使用[来自 es-toolkit 的 `isEqual`](https://es-toolkit.dev/reference/predicate/isEqual.html) 作为深度相等判断

> 来自 `es-toolkit` 的 `isEqual` 能正确处理两个数组的深度比较

```js
import { memoizeOne } from 'memoize-one';
import { isEqual as isDeepEqual } from 'es-toolkit';

const identity = (x) => x;

const shallowMemoized = memoizeOne(identity);
const deepMemoized = memoizeOne(identity, isDeepEqual);

const result1 = shallowMemoized({ foo: 'bar' });
const result2 = shallowMemoized({ foo: 'bar' });

result1 === result2; // false - different object reference

const result3 = deepMemoized({ foo: 'bar' });
const result4 = deepMemoized({ foo: 'bar' });

result3 === result4; // true - arguments are deep equal
```

你可以基于默认的相等性判断 `areInputsEqual` 进行扩展。例如，忽略最后一个参数：

```js
import { memoizeOne, areInputsEqual } from 'memoize-one';

const memoized = memoizeOne(format, (newArgs, lastArgs) =>
  areInputsEqual(newArgs.slice(0, -1), lastArgs.slice(0, -1)),
);
```

相等性判断函数需要符合 `EqualityFn` `type`：

```ts
// TFunc is the function being memoized
type EqualityFn<TFunc extends (...args: any[]) => any = (...args: any[]) => any> = (
  newArgs: Parameters<TFunc>,
  lastArgs: Parameters<TFunc>,
) => boolean;

// You can import this type
import type { EqualityFn } from 'memoize-one';
```

不提供类型参数时，`EqualityFn` 接受任意函数的参数。你可以用它编写一个可复用的相等性判断函数：

```ts
import { memoizeOne, areInputsEqual, type EqualityFn } from 'memoize-one';

const ignoreLastArg: EqualityFn = (newArgs, lastArgs) =>
  areInputsEqual(newArgs.slice(0, -1), lastArgs.slice(0, -1));

const memoizedFormat = memoizeOne(format, ignoreLastArg);
const memoizedParse = memoizeOne(parse, ignoreLastArg);
```

`EqualityFn` 类型让你能够创建类型极其安全的相等性判断函数。我们也欢迎你提供类型安全性较低的自定义相等性判断函数。

下面是一些相等性判断函数示例，按类型安全性从最高到最低排序：

<details>
  <summary>相等性判断函数类型示例</summary>
  <p>

```ts
// the function we are going to memoize
function add(first: number, second: number): number {
  return first + second;
}

// Some options for our equality function
// ↑ stronger types
// ↓ weaker types

// ✅ exact parameters of `add`
{
  const isEqual = function (first: Parameters<typeof add>, second: Parameters<typeof add>) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ tuple of the correct types
{
  const isEqual = function (first: [number, number], second: [number, number]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ❌ tuple of incorrect types
{
  const isEqual = function (first: [number, string], second: [number, number]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().not.toExtend<EqualityFn<typeof add>>();
}

// ✅ array of the correct types
{
  const isEqual = function (first: number[], second: number[]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ❌ array of incorrect types
{
  const isEqual = function (first: string[], second: number[]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().not.toExtend<EqualityFn<typeof add>>();
}

// ✅ tuple of 'unknown'
{
  const isEqual = function (first: [unknown, unknown], second: [unknown, unknown]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ❌ tuple of 'unknown' of incorrect length
{
  const isEqual = function (first: [unknown, unknown, unknown], second: [unknown, unknown]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().not.toExtend<EqualityFn<typeof add>>();
}

// ✅ array of 'unknown'
{
  const isEqual = function (first: unknown[], second: unknown[]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ spread of 'unknown'
{
  const isEqual = function (...first: unknown[]) {
    return !!first;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ tuple of 'any'
{
  const isEqual = function (first: [any, any], second: [any, any]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ❌ tuple of 'any' or incorrect size
{
  const isEqual = function (first: [any, any, any], second: [any, any]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().not.toExtend<EqualityFn<typeof add>>();
}

// ✅ array of 'any'
{
  const isEqual = function (first: any[], second: any[]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ two arguments of type any
{
  const isEqual = function (first: any, second: any) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ a single argument of type any
{
  const isEqual = function (first: any) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}

// ✅ spread of any type
{
  const isEqual = function (...first: any[]) {
    return true;
  };
  expectTypeOf<typeof isEqual>().toExtend<EqualityFn<typeof add>>();
}
```

  </p>
</details>

## `this`

### `memoize-one` 正确遵循 `this` 控制

本库特别注意维护 `this` 上下文，并允许对其进行控制——**无论**是被记忆化的原始函数，还是返回的记忆化函数。原始函数和记忆化函数的 `this` 上下文都遵循[所有 `this` 控制技术](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch2.md)：

- new 绑定（`new`）
- 显式绑定（`call`、`apply`、`bind`）；
- 隐式绑定（调用位置：`obj.foo()`）；
- 默认绑定（`window`，或严格模式下的 `undefined`）；
- 箭头函数绑定（绑定到词法作用域的 `this`）
- 忽略的 this（显式绑定时传入 `null` 作为 `this`）

### `this` 的变化被视为参数变化

即使参数保持不变，函数运行上下文（`this`）的变化也可能导致函数返回不同的值：

```js
function getA() {
  return this.a;
}

const temp1 = {
  a: 20,
};
const temp2 = {
  a: 30,
};

getA.call(temp1); // 20
getA.call(temp2); // 30
```

因此，为了防止出现意外结果，`memoize-one` 会将记忆化函数当前的执行上下文（`this`）纳入考量。如果 `this` 与上次调用不同（根据 `Object.is` 判断），则视为参数发生了变化。[进一步讨论](https://github.com/alexreardon/memoize-one/issues/3)。

一般来说，如果你没有通过[显式绑定](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch2.md#explicit-binding)或[隐式绑定](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch2.md#implicit-binding)来控制要记忆化的函数的 `this` 上下文，这不会对你产生任何影响。`memoize-One` 会检测你是否在操作 `this`，并随之将 `this` 上下文视为一个参数。如果 `this` 发生变化，即使参数没有变化，它也会重新执行原始函数。

## 清除记忆化缓存

记忆化函数上会添加一个 `.clear()` 属性，让你可以清除它的记忆化缓存。

在以下场景中这很有用：

- 释放内存
- 允许在不改变参数的情况下再次调用结果函数

```ts
import { memoizeOne } from 'memoize-one';

function add(a: number, b: number): number {
  return a + b;
}

const memoizedAdd = memoizeOne(add);

// first call - not memoized
const first = memoizedAdd(1, 2);

// second call - cache hit (result function not called)
const second = memoizedAdd(1, 2);

// 👋 clearing memoization cache
memoizedAdd.clear();

// third call - not memoized (cache was cleared)
const third = memoizedAdd(1, 2);
```

## 当结果函数 `throw` 时

> 结果函数抛出异常时不进行缓存

如果你的结果函数 `throw`（抛出异常），记忆化函数也会抛出异常。这次抛出不会破坏记忆化函数现有的参数缓存。这意味着记忆化函数会表现得好像从未以导致它 `throw` 的参数被调用过一样。

```js
const canThrow = (name: string) => {
  console.log('called');
  if (name === 'throw') {
    throw new Error(name);
  }
  return { name };
};

const memoized = memoizeOne(canThrow);

const value1 = memoized('Alex');
// result function called: console.log => 'called'

const value2 = memoized('Alex');
// result function not called (cache hit)

console.log(value1 === value2);
// console.log => true

try {
  memoized('throw');
  // console.log => 'called'
} catch (e) {
  firstError = e;
}

try {
  memoized('throw');
  // console.log => 'called'
  // the result function was called again even though it was called twice
  // with the 'throw' string
} catch (e) {
  secondError = e;
}

console.log(firstError !== secondError);
// console.log => true

const value3 = memoized('Alex');
// result function not called as the original memoization cache has not been busted

console.log(value1 === value3);
// console.log => true
```

## 函数属性

用 `memoize-one` 记忆化后的函数不会保留原函数对象上的任何属性。

> 该行为在 TypeScript 类型中得到了正确反映

```ts
import { memoizeOne } from 'memoize-one';

function add(a, b) {
  return a + b;
}
add.hello = 'hi';

console.log(typeof add.hello); // string

const memoized = memoizeOne(add);

// hello property on the `add` was not preserved
console.log(typeof memoized.hello); // undefined
```

> 如果你强烈认为 `memoize-one` _应该_保留函数属性，请提出 issue。做出这一决定是为了让 `memoize-one` 尽可能保持轻量。

函数的 `.length` 属性不会保留在记忆化函数上

```ts
import { memoizeOne } from 'memoize-one';

function add(a, b) {
  return a + b;
}

console.log(add.length); // 2

const memoized = memoizeOne(add);

console.log(memoized.length); // 0
```

如果需要，你可以自己设置 `.length` 属性：

```ts
const memoized = memoizeOne(add);
Object.defineProperty(memoized, 'length', { value: add.length });

console.log(memoized.length); // 2
```

[→ 讨论](https://github.com/alexreardon/memoize-one/issues/38)。

## 记忆化函数的 `type`

`memoize-one` 返回的结果函数与你传入的被记忆化函数具有_几乎_相同的 `type`

```ts
declare type MemoizedFn<TFunc extends (this: any, ...args: any[]) => any> = {
  clear: () => void;
  (this: ThisParameterType<TFunc>, ...args: Parameters<TFunc>): ReturnType<TFunc>;
};
```

- 与被记忆化函数相同的 `this` 类型、参数和返回类型
- 新增一个 `.clear()` 函数属性
- `TFunc` 上的其他函数对象属性不会被继承

由于调用签名是从 `Parameters` 和 `ReturnType` 重建的，部分签名会被简化：

- 重载函数只保留最后一个重载
- 泛型类型参数会变成 `unknown`。例如，`<T>(value: T) => T` 会变成 `(value: unknown) => unknown`
- 类型谓词（`value is string`）和断言签名（`asserts value is string`）不再具有类型收窄能力

如果你愿意，也可以直接使用 `memoize-one` 提供的 `MemoizedFn` 泛型：

```ts
import { memoizeOne, type MemoizedFn } from 'memoize-one';
import { isEqual as isDeepEqual } from 'es-toolkit';
import { expectTypeOf } from 'expect-type';

// Takes any function: TFunc, and returns a Memoized<TFunc>
function withDeepEqual<TFunc extends (...args: any[]) => any>(fn: TFunc): MemoizedFn<TFunc> {
  return memoizeOne(fn, isDeepEqual);
}

function add(first: number, second: number): number {
  return first + second;
}

const memoized = withDeepEqual(add);

expectTypeOf<typeof memoized>().toEqualTypeOf<MemoizedFn<typeof add>>();
```

在这个特定示例中，该类型也能被正确推断出来

```ts
import { memoizeOne, type MemoizedFn } from 'memoize-one';
import { isEqual as isDeepEqual } from 'es-toolkit';
import { expectTypeOf } from 'expect-type';

// return type of MemoizedFn<TFunc> is inferred
function withDeepEqual<TFunc extends (...args: any[]) => any>(fn: TFunc) {
  return memoizeOne(fn, isDeepEqual);
}

function add(first: number, second: number): number {
  return first + second;
}

const memoized = withDeepEqual(add);

// type test still passes
expectTypeOf<typeof memoized>().toEqualTypeOf<MemoizedFn<typeof add>>();
```

## 性能 🚀

### 体积极小

`memoize-one` 非常轻量，压缩（minify）后仅 `400 B`，brotli 压缩后仅 `226 B`。

### 速度极快

在记忆最近一次调用这一能力上，`memoize-one` 的表现与其他流行的记忆化库一样快。

这些对比并不详尽，主要目的是展示 `memoize-one` 能够非常快速地记住最近一次调用。每次运行之间存在波动。基准测试未考虑功能集、库体积、解析时间等方面的差异。

<details>
  <summary>展开查看结果</summary>
  <p>

node 版本 `24.22.3`

你可以在仓库中运行 `npm run bench:library-comparison` 来执行此测试

**无参数**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | micro-memoize | 141,030,495 |
| 2 | memoize-one | 106,945,637 |
| 3 | memoizee | 41,745,115 |
| 4 | lodash memoize（JSON.stringify 键解析器） | 10,825,368 |
| 5 | memoize（JSON.stringify 缓存键） | 10,210,920 |
| 6 | fast-memoize | 5,026,269 |
| 7 | 不做记忆化 | 500 |

**单个原始类型参数**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | fast-memoize | 74,219,713 |
| 2 | micro-memoize | 68,119,837 |
| 3 | memoize-one | 66,542,477 |
| 4 | memoizee | 38,166,401 |
| 5 | lodash memoize（JSON.stringify 键解析器） | 9,530,612 |
| 6 | memoize（JSON.stringify 缓存键） | 8,665,297 |
| 7 | 不做记忆化 | 500 |

**单个复杂参数**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | micro-memoize | 67,250,155 |
| 2 | memoize-one | 66,619,381 |
| 3 | memoizee | 29,420,344 |
| 4 | lodash memoize（JSON.stringify 键解析器） | 6,159,758 |
| 5 | memoize（JSON.stringify 缓存键） | 5,493,077 |
| 6 | fast-memoize | 4,032,231 |
| 7 | 不做记忆化 | 500 |

**多个原始类型参数**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | micro-memoize | 43,955,216 |
| 2 | memoize-one | 41,135,924 |
| 3 | memoizee | 17,383,751 |
| 4 | lodash memoize（JSON.stringify 键解析器） | 6,815,389 |
| 5 | memoize（JSON.stringify 缓存键） | 6,008,881 |
| 6 | fast-memoize | 3,560,268 |
| 7 | 不做记忆化 | 500 |

**多个复杂参数**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | micro-memoize | 44,009,357 |
| 2 | memoize-one | 41,421,767 |
| 3 | memoizee | 13,019,308 |
| 4 | lodash memoize（JSON.stringify 键解析器） | 3,802,209 |
| 5 | memoize（JSON.stringify 缓存键） | 3,558,650 |
| 6 | fast-memoize | 2,399,614 |
| 7 | 不做记忆化 | 500 |

**多个复杂参数（展开传参）**

| 排名 | 库 | 每秒操作数 |
| ---- | --- | ---------- |
| 1 | micro-memoize | 44,077,011 |
| 2 | memoize-one | 41,380,234 |
| 3 | memoizee | 31,624,028 |
| 4 | lodash memoize（JSON.stringify 键解析器） | 3,795,985 |
| 5 | memoize（JSON.stringify 缓存键） | 3,578,317 |
| 6 | fast-memoize | 2,397,002 |
| 7 | 不做记忆化 | 500 |

  </p>
</details>

## 从 v6 升级

<details>
  <summary>展开查看升级说明</summary>
  <p>

1. **参数使用 `Object.is` 进行比较。** `NaN` 仍等于 `NaN`。唯一的变化是 `+0` 和 `-0` 现在被视为不同的参数，因此先调用 `memoized(0)` 再调用 `memoized(-0)` 会再次调用你的函数。`this` 上下文也使用 `Object.is` 进行比较。
2. **仅 ES 模块。** CommonJS 和 UMD 构建已被移除。在 Node.js 20.19+ 和 22.12+ 上，CommonJS 用户仍可以 `require()` 该包，但 `require()` 现在返回的是模块，而不是函数本身。请使用 `const { memoizeOne } = require('memoize-one')`。编译为 CommonJS 的 TypeScript 项目需要 `"module": "nodenext"`（TypeScript 5.8+）或 `"node20"`（TypeScript 5.9+）。如果你之前通过 CDN 使用 UMD 构建，请改为加载模块：`<script type="module">import { memoizeOne } from 'https://cdn.jsdelivr.net/npm/memoize-one@7/+esm';</script>`
3. **Jest 需要额外配置。** Jest 使用自己的模块加载器，而非 Node 的 `require(esm)`。因此以 CommonJS 运行的测试会失败并报错 "Must use import to load ES Module"。任选一种修复方式：

   - **Node.js 24.9+**：带上 `NODE_OPTIONS=--experimental-vm-modules` 运行 Jest。Node.js 会打印一条 `ExperimentalWarning`。
   - **任意 Node.js 版本**：让 Babel 将 `memoize-one` 转换为 CommonJS。你需要下面的两个文件。请使用 `babel.config.js` 文件，因为 `.babelrc` 文件不会作用于 `node_modules`。如果你使用其他转换器（如 `ts-jest` 或 `@swc/jest`），它也必须能转换这个 `.js` 文件。使用 pnpm 时，相关配置模式请参见 [Jest 文档](https://jestjs.io/docs/configuration#transformignorepatterns-arraystring)。

   ```js
   // jest.config.js
   module.exports = {
     transformIgnorePatterns: ['/node_modules/(?!memoize-one/)'],
   };
   ```

   ```js
   // babel.config.js
   module.exports = {
     presets: [['@babel/preset-env', { targets: { node: 'current' } }]],
   };
   ```

4. **只能导入包入口。** `exports` 映射阻止了诸如 `memoize-one/dist/memoize-one.esm.js` 的深层导入。请改为从 `memoize-one` 导入。
5. **不再支持 Internet Explorer 11。** 构建目标现为 ES2022（参见[支持的环境](#支持的环境)）。
6. **不再包含 Flow 类型。** Flow 类型定义已不再随包提供。
7. **`EqualityFn<any>` 的类型更严格。** 如果你之前将相等性判断函数标注为 `EqualityFn<any>`，记忆化函数过去会被视为 `any`。现在它会保留你传入函数的类型，因此 TypeScript 可能会报出之前被隐藏的错误。
8. **新增：导出 `areInputsEqual`**，因此你可以基于默认的相等性判断进行扩展（参见[自定义相等性判断函数](#自定义相等性判断函数)）。
9. **新增：`memoizeOne` 也是命名导出。** 默认导出仍然有效，因此你无需修改导入方式。本 README 中的示例使用命名导出：`import { memoizeOne } from 'memoize-one'`。

  </p>
</details>

## 代码健康度 👍

- 已用所有内置 [JavaScript 类型](https://github.com/getify/You-Dont-Know-JS/blob/1st-ed/types%20%26%20grammar/ch1.md)进行测试
- 使用 `Typescript` 编写
- 为 `Typescript` 提供正确的类型，并通过 [`publint`](https://publint.dev) 和 [`arethetypeswrong`](https://arethetypeswrong.github.io) 检查
- 仅 ES 模块
- 零依赖
