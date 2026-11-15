# JS：let / const / var 的区别

```js
var x = 1;        // 函数作用域，会提升，老代码用
let y = 2;        // 块级作用域，可改
const z = 3;      // 块级作用域，不可改（但对象内容可改）

const obj = { a: 1 };
obj.a = 2;        // 可以，改的是内容不是引用
// obj = {};      // 报错，不能重新赋值
```

- 新代码默认 `const`，需要改再用 `let`，`var` 别在新代码里出现。
- `let`/`const` 有暂时性死区：声明之前用会报错，`var` 只会是 undefined。
