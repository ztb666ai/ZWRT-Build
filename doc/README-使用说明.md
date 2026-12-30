# ZWRT nnp 分支 PON 修复说明（G7615 / ZX279132）

## 现场真实配置（2026-12-30 16:36 实机只读核对）

上海电信 10G-EPON 非对称，**不是 XG-PON**：

```
/etc/config/pon:  option mode '10gepon_asym'
                  option loid '0094768334'
```

当前运行 `next`（`25.12-SNAPSHOT-261229-0212`，`npu-pon`）在线状态：

- `10gepon -> EPON_LINK_UP (init=1, stage=ready, tx_laser=1)`，`service_ready=1`，`assigned_llid=0x007d`，`auth=authenticated`
- 校准 `bob_GN28L95_epon.bin`（`calib_requested_mode=epon`），SN `ZTEGD4794D04`
- `RX=-24.09 dBm TX=0.98 dBm Bias=13.45 mA`，`LOS=0 OPSD=1 PLL=1 CDR=1 SYNC=1`
- `pon_top_68=0x61a8811a`、`pon_top_6c=0x00000bd8`、`pon_top_44=0xfffffaff`、`irq=3`
- dmesg：`ZTE PON initialized (mode=1, mac_mode=4, seq=zx279132-an1, pll_stat=0xf98bb9f, rx_stat=0x706)`

## 对先前误判的更正

`zte-pon-diag-20261229-233337` 里出现的 `option mode 'xgpon'`、空 LOID、`bob_GN28L95_gpon.bin`、`O3 (Serial_Number)`、`TX=-11.18 dBm Bias=0.00 mA`，来自 12-29 23:32 的一次 XG-PON 试探及其历史诊断包，**不是运营商线路配置**，不能据此判断 10G-EPON 故障。

据此提交的 `patches/0001-fix-nnp-132-xgpon-serdes-profile.patch` 只改 `nnp_132_xgpon_prof` 的两个字，在 `10gepon_asym` 路径上完全不会被使用，**已删除**。

## 真正的故障原因

`zte-pon-diag-20261229-233755`（12-29 23:37，`mode=10gepon_asym`、LOID `0094768334`、校准 `bob_GN28L95_epon.bin`）显示：

- `SYNC=0`、`dn_sync=0x0`、MPCP/OAM/OMCI/irq 全 0，`EPON_WAIT_LINK`
- `RX=-24.20 dBm`（下行光与 `next` 一致），但 `TX=-8.59 dBm Bias=0.00 mA`（发射未打开）
- `pon_top_68=0x61a8015c`、`pon_top_6c=0x00025f80`、`pon_top_44=0xffffffff`（与 `next` 正常值不符）
- SerDes/PLL：`serdes_00=0x2af8c874`、`pll=0xf98bb9f`、`rx=0x706`，与 `next` 一致 → 光路与底层时钟无问题

时间线上，上游 `fxfall/ZWRT@nnp` 直到 `cc38aedb`（2026-12-30 13:16 CST）才原生加入 ZX279132/133 的 10G-EPON（Sym/Asym）与 1G-EPON 支持。上述诊断包来自该提交之前，驱动缺少 EPON MAC 初始化/连接/轮询/中断路径，所以停在 `EPON_WAIT_LINK`。**是 nnp 源码问题，不是现场配置或光路问题。**

## 当前方案

1. 上游 `cc38aedb` 已原生实现 `nnp_pon_epon_hw_init_locked()`（写入 `0x68` 低16位 `0x811a`、`0x6c=0x00000bd8`、`0x180000=0x010040cb`）、`nnp_pon_epon_set_connect_locked()`、`nnp_pon_poll_epon_locked()`、中断掩码与 `GET_EPON_INFO`，与 `next` 正常寄存器一致。**不需要再打任何本地源码补丁。**
2. 本仓库 `patches/` 已清空；`.github/workflows/build-firmware.yml` 保留的补丁注入步骤在目录为空时会输出 `[i] 无本地源码补丁，跳过`，无需再修改 yml。
3. 手工触发 Action：上游 ref 选 `nnp`，机型只勾 `G7615`。
4. 刷机保持 `/etc/config/pon` 为 `mode='10gepon_asym'` + `loid='0094768334'`，不要改成 `xgpon`、不要清空 LOID。
5. 刷机前照常备份 `parameter tags` / `wlan` 校准分区并保留救砖手段。

## 刷机后验证

- `cat /etc/config/pon`：确认 `10gepon_asym` 与 LOID 仍在
- `zte-ponctl status` / `zte-pon-debug`：期望 `10gepon -> EPON_LINK_UP`、`service_ready=1`、`assigned_llid` 非 `0x03ff`、`auth=authenticated`、`SYNC=1`、`irq>0`、MPCP/OAM 计数增长、`Bias` 约 13 mA、`TX` 约 1 dBm
- `cat /sys/kernel/debug/zx279133_pon/hw_regs`：`pon_top_68` 低16位 `811a`、`pon_top_6c=00000bd8`、`pon_top_44=fffffaff`
- `ip -d link show pon`：`carrier=1`，`pon.51`/`pon.85` 正常

若仍失败，请提供 `10gepon_asym` 模式下的 `zte-pon-debug` 与 `dmesg | grep -i pon`（脱敏），不要再附 `xgpon` 试探日志。
