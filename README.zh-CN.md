# Agent Evidence Kit（Agent 证据集）

[English](README.md) · 简体中文

改了 MCP 配置后服务连不上，或流式回复中途停了？在本机把配置或已捕获的流转成一张证据卡，反馈问题时可以贴出相关字段和事件顺序，命令、凭据和回复原文都留在自己手里。

## 试查一次缺少结束标记的流

下载或克隆源码，在仓库根目录用 Python 3.11 或更高版本运行内置样例。命令行只用 Python 标准库，可以离线运行。

```sh
python -m agent_evidence_kit stream demo --case finish-only --format md --lang zh-CN
```

Markdown 证据卡会标出 `FINISH_WITHOUT_DONE`。卡片里可以看到这三行。

```text
- finish证据: 有（正常/limit/filter见findings）
- DONE证据: 无
- 事件数: 2
```

这份样例记录到了 finish 事件，捕获结束前没有出现 `[DONE]`。退出码 `1` 表示有发现需要复核。要查标记在哪一段消失，可以再抓一份流来对照。

## 检查手头的文件

**比较两份流。** 使用保存的 Chat Completions SSE 文件（`.sse` 或 `.txt`，每份最多 8 MiB）。下面两份样例的 `finish_reason` 都是 `stop`，只有基线样例收到了 `[DONE]`。比较命令发现差异时返回 `1`。

```sh
python -m agent_evidence_kit stream compare --baseline examples/demo-stream-normal.sse --candidate examples/demo-stream-finish-only.sse --format md --lang zh-CN
```

![流结束证据卡，显示捕获到的事件及正常样例对照](docs/screenshots/zh-stream-dark.png)

**检查 MCP 配置。** 支持 JSON 和 TOML，文件最大 256 KiB。这个样例的 `type` 和 `transport` 声明了两种不同的传输方式。卡片用 `server-1` 代称服务，标出 `TRANSPORT_CONFLICT` 并提示要核对哪些声明。检查只在本机读取文件，不执行配置里的命令。

```sh
python -m agent_evidence_kit config --input examples/demo-transport-conflict.toml --format md --lang zh-CN
```

![配置证据卡，显示匿名服务、字段类型和检查结果](docs/screenshots/zh-config-light.png)

把样例路径换成自己的文件即可。检查单份捕获流可用 `stream --input`，输出选项相同。需要结构化结果时用 `--format json`。[样例文件](examples)

## 在网页里预览后分享

激活 Python 3.11 或更高版本的虚拟环境，在仓库根目录运行下面两条命令。安装依赖时可能需要联网，包内已附带构建好的网页界面。

```sh
python -m pip install -e ".[web]"
python -m agent_evidence_kit web
```

浏览器会打开本机工作区（通常为 `http://127.0.0.1:7411`）。可以选样例、粘贴文本或拖入文件。分析在本机完成，无需 API 密钥，也不发送遥测。原文显示在输入框里，解析时会进入临时内存。本机服务只在内存中保留结构化结果。

复制或下载前，先预览 Markdown 或 JSON。服务数量、传输类型和事件顺序也可能透露部署细节。「清空」会提示本机会话结果是否已移除，已经复制到剪贴板或下载的内容会保留。

## 开发与反馈

源码版本 0.2.0 为实验性候选版本。贡献指南涵盖核心与浏览器测试、前端构建和包检查。更新首页图片可运行仓库里的截图脚本。[贡献指南](CONTRIBUTING.md) · [截图脚本](scripts/capture_screenshots.py) · [维护流程](docs/MAINTAINING.md)

公开反馈请使用合成样例，安全漏洞请按安全政策私下报告。[问题跟踪](https://github.com/xiaofeilovecoding/agent-evidence-kit/issues) · [安全政策](SECURITY.md)

© 2026 Agent Diagnostic Card contributors。[MIT 许可](LICENSE) · [前端第三方许可](frontend/public/THIRD_PARTY_LICENSES.txt)
