# OnePlus Ace Racing (PGZ110) 内核修改说明

## 基线与组件版本

| 项目 | 版本 / 基线 |
|---|---|
| 内核版本 | `5.10.236-android12-9-o-g38e2c85bc7af` |
| 官方内核基线 | OnePlusOSS `android_kernel_5.10_oneplus_mt6895`（`PGZ110_15.0.0.1600(CN01)`，commit `05dd76e8b`） |
| vendor 驱动源码 | OnePlusOSS `android_vendor_mediatek_kernel_modules_mt6895`（commit `4f849d4`，同步 `PGZ110_15.0.0.1600(CN01)`，已内置在仓库 `vendor/`） |
| Root 方案 | BakaSU（KernelSU 分支）`v4.2.0-rc3-8b98ae91`（`KSU_VERSION=35304`） |
| SUSFS | `v2.4.0` |
| VFS 方案 | **NoMount VFS**（内核内置 `CONFIG_NOMOUNT=y`），替代旧版的 ZeroMount VFS（`v2.0.216-dev`）；内核中不含 ZeroMount 符号 |
| NoMount 版本 | `v2.3.1`（上游 `maxsteeel/nomount`，本地基线 `6849f00`，含元数据加固提交 `ad65f63` 与许可证标识补充提交 `dbd60ea`） |
| KernelPatch / KPM | KernelPatch `0.13.5-2`（`kpimg` 版本 `0xd05`），KPM 触发事件为 `pre-kernel-init` |
| 配套内嵌 KPM | `felis-ghosthook` `0.1.0-swhook`、`felis-hide` `2.2.0-gaps` |

## 修改内容

### 1. VFS 层：由 ZeroMount VFS 切换为内置 NoMount VFS

- 移除/停用 ZeroMount VFS 内核实现，内置 NoMount 内核驱动（`CONFIG_NOMOUNT=y`，自动 `select KEYS`），`CONFIG_ZEROMOUNT` 不存在，内核中无 `zm_` / `zeromount` 符号。
- NoMount 提供基于路径规则的重定向、文件虚拟注入、`whiteout` 隐藏、`opaque` 目录、按 UID 范围生效与 UID 例外、虚拟目录项注入以及 `metamodule` 元模块联动。
- 当前 NoMount 保持虚拟 inode 号、文件内容与 `i_op` / `i_fop` 视图绑定一致，并保留目录遍历时的原生条目抑制与虚拟子项合并。

### 2. NoMount 虚拟节点元数据与 inode 加固

- **原生 EROFS `statx` 元数据对齐**：
  - `stx_attributes` 固定为 `IMMUTABLE`（`0x10`），清除后备 `/data` 文件带来的 `ENCRYPTED`（`0x800`）属性。
  - `stx_attributes_mask` 固定为 `0x203014`，其中 EROFS 文件系统属性过滤部分为 `0x14`（`IMMUTABLE | COMPRESSED`）。
  - `stx_mask` 清除 `ATIME`、`BTIME` 位（呈现为 `0x17df`），与原生 EROFS 文件一致。
  - `ctime` / `mtime` 采用父目录构建时间并清零纳秒，`atime` / `btime` 纳秒清零；普通文件 `st_nlink` 统一为 1。
- **虚拟 inode 号区间收敛**：
  - 非锚点合成 `v_ino` 由原始 32 位哈希改为映射至 `0x10000–0x200FFFF`（65,536 ～ 33,619,711，原生 EROFS inode 量级区间），避开 Kasumi 合成 inode 段 `[0xC0000000, 0xFFFFFF00)`。
  - `statx.stx_ino`、目录项 `d_ino`、`inode->i_ino` 与 inotify `fdinfo` 中的 inode 保持一致。
- 效果：消除虚拟文件在 EROFS `statx` 属性掩码、`IMMUTABLE`、时间戳纳秒、跨进程 EROFS 探测以及 Kasumi 合成 inode / inotify fdinfo 维度上的元数据异常特征；文件重定向内容与挂载规则不受影响。

### 3. Root、SUSFS 与隐藏/SELinux 适配

