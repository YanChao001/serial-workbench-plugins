# Serial Workbench 插件市场

[Serial Workbench](https://github.com/YanChao001/serial-workbench) 的独立 Node 插件市场基础仓库，采用 [Apache-2.0](./LICENSE)，归属见 [NOTICE](./NOTICE)。

当前提供 v1 签名目录工具，支持从固定目录身份和公钥验证索引、按名称和标签检索，并按宿主协议及 Node 运行时筛选版本。宿主已有 HTTPS 市场查询、桌面与 CLI 安装和取消，以及离线发行候选整理。正式发行仍需确定公共目录身份、发行端点和适用平台验收。 [宿主集成与候选整理](https://github.com/YanChao001/serial-workbench/blob/main/docs/development.md#宿主市场来源) · [目录格式和用法](./docs/catalog.md)

## 维护

使用 [package.json](./package.json) 指定的 Node，在市场仓库根目录运行 `npm test`。在宿主检出中，先进入 `marketplace/`。

[签名目录](./docs/catalog.md) · [安全与漏洞报告](./docs/security.md) · [贡献流程](./CONTRIBUTING.md) · [智能体入口](./AGENTS.md)
