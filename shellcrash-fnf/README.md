## Foo&Friends. Release

同步第三方客户端上游，发布优化线路修改版，保留各个客户端原功能，无感兼容其他机场。

Modified third-party clients that provide chinese optimized routes, and preserve their original features. Use minimal changes, work seamlessly with other proxy providers.

## ShellCrash

| 系统 / OS | 版本 / Version | 下载 / Downloads |
| --- | --- | --- |
| Linux（x86） | v1.9.4-fnf3 | [x86_64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-amd64.tar.gz) · [x86 32 位](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-386.tar.gz) |
| Linux（ARM） | v1.9.4-fnf3 | [ARM64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-arm64.tar.gz) · [ARMv7](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-armv7.tar.gz) · [ARMv5 / ARMv6](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-armv5.tar.gz) |
| Linux（RISC-V） | v1.9.4-fnf3 | [RISC-V 64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-riscv64.tar.gz) |
| Linux（LoongArch） | v1.9.4-fnf3 | [LoongArch64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-loong64.tar.gz) |
| Linux（MIPS） | v1.9.4-fnf3 | [MIPS32 小端](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-mipsle-softfloat.tar.gz) · [MIPS32 大端](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-linux-mips-softfloat.tar.gz) |
| OpenWrt（x86） | v1.9.4-fnf3 | [x86_64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-amd64.tar.gz) · [x86 32 位](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-386.tar.gz) |
| OpenWrt（ARM） | v1.9.4-fnf3 | [ARM64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-arm64.tar.gz) · [ARMv7](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-armv7.tar.gz) · [ARMv5 / ARMv6](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-armv5.tar.gz) |
| OpenWrt（RISC-V） | v1.9.4-fnf3 | [RISC-V 64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-riscv64.tar.gz) |
| OpenWrt（LoongArch） | v1.9.4-fnf3 | [LoongArch64](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-loong64.tar.gz) |
| OpenWrt（MIPS） | v1.9.4-fnf3 | [MIPS32 小端](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-mipsle-softfloat.tar.gz) · [MIPS32 大端](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/shellcrash-1.9.4-fnf3-openwrt-mips-softfloat.tar.gz) |
| 文件校验 | v1.9.4-fnf3 | [SHA256SUMS](https://github.com/zhxddddd/fnf-releases/releases/download/shellcrash-v1.9.4-fnf3/SHA256SUMS) |

[此应用的全部版本 / All versions](https://github.com/zhxddddd/fnf-releases/blob/main/RELEASES.md#shellcrash)

[原版上游 / Upstream](https://github.com/juewuy/ShellCrash) · [Foo&Friends. 官网 / Foo&Friends. Website](https://www.fnf.xyz/)

使用 systemd 的 Linux 请选择文件名含 `-linux-` 的包。解压后在 `shellcrash-fnf` 目录运行 `sudo sh install.sh`，再运行 `sudo crash-fnf`。在菜单 6 → 2 导入订阅，或运行 `sudo crash-fnf import`。

OpenWrt 路由器请选择文件名含 `-openwrt-` 的包。建议为 `/opt` 预留 80 MiB 持久空间，另留解压空间。小闪存设备可使用 extroot。OpenWrt 24.10 缺少依赖时，先运行 `opkg update && opkg install curl ca-bundle`。

解压后，以 root 进入 `shellcrash-fnf` 目录，运行 `sh install.sh`，再运行 `crash-fnf`。要代理整个局域网，在首次引导中选 1。若提示开启小闪存模式，选 0 以使用已安装的持久目录。

菜单 6 → 2 可导入订阅，也可运行 `crash-fnf import`。procd 管理开机自启，cron 每 6 小时刷新订阅。
