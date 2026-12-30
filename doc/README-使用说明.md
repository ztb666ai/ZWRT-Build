# ZWRT nnp 分支 EPON 修复说明（G7615 / ZX279132）

## 本仓库已包含的内容

| 路径 | 用途 |
|---|---|
| `.github/workflows/build-firmware.yml` | 已加入「应用本地源码补丁（patches/*.patch）」步骤（对应 `doc/0002-ZWRT-Build-inject-patches.patch`，该补丁已应用，无需再手动打） |
| `patches/0001-nnp-pon-port-EPON-MAC-init-and-state-from-next.patch` | 核心代码补丁：给 `nnp` 补回 `next` 的 EPON/10G-EPON MAC 初始化、中断解掩码、MAC 地址写入与 MPCP 链路状态上报；构建时自动 `git apply` |
| `doc/ISSUE-nnp-EPON-PON-not-working-G7615.md` | 可直接提交到 `fxfall/ZWRT` Issues 的中英文故障说明（SN / MAC / LOID / 账号已脱敏） |
| `doc/0002-ZWRT-Build-inject-patches.patch` | 上述工作流改动的标准补丁留档 |
| `doc/README-使用说明.md` | 本文件 |

## 补丁基线

- `0001`：针对 `fxfall/ZWRT@nnp` HEAD `02d5a7c1`（2026-12-29），改动 `package/kernel/nnp/src/nnp_pon_hw.c`（+270）与 `nnp_pon_uapi.c`（+47/-3），已通过 `git apply --check`；截至 2026-12-30 12:55，上游 `nnp` HEAD 仍为 `02d5a7c1`。
- 2026-12-30 14:40 修复首次构建报错：补上 `nnp_pon_hw_epon_apply_mac_addr()` 的前向声明（`nnp_pon_hw.c` 中该函数先于定义被调用，`-Werror=implicit-function-declaration` 导致 `nnp_pon_hw.o` 编译失败）。
- `0002`：针对 `ztb666ai/ZWRT-Build@main` 的 `.github/workflows/build-firmware.yml`（+18），已直接合入当前工作流。

## 手工触发构建

1. 打开 https://github.com/ztb666ai/ZWRT-Build/actions/workflows/build-firmware.yml，点 **Run workflow**。
2. 确认上游 ref 为 `nnp`（工作流默认 `vars.UPSTREAM_REF || 'nnp'`），机型只勾 `G7615` 即可先做单机型验证。
3. 构建日志中应出现：
   - `[i] git apply 0001-nnp-pon-port-EPON-MAC-init-and-state-from-next.patch`
   - `[OK] 已应用 1 个补丁`
   若上游 `nnp` 推进导致 `git apply` 失败，需要按新基线重生成 `patches/` 下的补丁。

## 刷机后只读验证

- `zte-ponctl status --json`：关注 `ds_synced`、`onu_state`（应为 `EPON_LINK_UP` / `O5`）、`service_ready`、`irq_cnt`、`epon.mpcp_rx_disgate`、`rx_oam_cnt`；
- `cat /sys/kernel/debug/zx279133_pon/hw_regs`：关注 `pon_top_68` 低 16 位是否为 `811a`、`pon_top_6c` 是否为 `00000bd8`、`pon_top_44` 是否为 `fffffaff`；
- `ip -d link show pon`：`carrier` 应为 `1`，随后 `zte-pond` 会完成 CTC OAM 认证并下发业务流。

## 注意事项

- 补丁仅改内核驱动源码，**不改 `/etc/config/pon`、LOID、光功率或任何设备配置**；回退只需从 `patches/` 删除该补丁并重新构建。
- 当前未在路由器实机编译/运行验证（本机无交叉编译环境），属于基于 `next` 与 `nnp` 逐寄存器对照移植的最小补丁；刷机前请照常备份 `parameter tags` / `wlan` 校准分区并保留救砖手段。
- 若构建或实机验证发现问题，把脱敏后的 `dmesg | grep -i pon` 与 `zte-ponctl status --json` 发回即可继续迭代。
