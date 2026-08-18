# open-deepseek-harness

DeepSeek Harness 的 Windows 桌面封装版 —— 天穹安防团队二次开发封装版。

## 二次开发封装版声明

本项目是**天穹安防团队**基于 DeepSeek 官方开源项目 [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（MIT License）进行的**二次开发与 Windows 桌面封装版**。

需要明确的是：

- 本项目**不是 DeepSeek 官方产品**，与 DeepSeek 官方及其团队没有任何隶属或合作关系；
- 官方上游项目及其中文名称、商标等权利归 DeepSeek 所有；
- 本封装版仅供团队内部学习、研究与技术验证使用，不提供任何形式的商业保证或售后服务；
- 安装包为团队自行构建产物，未进行代码签名，Windows SmartScreen 可能提示"未知发布者"，属正常现象，选择"仍要运行"即可；
- 若您需要正式生产环境使用，请直接使用官方上游仓库的 CLI 发行方式。

## 项目介绍

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 是一个基于 vendored Cordis 的插件化 Agent 运行框架，核心理念是"一切皆插件"（everything is a plugin）：会话、系统提示词、工具、Agent 与 Agent 循环等全部以插件形式组合，可通过 cordis 配置灵活编排。上游项目以 CLI 方式发行，运行需要 Node.js 环境。

本封装版在上游 CLI 基础上做了 Windows 桌面化二次开发：用 Electron 桌面壳承载上游 `@deepseek-ai/dsh` 后端，将后端作为子进程随应用自动拉起，实现免 Node.js 环境的一键运行。桌面端对上游运行时做了两处必要的打包适配修复（见下文"与官方 CLI 版的差异"）。

## 封装版功能特性

- **独立桌面窗口**：原生窗口，支持最小化 / 最大化 / 还原 / 关闭；点击关闭按钮时最小化到系统托盘，后端服务在后台继续运行；
- **系统托盘常驻**：托盘菜单提供显示主窗口、主题外观设置、重启后端服务、打开数据目录、退出等入口；
- **单实例运行**：重复启动已运行的实例时，自动激活并前置已有窗口，不会重复拉起后端；
- **任务完成通知**：检测到上游 Web 界面中任务完成状态时，弹出 Windows 系统通知；
- **一键启动**：免安装 Node.js，安装版自动创建桌面与开始菜单快捷方式；另有免安装便携版可直接双击运行；
- **后端自动生命周期管理**：随应用启动自动拉起 dsh 后端子进程，随应用退出自动回收；
- **10 款科技感主题皮肤**：海市蜃楼 Mirage、赛博霓虹 Cyberpunk、磨砂玻璃 Glass、极光之夜 Aurora、矩阵代码 Matrix、合成波 Synthwave、深蓝海洋 Ocean、绯红 Crimson、皇家蓝 Royal、极简黑白 Mono；
- **外观模式**：浅色 / 深色 / 跟随系统三种模式，跟随系统模式实时响应系统主题切换；
- **自定义壁纸**：支持本地图片作为界面壁纸，可调填充方式（拉伸 / 等比 / 覆盖）与透明度；
- **动态背景特效**：极光流光、网格、扫描线、粒子、代码雨五种背景动效，可在设置面板中即时切换，也可关闭以降低占用。

## 快速开始

1. 在右侧 **Releases** 页面下载最新版本的两个资产之一：`DeepSeek-Harness-Setup-*.exe`（安装版）或 `DeepSeek-Harness-Portable-*.exe`（免安装便携版）。安装包超过 GitHub 仓库 100MB 文件限制，故通过 Release 资产分发，不直接入库；
2. 安装版：双击运行安装程序，按向导完成安装，桌面与开始菜单会自动生成 "DeepSeek Harness" 快捷方式；便携版：单文件免安装，直接双击 exe 即可运行；
3. 双击快捷方式启动，首次启动会拉起内置后端服务，稍候即出现主界面；
4. 打开应用后，可通过托盘菜单或主界面右上角入口进入设置面板，切换主题皮肤、外观模式、壁纸与动态背景特效。

## 与官方 CLI 版的差异

桌面封装版对上游运行时做了两处**仅存在于打包部署场景**的适配，不影响上游 CLI 的任何行为：

1. **`--expose-internals` 启动参数**：上游 web profile 会挂载一个 watch-only 的 HMR 插件行，其加载需要访问 Node 内部模块。官方 CLI 通过配套的原生插件提供该能力，但 Electron 内置的 Node 与原生插件 ABI 不兼容，后端会直接崩溃。封装版在拉起后端时补传 `--expose-internals` 参数解决；
2. **目录选择器部署固定**：上游目录选择在 Windows 上默认走原生 Win32 对话框，其对话框 worker 进程在 Electron 的 run-as-node 后端下无法弹出 GUI。封装版随包附带一个 patch overlay 配置，将该交互固定为网页内浏览选择方式。

除此之外，后端启动参数、配置加载逻辑与上游完全一致。

## 版本与构建信息

| 项目 | 信息 |
| --- | --- |
| 封装版本 | 0.1.0-rc.5（构建于 2026-08-18） |
| 上游基准 | deepseek-harness @ `47f9438`（2026-08-13） |
| 桌面框架 | Electron + electron-builder（NSIS 安装包 + Portable 便携包） |
| 后端载体 | Electron run-as-node 内置 Node，`@deepseek-ai/dsh` 闭包随包分发 |
| 数据目录 | `%APPDATA%\DeepSeek Harness`（dsh 数据隔离在其中的 `dsh-home` 子目录） |

## 仓库内容说明

本仓库当前仅托管封装版的发布产物（经 Releases 分发）与说明文档。桌面端二次开发的源代码位于团队本地 deepseek-harness 工作副本的 `apps/desktop` 目录，暂未随本仓库开源；后续整理完善后另行发布。

## 许可证与免责声明

本封装版遵循上游 [MIT License](LICENSE)（Copyright (c) 2026 DeepSeek）。二次开发部分归天穹安防团队所有。

本项目按"现状"提供，不附带任何明示或暗示的担保。使用者应自行评估使用风险，因使用本项目产生的任何直接或间接损失，项目维护者不承担责任。
