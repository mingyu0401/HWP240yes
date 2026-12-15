# HWP240yes

荣耀平板 **HES-W00（MagicOS 11）** 的临时 Root 工具。Root 仅本次开机有效，重启后需重新执行。

交流群：**923820659**（内有最新文件）

## 下载

到 [Releases](https://github.com/mingyu0401/HWP240yes/releases) 下载最新 APK。

## 适配版本

| 系统版本 | 可选提权方法 |
| --- | --- |
| MagicOS 11.0.0.112 | 99491 |
| MagicOS 11.0.0.117 | 99491 |
| MagicOS 11.0.0.125（最新） | 99233 / 99235 / 99490 / 99491 |

默认 99233。使用 99491 时蓝牙可能短暂掉线，重启后恢复。

## 使用前提

- 安装 [Shizuku](https://shizuku.rikka.app/download/) 并授权本应用（通过无线调试启动服务）
- 安装 KernelSU 管理器：官方版 / KernelSU-Next / SukiSU Nova 任选其一

## 致谢

- **@hawyn** — 99491 提权链与 kit 组件（exp / su / ko_patch）的本源
- **@青木信史（HyperBreak）** — 99491 profile 数据与方法论
- **feiguang-ai** — fgroot 符号抽取工具，各内核符号表由此而来
- **99491 相关研究人员** — 漏洞的发现与公开
- **[KernelSU](https://github.com/tiann/KernelSU)** / **[Shizuku](https://github.com/RikkaApps/Shizuku)** / **[Stellar](https://github.com/roro2239/Stellar)** — 内核模块、shell 通道与开机自启

## 声明

- 本人兴趣之作，仅适配 Win Pad（HES-W00），其他机型请自行寻找相关软件。
- 不改写分区、不解锁 Bootloader。
- 催更不理。

仅供自有设备研究与学习使用，请遵守当地法律法规。
