# BAIC 1.3.5-beta.2：详细变更说明

本文记录为 `baic_1.3.5-beta.2` 准备的 fork 专属变更，范围是同步上游前领先的五个提交；不把上游数百项独立更新误写成此次 BAIC 改动。

## 版本与发布标识

- 应用/软件包版本：`1.3.5-beta.2`。
- Git tag 与 GitHub 预发布版本名：`baic_1.3.5-beta.2`。
- Windows 软件包：面向 x64 的 `rustyfiles-win-Portable.zip`。
- 工作流会将 ZIP 上传为保留七天的 GitHub Actions artifact，供检查或手动附加到带 `baic_` 前缀的 GitHub 预发布页面。
- 此 fork 的发布工作流不会准备 Winget 清单或提交，不会生成安装程序、ARM64 或 Linux 软件包，也不会生成更新源，或自动公开发布 Release。
- `baic_` 前缀用于 Git tag 和 Release 名称；应用内部的软件包版本仍使用合法的 SemVer：`1.3.5-beta.2`。

## CI/CD 发布工作流

发布流程从多平台自动发布管线收敛为单个 Windows x64 portable 构建任务。

1. 可在 GitHub Actions 中手动运行并输入软件包版本，也可由 `v*` tag 触发（`baic_` Release tag 本身不会触发此工作流）。
2. 安装 Windows MSVC x64 Rust target，并使用已提交的锁文件，以 release 模式构建 `rf-app`、`rf-dialog`、`rf-shellguard`、`rf-elevate` 和 `rf-launcher`。
3. 暂存应用程序及辅助可执行文件、dialog DLL 和许可证，然后用 Velopack 生成 portable ZIP。
4. 校验 ZIP 内含 `rustyfiles.exe`，且该入口确实是项目自己的 launcher，而不是 Velopack stub；随后从暂存目录移除其他生成物。
5. 只将 `rustyfiles-win-Portable.zip` 上传为名为 `rustyfiles-win-x64-portable` 的 Actions artifact，保留七天。

工作流仅有只读仓库内容权限。它不会发布安装程序、更新/增量包、ARM64 或 Linux 构建，不会发起代码签名请求、提交 VirusTotal 扫描或准备 Winget 内容。此次 beta 的 Release 资产是在构建成功后另行附加的。

## 命令行当前目录修复

### 现象与原因

当 Rustyfiles 已经运行时，执行 `rustyfiles.exe .` 可能无法在现有窗口中打开当前目录。常规启动流程会解析相对路径，但更早执行的单实例快速转发只接收盘符绝对路径或 UNC 路径。因此，`.` 和其他相对目录在进入常规路径解析前就被拒绝了。

### 修复内容

- 在早期单实例转发中，使用启动进程自己的当前工作目录解析单个相对目录参数。
- 将解析后的绝对路径发送给正在运行的实例。因此 `.` 指的是命令提示符所在目录，而不是现有 Rustyfiles 窗口当前显示的目录。
- `Photos` 等相对下级路径也按相同规则解析。
- 复用已有路径解析逻辑，并保留早期转发对设备命名空间、命令行选项、shell 位置、文件参数和多参数启动的保护。
- 同步上游后，保留了 Windows 短路径处理：对于包含 `AAAAAA~1` 这类 8.3 短文件名的绝对路径，尽可能转换为长文件名，并沿用上游的有时限等待。解析后的路径在转发前会经过该规范化逻辑。

### 回归覆盖

聚焦测试使用指定的 Windows 工作目录，检查 `.` 和相对下级目录，并覆盖已有的盘符绝对路径、UNC 路径、无效设备路径、选项、shell 名称和多参数行为。修复后的 Windows x64 portable 构建也已实际生成并验证。

## 版本号与应用内更新说明

- workspace 软件包版本及对应的 workspace 锁文件条目从 `1.3.5-beta.1` 更新为 `1.3.5-beta.2`。
- 手动发布工作流的默认版本同步更新为 `1.3.5-beta.2`。
- beta.2 应用内 What's New 页面保留上游 beta 功能摘要，并额外加入一张英文/土耳其文卡片，说明命令行现在可以打开 `.` 或其他相对目录。
- 同步上游时，保留了上游的 What's New 图片支持及 beta.2 完整功能说明；CLI 修复作为额外卡片加入，beta.2 页面只登记一次。

## 同步上游前的本地提交

| 提交 | 内容 |
| --- | --- |
| `7471cb6bc` | 将发布打包限制为 Windows x64 portable；移除自动安装程序、其他架构/平台、签名及发布集成。 |
| `3ca69f546` | 将 portable ZIP 保留为本地构建输出。 |
| `4b89678fc` | 增加手动工作流触发入口和版本输入。 |
| `8171b2435` | 在早期单实例转发前解析相对命令行目录参数。 |
| `1705473e5` | 更新 beta.2 版本号、同步锁文件，并加入应用内发布说明。 |

## 明确的范围边界

这些改动专用于构建和分发 BAIC 标识的 x64 portable ZIP；不会恢复上游的多平台安装包发布流程，也不会让 fork 构建发布其他无关产物。