- 集成 BakaSU `v4.2.0-rc3-8b98ae91` 内核驱动（`drivers/kernelsu` 以实体源码目录纳入仓库），以及 SUSFS `v2.4.0`（`fs/susfs.c`、`include/linux/susfs.h`、`include/linux/susfs_def.h`）。
- VFS / 文件系统相关适配覆盖 `exec`、`namei`、`namespace`、`readdir`、`stat`、`statfs`、`open`、`read_write`、`super`、`xattr`/`fdinfo`、`/proc`（`base`、`fd`、`task_mmu`、`bootconfig`、`proc_namespace`）、`block/ioprio` 等路径与视图控制逻辑。
- `security/selinux/`（`hooks.c`、`avc.c`、`selinuxfs.c`、`ss/services.c`、`status.c`）包含隐藏与 SELinux 状态/策略查询适配；`kernel/reboot.c`、`kernel/sys.c`、`mm/memory.c` 包含对应内核栈兼容处理。
- 内核配置保持 ThinLTO + CFI（`CONFIG_LTO_CLANG_THIN=y`、`CONFIG_CFI_CLANG=y`）、`CONFIG_MODULES=y`、`CONFIG_MODVERSIONS=y`、`CONFIG_KEYS=y`。

### 4. KernelPatch / KPM 内核兼容

- 合入 `scripts/kallsyms.c` 的大写 `G` 前缀符号处理修复与 KernelPatch 符号解析兼容（共约 540 行级别调整），并适配 `scripts/link-vmlinux.sh` 的链接脚本处理。
- 内核支持被 KernelPatch `kpimg`（`d05`）patch，并可正常携带内嵌 KPM（`felis-ghosthook`、`felis-hide`，触发时机均为 `pre-kernel-init`）。

### 5. vendor 驱动源码与外部符号链接整理

- 仓库根目录内置完整的 `vendor/` 源码，包含：
  - `vendor/mediatek/kernel_modules/`：GPU（Mali）、连接与 WLAN（Wi-Fi/BT/FM/GPS 相关目录）、`met_drv_v2`、`met_drv_v3`、UDC 等。
  - `vendor/oplus/`：充电、触控屏、音频、热控、性能、同步、网络、IPC、内存、存储、振动/指纹相关 BSP 目录等。
- 原先 `drivers/kernelsu` 指向外部源码的绝对软链接已展开为仓库内实体目录；BakaSU 的 `uapi` 头文件已内嵌到 `drivers/kernelsu/include/uapi`。
- `vendor/kernel-5.10` 与 `vendor/oplus/kernel-5.10` 原先指向外部内核目录的绝对软链接，已改为指向本仓库根目录的相对软链接；其余源码内相对软链接保持原样（个别上游 vendor 自带的占位软链接如 `gpu_rgx/mt6765` 维持上游状态）。

## 许可证核对说明

- **内核主体**：GPL-2.0（`COPYING` 为 `GPL-2.0 WITH Linux-syscall-note`，`LICENSES/preferred/GPL-2.0` 与例外条款均在）。仓库根 `LICENSE` 为 GPL-2.0 全文，标识正确。
- **NoMount（`fs/nomount/`）**：上游仓库根 `LICENSE` 虽然是 GPLv3，但上游 `README.md` 与 `module.yaml` 明确约定 `kernel` 目录（内核部分）为 **GPL-2.0（GPL-2.0-only）**，GPL-3.0 仅针对非内核部分（管理模块/用户态）。因此内核中放入 `kernel/src` 代码并采用 `MODULE_LICENSE("GPL")`（GPL-2.0）是正确的，与 Linux 内核兼容。已额外在 `nomount.c`、`nomount.h` 补上 `SPDX-License-Identifier: GPL-2.0-only` 头标识。
- **BakaSU 内核驱动（`drivers/kernelsu/`）**：自带 `LICENSE` 为 GPL v2，`MODULE_LICENSE("GPL")`，与内核 GPLv2 一致。
- **SUSFS 内核代码**：内核补丁形式合入，遵循内核 GPL-2.0。
- **vendor 驱动源码**：`MODULE_LICENSE` 统计为 `GPL v2`（399 处）、`GPL`（337 处）、`Dual BSD/GPL`（28 处）、`Dual MIT/GPL`（8 处）、`GPL2`（1 处），均可与 GPLv2 内核共存；另有 3 处 WLAN `gl_init.c` 写有 `MODULE_LICENSE("MTK Propietary")`，但这 3 个文件的文件头均明确声明为 **GPLv2 或 BSD 双许可**，源码再分发符合其头部许可声明。
