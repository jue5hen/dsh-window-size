# Changelog

## 1.3.0 — 2026-12-27

适配 DeepSeek Harness 0.4.0-rc.1（兼容范围覆盖 0.3.0-rc.2 起的整个 0.3 / 0.4 系列）。

- `engines.dsh` 从 `^0.3.0-rc.2` 改为 `>=0.3.0-rc.2 <0.5.0-0`：接受 0.3.0-rc.2 ~ 0.3.x 与 0.4.0 全部预发布/正式版（含当前 latest 0.3.0-rc.5 与 next 0.4.0-rc.1）；0.2.x 与 0.5.0 起的预发布仍被拒绝。上界用 `<0.5.0-0` 而不是 `<0.5.0`，因为宿主按 `includePrerelease` 匹配，`<0.5.0` 会连 0.5.0-alpha/rc 一起放行。
- 运行时代码与 1.1.0 / 1.2.0 完全一致，零改动。已按 0.4.0-rc.1 随附升级指南逐条核对 0.3.0-rc.2 → 0.3.0-rc.3 → 0.3.0-rc.4 → 0.4.0-alpha.1 → alpha.2 → alpha.3 的全部 57 项变更：插件用到的接口无一被破坏。
  - `webserver/index-inject` 事件与 `{ kind: "script", placement: "body", text }` 注入行原样保留。0.4 桌面壳改为启动时一次性收集注入表（`collectIndexInjections`）、页面引导器异步执行注入行；插件「订阅事件、往表里推一行」的写法对服务端渲染与桌面异步执行两种机制都兼容，无需改动。
  - 桌面桥 `dshDesktop.protocolVersion` 仍为 `1`；壳仍以 1280×820 创建窗口、最小 520×600（Electron 44.11.5），`resizeTo`/`moveTo` 序列、边框兜底与托盘关闭行为不变（0.3.0-rc.2 与 0.4.0-rc.1 的 main/preload 逐行比对确认）。
  - Client 侧 `window.__ModuleLoader__.load` 惰性 CJS 工厂、`inject: ["slots", "locale"]`、`ctx.locale.register/bind`、`settings.section`（id/order/label/locale）契约不变；设置页仍同时出现在「设置」与「插件 → 配置」。
  - Cordis 0.4 的服务键 `:` 迁移、`ctx.on()` 布尔第三参移除、`std:timer` 迁移均不影响本插件（未使用关联服务键、未传布尔第三参、只用浏览器原生定时器）。
  - 面板使用的 9 个 `--dsw-alias-*` 主题变量在 0.4.0-rc.1 与 0.3.0-rc.5 的 design-platform.css 中全部存在；Loader 入口校验规则不变。
- 真机实测（Windows 11 + DSH 0.4.0-rc.1 + Electron 44.11.5）：见 README 兼容性表。
- README 中英双语重写版本矩阵：明确「不想升级 DSH 的用户该用哪个插件版本」（0.2.x → 1.1.0；0.3.0-rc.2 ~ 0.3.x → 1.2.0 或 1.3.0；0.4.x → 1.3.0）。

## 1.2.0 — 2026-12-14

适配 DeepSeek Harness 0.3.0-rc.2。

- `engines.dsh` 从 `^0.2.1-rc.5` 改为 `^0.3.0-rc.2`：0.2.x 宿主将拒绝安装本版本（旧版 1.1.0 仍适用于 0.2.x），0.3.0-rc.2 起的宿主可正常安装。
- 按 0.3.0 系列官方升级指南逐项核对插件用到的全部接口，均保持兼容，运行时代码无需改动：
  - `webserver/index-inject` 事件与 `{ kind: "script", placement: "body", text }` 注入行在 0.3.0-rc.2 中原样保留（新增的 `peer` 参数不影响现有订阅）；
  - 桌面桥 `dshDesktop.protocolVersion` 仍为 `1`；壳仍以 1280×820 创建窗口（Electron ^44.11.5，同主版本），`resizeTo`/`moveTo` 序列与边框兜底逻辑继续适用；
  - Client 侧 `window.__ModuleLoader__.load` 惰性 CJS 工厂、`inject: ["slots", "locale"]`、`ctx.locale.register/bind`、`settings.section`（id/order/label/locale）契约不变；0.3.0 中设置页会同时出现在「设置」与「插件」页，插件无需改动；
  - React 19：本插件从宿主模块表取 React（不内嵌副本），且未使用 React 19 移除的 API（`defaultProps`/`propTypes`/string refs/`findDOMNode` 等），面板代码直接兼容；
  - Cordis Loader 入口校验：`cordis.patch.yml` 仅含 `id`/`name` 字符串字段，满足新校验规则；
  - 面板使用的 9 个 `--dsw-alias-*` 主题变量在 0.3.0-rc.2 的 ui-primitives 中全部存在。
