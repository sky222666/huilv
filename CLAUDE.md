# 汇率换算

## 项目用途

手机和电脑都能用的汇率换算网页，支持美元、人民币、日元、欧元互换：在任一币种输入金额，其余币种自动换算。

- 汇率自动获取：先用欧洲央行数据（经 Frankfurter），失败时改用 Exchange Rate API，两者都不需要密钥。
- 用户可手动填写银行给的汇率，填写后优先于自动汇率。
- 最近一次获取的汇率和手动汇率保存在浏览器 localStorage（`fx.live`、`fx.manual`），更新失败时继续使用上次的汇率。

## 文件结构

- `index.html`：整个网页，HTML、CSS、JavaScript 都在这一个文件里，没有依赖，也不需要构建。
- `README.md`：仓库说明。
- `CLAUDE.md`：本文件，给以后的会话提供背景。

增加币种：在 `index.html` 的 `CURRENCIES` 列表加一行即可，输入框、汇率显示、手动汇率和请求参数都由它生成。所有汇率以人民币（`HOME`）为基准。

## 发布方式

GitHub Pages 从 `main` 分支发布到 https://sky222666.github.io/huilv/ 。合并到 `main` 就会更新线上网页，所以改动先在新分支上做，通过 PR 合并。
