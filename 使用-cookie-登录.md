基于 chromium 内核的浏览器：登录 4399, 然后在 [ptlogin.4399.com](https://ptlogin.4399.com) 下打开开发者工具(按 <kbd>F12</kbd> 或 <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>J</kbd>), 在控制台(console)下输入以下代码，cookie 将复制到剪贴板。

```javascript
copy(document.cookie);
```

其他浏览器：在 cookie 中找到并记下 `Pauth` 和 `Pnick`（可选）的值，然后在输入框粘贴以下内容：

```text
Pauth=<EDIT>; Pnick=<EDIT>;
```

> 请确保输入的 cookie 里包含 `Pauth`，`Pnick` 是可选的
