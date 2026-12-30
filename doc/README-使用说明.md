# ZWRT nnp 分支 PON 修复说明（G7615 / ZX279132）

## 当前状态（2026-12-30 更新）

- 上游 `fxfall/ZWRT@nnp` 已推进到 `8f5f4afd`，提交 `cc38aedb` 原生加入了 ZX279132/133 的 10G-EPON（Sym/Asym）与 1G-EPON 支持（含 MAC 初始化、TOP_INT_MASK、churning、GET_EPON_INFO、SET_DATAPATH 等）。
- **因此已删除旧的 `patches/0001-nnp-pon-port-EPON-MAC-init-and-state-from-next.patch`**：它基于 `02d5a7c1`，在新上游上 `git apply` 会失败，且功能已被上游覆盖。
- 本仓库工作流 `.github/workflows/build-firmware.yml` 仍保留「应用本地源码补丁（patches/*.patch）」步骤；`patches/` 为空时会打印 `[i] 无本地源码补丁，跳过`，可正常构建。

## 本仓库现有文件

| 路径 | 用途 |
|---|---|
| `.github/workflows/build-firmware.yml` | 已加入「应用本地源码补丁（patches/*.patch）」步骤（对应 `doc/0002-ZWRT-Build-inject-patches.patch`，已合入，无需手动打） |
| `patches/0001-fix-nnp-132-xgpon-serdes-profile.patch` | 修正 `nnp` 中 ZX279132 XG-PON SerDes profile 的两个错抄字（基线 `8f5f4afd`）；仅影响 `xgpon` 模式 |
| `doc/ISSUE-nnp-EPON-PON-not-working-G7615.md` | 早期 EPON 故障的历史 Issue 文稿（已脱敏，上游已修复 EPON） |
| `doc/0002-ZWRT-Build-inject-patches.patch` | 工作流改动的标准补丁留档 |
| `doc/README-使用说明.md` | 本文件 |

## 关键排查结论：配置模式必须与线路一致

用户这台 G7615 在 `next` 分支上的可用配置是：

```
/etc/config/pon:  option mode '10gepon_asym'
                  option loid '0094768334'
```

刷 `nnp` 后若配置变成 `option mode 'xgpon'` 且 LOID 为空，即使驱动完全正常也无法在该 10G-EPON 线路上完成注册，会停在 `O3 (Serial_Number)`、`ploam_rx=0`、`irq=0`。**刷机后请确认 `/etc/config/pon` 保持 `mode='10gepon_asym'` 与有效 LOID**，不要被默认配置或覆盖脚本改掉。

## XG-PON profile 补丁说明

上游 `package/kernel/nnp/src/nnp_pon_serdes.c` 的 `nnp_132_xgpon_prof[49]` 有 2 个字与 `next` 分支的 `zx279132_pon_xgpon_profile[49]` 不一致（其余 47 字完全一致，其他 5 种模式也完全一致）：

| 字（寄存器） | `next`（正确） | `nnp`（错误） |
|---|---|---|
| `[8]`（`0x20`） | `0x8f000300` | `0x8f000500`（抄自 10G-EPON 系列） |
| `[11]`（`0x2c`） | `0x000000ab` | `0x00000aa8`（抄自 10G-EPON 系列） |

这会让 XG-PON 的 SerDes 按错误的速率/CDR 配置运行，导致收不到下行 PLOAM、始终 O3。补丁已通过 `git apply --check`（基线 `8f5f4afd`）。如果只用 `10gepon_asym`，删掉该补丁也不影响。

## 手工触发构建

1. 打开 https://github.com/ztb666ai/ZWRT-Build/actions/workflows/build-firmware.yml，点 **Run workflow**。
2. 上游 ref 保持 `nnp`，机型只勾 `G7615` 先验单机型。
3. 构建日志应出现 `[i] git apply 0001-fix-nnp-132-xgpon-serdes-profile.patch` 与 `[OK] 已应用 1 个补丁`。

## 刷机后只读验证

- `cat /etc/config/pon`：确认 `mode='10gepon_asym'`、`loid` 为运营商开通值；
- `zte-ponctl status --json`：关注 `onu_state`（应为 `EPON_LINK_UP` / `O5`）、`service_ready`、`irq_cnt`、`epon.mpcp_rx_disgate`、`rx_oam_cnt`；
- `cat /sys/kernel/debug/zx279133_pon/hw_regs`：`pon_top_68` 低 16 位应见 `811a`、`pon_top_6c=00000bd8`、`pon_top_44=fffffaff`；
- `ip -d link show pon`：`carrier` 应为 `1`。

## 注意事项

- 刷机前照常备份 `parameter tags` / `wlan` 校准分区并保留救砖手段。
- 若构建或实机验证仍有问题，把脱敏后的 `dmesg | grep -i pon` 与 `zte-ponctl status --json` 发回继续迭代。
