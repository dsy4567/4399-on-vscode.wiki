> 远程开发相关注意事项在[这里](远程开发相关)

## 使用远程开发环境时意外关闭编辑器后出现端口占用问题

以下解决方法请任选一种：

- 在游戏开始前修改本地服务器端口
- 杀死占用本地服务器端口（默认为 `44399`）的进程
- 重启远程开发环境

## 在 GitHub Codespaces 上是否可以将本地服务器端口（默认为 44399）的可见性设为公开

不建议设为公开，参见 <https://github.com/dsy4567/4399-on-vscode/wiki/远程开发相关#安全>

## 无法使用 `<公网IP:本地服务器端口>` 访问本地服务器

参见 <https://github.com/dsy4567/4399-on-vscode/wiki/远程开发相关#从外部访问>

## [code-server](https://github.com/coder/code-server) 下游戏无法加载

参见 <https://github.com/dsy4567/4399-on-vscode/wiki/远程开发相关#code-server-的端口转发功能>

## 玩游戏是否会受到防沉迷限制

目前不会受到限制，但 4399 on VSCode 没有明显针对防沉迷的代码。理论上 4399 可以通过在前后端检验用户身份来施加防沉迷限制。

## 4399 on VSCode 是否包含广告

4399 on VSCode 本身不包含广告，但部分游戏包含来自 4399 的激励广告。

## 如何开启自动签到

在设置中启用设置项 “控制是否自动签到”（`4399-on-vscode.automaticCheckIn`）即可。

## 什么是 HTML 代码片段

HTML 代码片段将在游戏启动后被注入，可以优化游戏体验或为 4399 on VSCode 添加新功能。[安装 HTML 代码片段](https://dsy4567.github.io/4ov-scripts/)