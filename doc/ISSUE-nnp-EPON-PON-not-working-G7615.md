# [nnp][ZX279132 / G7615] 10G-EPON 非对称线路 PON 口无法同步：nnp 缺少 EPON MAC 初始化与中断/状态路径

> 可直接复制到 https://github.com/fxfall/ZWRT/issues 提交。文中 SN / MAC / LOID / 账号均已脱敏。

## 环境

- **机型**：ZTE ZXHN G7615 V1.3（**ZX279132 四核**），BOSA `GN28L95`， calibration `bob_GN28L95_epon.bin`
- **线路**：10G-EPON asymmetric + CTC OAM（`/etc/config/pon` 中 `mode=10gepon_asym`、`operator_id=CTC`、`oam_operator=ctc`）
- **问题分支**：`nnp`（基线 `02d5a7c1`，2026-12-29）
- **对照分支**：`next`（`25.12-SNAPSHOT-261229-0212`，`driver=npu-pon` / `abi_version=2`）
- **关键前提**：**同一台设备、同一根光纤、同一 OLT 口、同一份 `/etc/config/pon`**，刷回 `next` 后 PON 立即 O5 并正常上网；刷 `nnp` 则始终不同步。因此排除光路、OLT 制式与本地配置问题。

## 现象（nnp）

`zte-ponctl status --json` / `10-dmesg-pon.txt` 关键字段：

- `onu_state=EPON_WAIT_LINK`、`ds_synced=0`、`service_ready=0`、`carrier=0`
- `LOS=0`、`OPSD=1`、`PLL=1`、`CDR=1`、`RX=-24.20 dBm`（与 `next` 完全一致）
- `ploam_rx/tx=0`、`sn_burst_tx_cnt=0`、`irq_cnt=0`、MPCP / OAM / OMCI 计数全 `0`
- 内核日志反复 `init mode=10g-epon-asym seq=132-10gepona pll=0xf98bb9f rx=0x706`（另一次 `0x4000706`），均未成帧同步

`RX=-24.20 dBm` 虽偏低但两分支相同，且 `next` 在该功率下稳定 O5，故非光功率问题。

## 逐寄存器对照（nnp 诊断包 vs next 运行时实测）

| 项目 | `next`（正常 O5） | `nnp`（不同步） |
|---|---|---|
| `serdes_00` | `0x2af8c874` | `0x2af8c874` |
| `pll_stat` / `rx_stat` | `0x0f98bb9f` / `0x04000706` | `0x0f98bb9f` / `0x04000706`（或 `0x0706`） |
| `RX power` | `-24.20 dBm` | `-24.20 dBm` |
| `pon_top_18` | `0x00000004` | 未按 EPON 初始化 |
| `pon_top_68` | `0x61a8811a`（低16位 `0x811a`） | `0x61a8015c`（低16位 `0x015c`） |
| `pon_top_6c` | `0x00000bd8` | `0x00025f80` |
| `pon_top_24` | `0x000100c8` | — |
| EMAC `0x180000` | `0x010040cb`（132 专用） | 未写入 |
| `pon_top_44`（中断掩码） | `0xfffffaff` → 使能 `BIT(8) EPON \| BIT(10) XEDMAC` | `0xffffffff`（两个 EPON 中断全掩） |
| `irq_cnt` | `9` | `0` |
| `mpcp_rx_disgate` / `rx_oam_cnt` / `omci_rx_cnt` | `5409` / `1867` / `1867` | `0` / `0` / `0` |

`SerDes` 49-word profile 两分支一致（`132-10gepona` 只是序列名不同，首个字同为 `0x2af8c874`），光层 `PLL/CDR` 锁定也一致；差异全部集中在 **EPON MAC 层**。

## 根因定位（源码对照）

`nnp` 删除了 `next` 的 `target/linux/zte/patches-7.3/420-net-zx279133-pon.patch`（`kmod-zte-npu-pon`），改用 `package/kernel/nnp/src/nnp_pon*.c`，其中 GPON / XG-PON / XGS-PON 路径完整，但 **EPON / 10G-EPON 硬件路径未移植**：

1. **EPON MAC（XEDMAC + EMAC）初始化缺失**  
   `nnp_pon_hw.c` 的 `nnp_pon_hw_apply_mode()` 中 EPON 走 `else` 分支，只清 `NNP_PON_TOP_CLK_GATE24` 的 `BIT(16)|BIT(0)` 和 4 个 NPPT 寄存器。而 `next` 的 `zx279133_pon_epon_hw_init()`（420 补丁 3195–3290 行）对 `10GEPON_ASYM` 写完整 OEM `zte_xeaspon.ko::xemac_init` 序列，含 132 专用 `0x68` 低16位 `0x811a`、`0x6c=0x00000bd8`、`0x180000=0x010040cb`、`0x180004=0x003c0001`、`0x200888=1` 等。上表 `0x68/0x6c` 实测值正好证实未执行。