- README 中英双语同步更新版本要求、安装示例与兼容性说明。

## 1.1.0 — 2026-11-05

新增启动模式与位置记忆。

- 启动尺寸支持两种模式：**固定大小**（每次启动使用保存的尺寸，默认）和**记忆模式**（沿用上次关闭时的内容区大小，手动缩放后自动记录）。
- 新增「记住关闭时窗口位置」开关：开启后下次启动回到上次位置，关闭时仍在屏幕正中启动；位置越界（分辨率变化、副屏拔掉）会自动回到居中。
- 设置页按「当前窗口 / 下次启动 / 启动位置」「启动方式」「分辨率」分段重排，固定模式与记忆模式各自展示对应的操作区。
- 存储仍在 `dsh-window-size:v2`，新增 `mode` / `last` / `rememberPosition` / `position` 可选字段；旧记录与 `v1` 键继续读取，旧版会忽略未知字段。
- 修正应用窗口尺寸时多减/少减边框的问题：`resizeTo` 接收内容区尺寸，窗口位置按内容区坐标保存与恢复。
- Host 注入的引导脚本改为同时负责启动应用与运行期记录：窗口隐藏、失焦、页面卸载时保存，最多两次位置/尺寸校正，用户操作后立即停止校正。

## 1.0.2 — 2026-11-02

发布方式从 GitHub 源码迁移到 npm：`dsh-window-size` 现在按 registry 包名安装，插件管理器与插件市场直接取预构建产物，不再需要克隆仓库。

- `package.json` 补齐发布元数据：`engines.dsh`（`^0.2.1-rc.5`，宿主在 pnpm 之前校验）、`publishConfig.access`、`exports["./cordis.patch.yml"]`；`files` 补上 `README.en.md` 与 `CHANGELOG.md`，`keywords` 补 `dsh-plugin`。
- 新增 `scripts/validate.mjs`：校验清单、导出、locale 元数据、图标体积与 `npm pack` 的真实文件清单；`prepublishOnly` 会强制执行，打包内容漂移时发布直接失败。
- 新增 `.github/workflows/publish.yml`：推送 `v*` 标签时先校验标签与 `package.json` 版本一致，再带 provenance 发布到 npm。
- README 中英双语安装段改为 npm 优先，源码安装降级为开发小节；补 npm 徽章与发布流程说明。
- 运行时行为与 1.0.1 相同。

## 1.0.1 — 2026-10-30

- 启动尺寸改由 Host 注入的引导脚本在窗口显示前应用，消除“先默认尺寸再跳转”的闪烁。
- 窗口出现后最多做 5 次、间隔 350 ms 的居中校正（±12 px 内即停），修复“先出现在屏幕角落、再跳到中间”的跳变；保存与恢复默认后同样居中。

## 1.0.0 — 2026-10-30

首个公开版本。

- 启动默认尺寸：保存后立即应用，下次启动自动生效（窗口内容区尺寸）。
- 比例预设：4:3 / 16:9 / 16:10 三组，每组一大一小，共 6 个内置尺寸。
- 自定义预设：最多 12 个，可删除，跨重启保留。
- 实时显示当前窗口内容区尺寸；上限于屏幕可用区域减去窗口边框。
- 「恢复默认」只清除启动尺寸，保留自定义预设。
- 存储使用 `dsh-window-size:v2`，自动迁移旧 `v1` 键；窗口隐藏或最小化导致边框测量异常时自动回退。
- 纯 Client 插件：Host 半边为空 `apply()`，不写文件、不联网、不改 DSH 安装目录。
- 仅桌面版生效；浏览器中面板只读并提示该功能需要桌面应用。
