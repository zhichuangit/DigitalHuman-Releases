# DigitalHuman · 数字人

> 完全跑在本机的数字人桌面助手：C++ 浏览器服务 + React 控制台 + Node 业务中控 + 智能体运行时，默认监听 `127.0.0.1:8787`，核心链路不依赖云端。

## 功能亮点

- **桌面数字人**：支持把数字人形象挂载到 Windows 桌面（Progman / WorkerW 桌面挂载 + WebView2 渲染），也能在浏览器控制台里使用。
- **迷你浮层**：置顶的迷你卡片，固定 9:16 比例，支持拖动、悬停抽屉菜单。
- **控制台**：React 控制台，对话、形象、素材与设置集中管理。
- **本机运行**：业务中控与智能体运行时全部在本机进程内，隐私数据不出本机。
- **多端**：提供 macOS 与 Windows 版本。

## 下载

安装包发布在本仓库的 [Releases](https://github.com/zhichuangit/DigitalHuman-Releases/releases) 页面，按你的操作系统与架构选择对应文件：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS | `DigitalHuman-*-mac.dmg` | 打开后把 DigitalHuman 拖进「应用程序」 |
| Windows x64 | `DigitalHuman-*-win64.zip` | 免安装便携版，解压后双击 `start.bat`，浏览器打开 `http://127.0.0.1:8787` |

- Windows 便携包已自带 Node 运行时，无需另装 Node.js；需要系统已安装 WebView2 Runtime（Windows 10/11 一般自带）。
- Windows 目前仅提供 **x64**；32 位（x86）与 ARM64 暂未提供。

## 说明

- 本仓库仅用于发布项目介绍与官方安装包，**源代码为私有，不对外公开**。
- 安装包版权归作者所有，仅供正常安装使用；未经许可请勿反编译、修改或二次分发。