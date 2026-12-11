# JS：localStorage 存点东西在浏览器里

```js
// 存（只能存字符串，对象先 stringify）
localStorage.setItem("user", JSON.stringify({ name: "a" }));

// 取
const user = JSON.parse(localStorage.getItem("user") || "{}");

// 删
localStorage.removeItem("user");
localStorage.clear(); // 全清

// 存之前检查容量
try {
  localStorage.setItem("k", "v");
} catch (e) {
  console.log("存满了或被禁用", e);
}
```

- `localStorage` 长期保存，`sessionStorage` 关标签页就清。
- 只能存字符串，对象、数组先 `JSON.stringify`。
- 隐私模式下可能抛错，读写都包 try/catch。
