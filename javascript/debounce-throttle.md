# JS：防抖和节流，一句话分清

```js
// 防抖：等用户停下来再执行（搜索框输入）
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

// 节流：固定间隔执行一次（滚动、resize）
function throttle(fn, delay) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= delay) {
      last = now;
      fn(...args);
    }
  };
}
```

- 防抖：高频触发，只执行最后一次（输入搜索）。
- 节流：高频触发，按固定节奏执行（滚动加载）。
- 两个都返回新函数，记得把返回的函数存下来复用，别每次调用都新建。