2. **EPON 中断从未解掩码 / 无 EPON 轮询**  
   `nnp_pon_hw.c` 仅在 1509/1513 行（`nnp_pon_hw_apply_mode`）与 `poll_work` 中解 `BIT(7) XGMAC`、`BIT(0) GPON`；`BIT(8) EPON | BIT(10) XEDMAC` 始终被 `0xffffffff` 掩着，对应 `irq_cnt=0`。
3. **EPON MAC 地址与连接使能缺失**  
   `nnp_pon_hw_apply_credentials()` 对 EPON 直接 `return`，未把 `pon->ndev->dev_addr` 写入 `0x180048/0x1c0080` 等 MAC 寄存器；`nnp` 也未执行 OEM `epon_set_connect()` 的 `0x180004 BIT(0)` / `0x200880` 使能。
4. **EPON 链路状态与统计缺失**  
   `nnp` 的 `onu_state` 只由 ITU-T PLOAM 状态机推进，EPON 无 PLOAM，故永远停在 `EPON_WAIT_LINK`(0)，`ds_synced`/`onu_id`/`service_ready` 无法反映硬件 MPCP 注册；`ZTE_PON_IOC_GET_EPON_INFO` 的 MPCP 计数全 0，而用户态 `zte-pond` 的 `sync_kernel_state()` 需要 `onu_state>=5` 才打开 CTC OAM 发现流程。

注：`nnp` 用户态 `epon_oam.c` 与 `/dev/zte-pon` 的 EPON OAM 收发通道已具备（与 `next` 共用），硬件 MPCP 发现/注册由 XEDMAC/EMAC 完成，因此补齐上述内核路径后即可由 `zte-pond` 接续完成 OAM 认证与业务下发。

## 复现步骤

1. 在 ZX279132 + G7615 V1.3 上配置 `/etc/config/pon` 为 `mode=10gepon_asym`、`oam_operator=ctc`，光路接入 10G-EPON OLT。
2. 刷入 `nnp` 分支编译的 `zte_g7615` 固件并启动。
3. 执行 `zte-ponctl status --json` 与 `cat /sys/kernel/debug/zx279133_pon/hw_regs`，可见 `ds_synced=0`、`irq_cnt=0`、`pon_top_68=0x61a8015c`、`pon_top_6c=0x00025f80`。
4. 同一配置回刷 `next`，同一光路几分钟内 `onu_state=O5 / EPON_LINK_UP`、`service_ready=1`、`loid_auth_status=0x01`。

## 建议修复

将 `next` 的 EPON 硬件路径移植到 `nnp_pon_hw.c` / `nnp_pon_uapi.c`：

- 移植 `zx279133_pon_epon_hw_init()` 三种模式（重点 `10GEPON_ASYM` 的 132 分支）；
- `apply_credentials` 补 EPON MAC 地址写入，补 `epon_set_connect()` 使能；
- `pon_top_44` 中断掩码与 `poll_work` 增加 `BIT(8)|BIT(10)`（对称模式 `BIT(9)|BIT(10)`），新增 EPON 轮询读取 `0x180004`/`0x1c0008` LLID mask、`0x200804` 下行同步，推进 `onu_state`/`onu_id` 并通知用户态；
- `GET_INFO` 对 EPON 按 `0x200804`（10G）或光模块 CDR（1G）上报 `ds_synced`，`GET_EPON_INFO` 填 MPCP/FEC 计数。

已准备一份可直接在 `nnp@02d5a7c1` 上 `git apply` 的最小补丁（312 行新增，仅改 `nnp_pon_hw.c` 与 `nnp_pon_uapi.c`），如需要可提供。

## 诊断附件说明

完整诊断包（`01-summary.txt` ~ `11-logread-pon.txt`）可另附，提交前请脱敏 SN、LOID、PPPoE 账号密码及 MAC 后三位。

---

### English summary

On ZX279132 / ZTE G7615 V1.3 with a 10G-EPON asymmetric + CTC OAM line, the `nnp` branch never achieves downstream sync (`ds_synced=0`, `irq_cnt=0`, `onu_state=EPON_WAIT_LINK`) while `next` reaches O5 and works on the exact same fiber, OLT port and `/etc/config/pon`. SerDes profile (`0x2af8c874`), PLL/CDR (`0x0f98bb9f`/`0x04000706`) and RX power (`-24.20 dBm`) are identical; the difference is that `nnp` never programs the EPON XEDMAC/EMAC registers (`pon_top_68` `0x61a8015c` vs `0x61a8811a`, `pon_top_6c` `0x00025f80` vs `0x00000bd8`, `0x180000=0x010040cb` missing), never unmasks `pon_top_44` `BIT(8)|BIT(10)`, and never advances `onu_state` from hardware MPCP LLID state. Porting `zx279133_pon_epon_hw_init()` and the EPON IRQ/poll path from `next` fixes the gap.
