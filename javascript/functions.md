# JS：函数声明和箭头函数

```js
// 函数声明：会提升，定义之前就能调
function add(a, b) { return a + b; }

// 函数表达式
const sub = function (a, b) { return a - b; };

// 箭头函数：简洁，没有自己的 this
const mul = (a, b) => a * b;
const double = (x) => x * 2;
const greet = () => console.log("hi");

// 箭头函数里的 this 是外层的 this，适合回调
setTimeout(() => console.log(this), 100);
```

- 箭头函数没有自己的 `this` 和 `arguments`，方法里需要 `this` 时别用箭头函数。
- 单个参数可以省括号，函数体只有一句返回值可以省大括号和 `return`。
