# LYNX (`dsh-lynx`) 发行仓库

面向 **DeepSeek Harness** 的嵌入式硬件 AI 工作台插件：板卡建档、多文档站点检索、全志一键烧录（OpenixCLI FEL/FES）、人机共享多路并排串口（支持异构双核同时调试）、独立 SSH 终端，以及本地 / WSL / 远程 SDK 开发环境联动。

> 本仓库**只存放编译后的官方发行包**（`dsh-lynx-<version>.tgz`）、安装说明与问题反馈。
> 插件源码位于私有仓库，不对外分发；发行包内不含 `src/` 源码、测试与 sourcemap。

---

## 安装

### 方式一：在 DeepSeek Harness 界面中安装（推荐，无需命令行）

![安装步骤示意：① 点击“添加插件”，② 粘贴 .tgz 下载链接，③ 点击“安装”](docs/images/add-plugin.png)

*操作示意：① 点击右上角 **添加插件**；② 在 **包名或地址** 中粘贴下载链接；③ 点击 **安装**。*

1. 打开 DeepSeek Harness，点击左侧栏的 **插件**。
2. 点击页面右上角的 **添加插件**。
3. 在 **包名或地址** 输入框中粘贴当前版本的 `.tgz` 下载链接：

   ```text
   https://github.com/dshanpi/dsh-lynx-releases/releases/download/v0.1.3/dsh-lynx-0.1.3.tgz
   ```

4. 点击 **安装**，按提示确认并等待安装完成。
5. 安装完成后点击 **立即启用**。如果界面提示需要重启 DeepSeek Harness，请重启；左侧栏出现 **LYNX** 入口后即可使用。

> **提示：**「安装源」只影响按 npm 包名安装；通过 `.tgz` 链接安装时无需更改安装源。如果本机无法访问 GitHub，请先下载 `.tgz` 文件，再在 **添加插件** 中填写该文件的本地绝对路径。

### 方式二：命令行安装

```bash
# Web 版 profile
dsh plugin --profile web add https://github.com/dshanpi/dsh-lynx-releases/releases/download/v0.1.3/dsh-lynx-0.1.3.tgz

# 桌面端 profile
dsh plugin --profile desktop add https://github.com/dshanpi/dsh-lynx-releases/releases/download/v0.1.3/dsh-lynx-0.1.3.tgz

# 若本机未将 dsh 加入全局 PATH，可使用 npx
npx @deepseek-ai/dsh plugin --profile desktop add https://github.com/dshanpi/dsh-lynx-releases/releases/download/v0.1.3/dsh-lynx-0.1.3.tgz
```

### 方式三：下载后通过命令行本地安装

1. 在 [Releases](https://github.com/dshanpi/dsh-lynx-releases/releases) 页面下载 `dsh-lynx-0.1.3.tgz`；
2. 执行：

```bash
dsh plugin --profile desktop add ./dsh-lynx-0.1.3.tgz
```

### 升级

有新版本时，请先在 DeepSeek Harness 的 **插件** 页面卸载旧版本，再按方式一粘贴新版本的 `.tgz` 下载链接安装。

也可以在命令行中把下面命令里的 `<version>` 换成新版本号（例如 `0.1.3`）重新安装：

```bash
dsh plugin --profile desktop add https://github.com/dshanpi/dsh-lynx-releases/releases/download/v<version>/dsh-lynx-<version>.tgz
```

升级只替换插件代码，**不会覆盖** `~/.dsh/lynx/config/` 里的板卡配置、工具链与凭据。

---

## 版本记录

| 版本 | 发布日期 | 说明 |
| --- | --- | --- |
| **0.1.3** | 2026-12-15 | 支持异构多核多路串口（单板最多 4 路同时打开，并排分屏 / 单窗标签一键切换，物理端口冲突防护，AI `lynx_serial_*` 工具按通道 ID/角色名读写与单路关闭，解决 #3）；修复深浅主题切换及 Wallpaper Engine 等半透明深色模式下终端输出区域全白的问题（解决 #2） |
| 0.1.2 | 2026-12-11 | 全志 FEL 原厂驱动检测与一键安装（支持 AI 自动引导与离线导入）、macOS 跨平台原生适配、彻底消除串口后台卡顿与多行突发输出误暂停、实时 `RX / TX` 流量显示、串口锚点选择器、崩溃页一键恢复与本地脱敏诊断日志 |
| 0.1.1 | 2026-12-11 | 串口断开后切入只读历史态（隐藏输入光标、雾灰区分、时间戳断开分隔线）、串口/SSH 工具栏新增「清屏」、重构终端内置 `<kbd>` 快捷键状态底栏，优化发行包脱敏元数据 |
| 0.1.0 | 2026-12-11 | 首个官方发行版：板卡与多文档站管理、全志 FEL/FES 烧录、共享串口、独立 SSH 终端、WSL/远程 SDK 联动 |

每个发行包的 SHA-256 记录在对应 Release 的说明里，可下载后自行校验：

```bash
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\dsh-lynx-0.1.3.tgz
# macOS / Linux
shasum -a 256 dsh-lynx-0.1.3.tgz
```

---

## 系统要求

- **DeepSeek Harness 0.2.x 及以上**（自定义插件 / 插件索引能力）
- Windows 10/11、macOS 或 Linux；串口桥接在 Windows 上依赖系统 PowerShell
- 烧录链路所需工具（OpenixCLI、ADB）由插件在自身工具链目录内自动下载并做 SHA-256 校验，**不写入系统 PATH**

---

## 常见问题

- **安装时看到 `Ignored build scripts: cpu-features, ssh2` 警告**：这是 `pnpm v10` 默认拦截可选原生构建脚本的正常提示；`cpu-features` 只是 `ssh2` 的可选原生加速模块，忽略后纯 JS SSH 功能完全正常，无需额外操作。

---

## 许可

闭源商业软件，包内 `license` 字段为 `UNLICENSED`：

- 允许终端用户在 DeepSeek Harness 中安装并使用 DshanPI 官方发行的**编译包**；
- 禁止再分发、反编译、修改或商业再授权；
- 第三方组件 **xterm.js** 采用 MIT 许可，声明见包内 `vendor/LICENSE`。

© 2026 DshanPI (100ask). All rights reserved.

---

## 问题反馈

请在本仓库 [Issues](https://github.com/dshanpi/dsh-lynx-releases/issues) 提交，并附上：

- DeepSeek Harness 版本与插件版本
- 操作系统版本
- 复现步骤与相关日志（LYNX 面板日志 / 烧录输出）

---

## 相关链接

- 东山Π 官方文档站：<https://dshanpi.100ask.net/>
- 插件使用手册随发行包内的 `README.md` 提供
