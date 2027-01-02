# dsh-window-size

**让 DeepSeek Harness（DSH）桌面版记住你的窗口大小和位置：每次启动，直接就是你调好的样子。**

[English](README.en.md) · [更新日志](CHANGELOG.md) · [npm](https://www.npmjs.com/package/dsh-window-size)

[![npm](https://img.shields.io/npm/v/dsh-window-size?logo=npm&color=CB3837)](https://www.npmjs.com/package/dsh-window-size)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![validate](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml)
![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.2_%E2%86%92_0.4.x-4B6EF5.svg)

![窗口大小设置面板](docs/screenshot.png?v=1.1.0)

DSH 桌面版每次都以 **1280×820** 居中启动，不记得你调整过的窗口。装上这个插件，在设置页定一次尺寸（或让它记住你上次的调整），以后每次启动自动生效。

## 为什么用它

- **两种启动方式**：固定大小，或记忆模式——自动沿用上次关闭（含关到托盘）时的大小，手动缩放后自动记录。
- **位置也能记住**：可选开关；默认居中，分辨率变化或拔掉副屏导致位置越界时自动回退居中。
- **预设省心**：内置 4:3 / 16:9 / 16:10 共 6 档，自定义预设最多 12 个；超出当前屏幕的预设自动禁用。「保存并应用」立即生效。
- **启动即到位**：尺寸在窗口显示前应用，没有「先默认大小再跳变」；冷启动极早期偶有一帧默认尺寸（壳的行为，见常见问题）。
- **干净轻量**：零第三方依赖，不写文件、不联网、不改 DSH 安装目录，只写自己的一个 localStorage 键；卸载后应用恢复默认行为，无副作用。

## 快速开始

1. 安装（任选其一）：
   - 桌面版 **设置 → 插件** 搜索 `dsh-window-size`；
   - 或在 DSH 会话里执行（省略版本号即装最新版）：

     ```text
     plugin_manager install_bundle dsh-window-size
     ```

   - Web 档案（`dsh web`）可用 CLI：`dsh plugin add dsh-window-size`。插件在 Web 端只读，窗口功能仅桌面版生效。
2. **完全退出并重启 DSH**（包括托盘进程；关到托盘不算重启）。
3. 打开 **设置 → 窗口大小**（也可从 **插件 → 窗口大小 → 配置** 进入）：选固定大小或记忆模式 → **保存并应用**；想记住位置就打开「记住关闭时窗口位置」。

常用尺寸可点 **保存为预设** 留用；**恢复默认** 回到 1280×820 居中，自定义预设保留。

## 版本兼容

插件按 DSH 大版本系列适配，**一个插件版通吃整个系列的小版本与 rc**：DSH 从 0.3 升到 0.4（如最新的 0.4.0-rc.2）无需换插件，1.3.0 直接可用；0.3.x 上已装的 1.2.0 也可以继续用。

| 你的 DSH 桌面版 | 用哪个插件版 | 安装命令 |
| --- | --- | --- |
| 0.4.x（含 alpha / rc） | **1.3.0**（latest） | `plugin_manager install_bundle dsh-window-size` |
| 0.3.x（0.3.0-rc.2 起） | **1.3.0**；已装 1.2.0 可不动 | `plugin_manager install_bundle dsh-window-size@1.2.0` |
| 0.2.x | **1.1.0** | `plugin_manager install_bundle dsh-window-size@1.1.0` |
| 0.1.x / 0.5.0 起（含预发布） | 暂无适配版 | 0.5 适配版将在契约核对后发布；0.1.x 无适配计划 |

- 1.1.0 / 1.2.0 / 1.3.0 **功能完全相同**，只差 `engines.dsh` 声明的兼容范围；留在旧版不缺任何功能。
- 宿主在安装前按 `engines.dsh` 校验，版本不匹配直接拒绝并提示，不会装上跑不起来的插件。
- 1.3.0 声明 `>=0.3.0-rc.2 <0.5.0-0`：已按官方升级指南逐项核对 0.3 → 0.4 的全部接口变更，运行时代码与 1.2.0 完全一致。真机实测：Win11 + DSH 0.4.0-rc.1（2026-12-27）、0.3.0-rc.2（1.2.0，2026-12-15）、0.2.1-rc.5（1.1.0）。macOS / Linux 用同一套 Electron 与 DOM API，理论可用、尚未实测。

## 工作原理

Host 半边（`index.js`）只做一件事：订阅 `webserver/index-inject`，往页面启动注入表推一段内联脚本。脚本在窗口显示前读取 `localStorage['dsh-window-size:v2']`，按 `resizeTo → moveTo → resizeTo` 应用保存的尺寸与位置（`resizeTo` 作用于内容区；三步序列规避 Electron 44 `moveTo` 的夹取与放大问题）；Client 半边（`client.js`）提供设置页与预设。运行期以防抖记录尺寸、在隐藏/失焦/卸载时记录位置，所以关到托盘也能记住；启动校正最多两次，用户一操作立即停止。输入与存储记录都经过校验，损坏数据不会阻断启动；尺寸下限 520×600，上限为当前屏幕可用区减边框（硬顶 10000）。

## 常见问题

**改了尺寸，重启后没变化？** 安装或升级后必须完全退出重启；只把窗口关到托盘不算重启。

**为什么窗口外框比输入值大？** 设置的是内容区尺寸。Windows 上外框约宽 16 px、高 8 px。

**最大能设多大？** 当前屏幕可用区域减去窗口边框，硬上限 10000，超出会被拦截。多显示器按窗口当前所在屏幕计算；存在副屏的位置可能回退居中。

**启动瞬间闪一下默认大小？** 冷启动极早期壳在页面 `load` 时就显示窗口，可能有一帧默认尺寸；彻底消除需改 Electron 壳本身。

**卸载后有残留吗？** 只剩一个会被忽略的 localStorage 键；想彻底清除可在应用数据目录清掉对应站点存储。不影响其他插件。

## 开发

从源码安装（`file:` 是复制不是软链，改完代码需重装并完全重启）：

```text
plugin_manager install_bundle file:/absolute/path/to/dsh-window-size
```

提交前校验（语法 / JSON / 清单 / 图标 / `npm pack` 实际文件清单）：

```bash
npm run validate
```

CI：`validate.yml` 在每次 push / PR 跑同一套检查；`publish.yml` 在 `v*` 标签校验版本一致后带 provenance 发布 npm。版本历史见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

[MIT](LICENSE)
