# ZWRT-Build

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZX279133 / ZX279132 光猫自动编译仓库**。

这里不含任何上游源码，只放「怎么编」和「编哪些插件」。构建时实时拉取上游，打上本仓库的配置，产出可直接刷机的 ImmortalWrt 固件。

---

## 这是什么

一个纯配置的构建仓库：

- 源码永远是上游最新（或你指定的某个 ref），不持有副本，不存在 fork 同步冲突
- 插件清单、外部包来源、构建参数全部在这里版本化管理
- 构建产物发布在本仓库的 Releases，按机型分 tag（AP 与路由模式分开），自动保留最近 2 次

## 这不是什么

- 不是 ZWRT 的分支，不接受上游代码的 PR，上游的 issue 请提到 [fxfall/ZWRT](https://github.com/fxfall/ZWRT/issues)
- 不提供定制编译服务，不保证任何机型/插件组合可用
- 不包含原厂固件备份，刷机前请自行备份

---

## 仓库结构

```
ZWRT-Build/
├── .github/workflows/build-firmware.yml   # 唯一的构建流程
├── ap-devices.conf                         # AP 模式机型白名单（一行一个 profile）
├── plugins.conf                            # 路由（非 AP）插件清单
├── plugins-p.conf                          # AP 插件清单（替代 plugins.conf）
├── packages.extra.conf                     # 上游没有、需要从 GitHub 拉源码的包
├── feeds.extra.conf                        # 可选：额外 feed
├── files/                                  # 覆盖到固件根目录的文件（所有机型）
├── files-p/                                # AP 专属 rootfs 覆盖层（叠加在 files/ 之上）
└── README.md
```

| 文件 | 作用 | 不写会怎样 |
|---|---|---|
| `build-firmware.yml` | 定义编译、打包、发布、清理全流程 | 无法构建 |
| `ap-devices.conf` | AP 机型白名单，一行一个 profile，`#` 开头为注释；**留空或不存在即关闭 AP 分流，全部照旧** | 全部按默认（路由）路径构建 |
| `plugins.conf` | 默认（非 AP）插件清单，一行一个包名，`-` 前缀表示强制关闭 | 只编机型默认包 |
| `plugins-p.conf` | AP 机型插件清单，**替代** `plugins.conf`，不是叠加 | AP 机型报错退出 |
| `packages.extra.conf` | `包名 仓库地址 包目录`，从外部仓库拉源码 | 外部插件不可用 |
| `feeds.extra.conf` | 追加 `src-git` feed | 只用上游四个默认 feed |
| `files/` | 覆盖到固件根目录（如 `files/etc/config/network`），所有机型生效 | 使用上游默认配置 |
| `files-p/` | AP 专属覆盖层，叠加在 `files/` 之上；仅 AP 机型使用 | AP 沿用 `files/` |

同一目录还可以放 `plugins-<机型>.conf`，只对指定机型生效，优先级高于 `plugins.conf` / `plugins-p.conf`。

### AP 模式（如 G7615TV2）

`ap-devices.conf` 是整个 AP 机制的**总开关**，当前默认写入 `zte_g7615tv2`：

- **留空或只有注释（或删除该文件）→ 一切照旧**：所有机型包括 `zte_g7615tv2` 都走默认路径 `plugins.conf` + `files/`，LAN IP 为 `192.168.2.1`；`plugins-p.conf` 与 `files-p/` 仍留在仓库里但不会被读取，不需要删除。
- **写入某个 profile → 仅该机型切到 AP 路径**，其余机型仍完全维持默认。增减 AP 机型只改这个文件，不用动 workflow。

构建期按 `matrix.device` 分流（设备运行时不参与判断）：

```
判定 AP 模式：逐行读 ap-devices.conf（忽略 # 注释与空行）→ IS_AP=true/false
   ├─ IS_AP=false（默认）
   │    files/ 原样拷入  →  只读 plugins.conf
   └─ IS_AP=true
        files/ 拷入时排除 etc/uci-defaults/99-zwrt-luci-defaults
        + 叠加 files-p/   →  只读 plugins-p.conf（替代，不是叠加）
   两者最终都可再叠加 plugins-<机型>.conf 做单机型微调
```

- **插件**：AP 只读 `plugins-p.conf`，非 AP 只读 `plugins.conf`；两者都仍可叠加 `plugins-<机型>.conf`（优先级最高）。当前 `plugins-p.conf` 是 `plugins.conf` 的副本，可按需删减。
- **rootfs 文件**：AP 先拷 `files/` 但跳过 `etc/uci-defaults/99-zwrt-luci-defaults`，再叠加 `files-p/`，因此 rootfs 里只有一份 `99-zwrt-p-luci-defaults`（LAN 改为 DHCP 自动获取，并禁用 PON / `odhcpd` 等服务；路由机型仍用 `99-zwrt-luci-defaults` 固定 `192.168.2.1`），不会出现两份 uci-defaults 同时运行。后续 AP 专属的 network / firewall 等文件也直接放 `files-p/`。
- **WiFi**：AP 脚本先清掉固件预置的 `radio0` / `default_radio0` / `radio1` / `default_radio1`，再按 G7615TV2 的 PCIe 路径与 `macaddr_base` 重建 `wireless`，默认**仅开启 5G**（`radio1`：channel 48 / HE160 / country CN / SSID `ChinaNetHome` / `psk-mixed`，密码写在脚本 `wireless.default_radio1.key` 中，刷机后请第一时间修改），2.4G `radio0` 保持关闭。
- **产物与发布**：AP 的 artifact 与 Release tag/名称带 `-ap` 后缀（如 `zte_g7615tv2-ap-270102-1215`），路由模式保持原格式（如 `zte_g7615tv2-270102-1215`）；两者历史分开，各保留最近 2 份。发布说明内标注「模式」与实际使用的插件清单文件。

#### AP 模式网络与服务默认行为

除上面的 WiFi 配置外，`files-p/etc/uci-defaults/99-zwrt-p-luci-defaults` 首次启动时还会依次完成以下设置（按 G7615TV2 编写，其他机型复用前需核对 PCIe 路径与 `macaddr_base`）：

1. **禁用无用服务**：遍历 `odhcpd`、`zte-pond`、`zte-pon-mcast-iso`、`zte-mcast`，若 `/etc/init.d/$SVC` 存在则 `disable` + `stop`。AP 只做接入点，不跑 PON 相关服务与 DHCP 服务端。
2. **主机名与 PON 光模块默认关闭**：`system.@system[0].hostname='ZWRT-AP'`（LuCI 概览页与 DHCP 客户端主机名统一）；`pon.main.enabled='0'` 关闭「PON 光模块总开关」（上游 preinit 门控 `85_zte_pon_optical_gate` 据此以 `disable_tx=1` 加载驱动，避免光模块发光/注册），`pon.main.auto_calibrate='0'` 关闭「开机自动加载光模块校准表」。
3. **WLAN LED 改绑 5G（`phy1tpt`）**：上游 G7615TV2 设备树把 `green:wlan` 的默认 trigger 设为 `phy0tpt`（绑 2.4G 的 phy0），AP 关闭 `radio0` 后该灯常灭；脚本新增 `system.led_wlan` 将 trigger 改为 `phy1tpt`（5G 有发射流量时闪、空闲灭；若希望 5G 开启即常亮可改为 `phy1radio`），由 `/etc/init.d/led`（START=96，晚于无线初始化）在启动时生效。
4. **LAN IPv4 改为 DHCP 客户端**：删除 `network.lan` 的 `ipaddr` / `netmask` / `gateway` / `dns` / `dns_metric`，设 `proto='dhcp'`、`hostname='ZWRT-AP'`，附加 ZWRT 私有选项 `sendclientid='auto'`、`multipath='off'`（标准 OpenWrt 会静默忽略）。
5. **LAN 侧 IPv6 走上级 DHCPv6**：清掉旧节后重建 `network.LanIPV6`（`proto='dhcpv6'`、`device='br-lan'`、`reqaddress='try'`、`reqprefix='auto'`、`norelease='1'`、`ip6ifaceid='eui64'`）。
6. **关闭 LAN 侧 DHCP / DHCPv6 / RA 服务端**：`dhcp.lan.ignore='1'`、`dhcp.lan.dhcpv6='disabled'`、`dhcp.lan.ra='disabled'`，与禁用 `odhcpd` 形成双保险，避免与上级路由冲突。
7. **防火墙 LAN zone 全放行**：`firewall.@zone[0].input='ACCEPT'`、`forward='ACCEPT'`。
8. **U 盘自动挂载**：第一个 U 盘 `/dev/sda1` 挂载到 `/opt`（与路由机型一致）。

**为什么不在一个 `99-zwrt-luci-defaults` 里用 if 判断 AP？** 该脚本是在设备上首次启动时执行的，运行时并不知道自己是哪个 profile 编出来的。要单文件分支，就得在构建期往 rootfs 烤一个标记文件（如 `/etc/zwrt-ap`）让脚本读取，或者在脚本里硬编码 AP 机型名单——后者会和 `ap-devices.conf` 形成两份需要同步维护的清单。独立 `files-p/` 覆盖层把差异留在构建期，脚本保持简单，也方便以后扩展其他 AP 专属配置。

修改 `ap-devices.conf` / `plugins-p.conf` / `files-p/` 后，建议先用 `check_only=true` 跑一次验证包名与配置是否生效。

---

## 工作方式

```
触发（定时 / 手动）
   │
   ├─ 准备 /mnt 编译盘、安装编译依赖（check_only 跳过安装依赖）
   ├─ 检出本仓库到 cfg/          ← 拿 plugins.conf、ap-devices.conf 等配置
   ├─ 判定 AP 模式（按 ap-devices.conf → IS_AP=true/false）
   ├─ 克隆 fxfall/ZWRT 到 /mnt   ← 拿源码，checkout 到 upstream_ref，记录 commit
   ├─ 拷入 cfg 里的配置清单（AP 时排除默认 uci-defaults 并叠加 files-p/）
   ├─ 恢复三类缓存：工具链（按定义指纹）、dl 源码包、ccache 滚动缓存（check_only 跳过）
   ├─ feeds update && install
   ├─ 追加外部插件（同一仓库只 clone 一次）
   ├─ 应用插件清单（AP 读 plugins-p.conf，其余读 plugins.conf）→ make defconfig
   │   └─ 自动识别子目标，每个包逐个校验，缺一个就报错退出
   ├─ 写入版本号（含编译时间戳）
   ├─ make download && make -j$(($(nproc)+1))（启用 ccache，失败自动回落 make -j1 V=s）
   ├─ 按运行编号轮换一个机型任务保存 dl + ccache 滚动缓存（工具链命中则不重存）
   ├─ 收集产物 → 上传 artifact → 创建 Release（标注 AP/路由模式）
   └─ 清理：每个机型（AP / 路由分开）保留 artifact 2 份、Release 2 份；工具链 2 份、ccache 2 份、dl 1 份
```

关键点：**插件名写错不会白等一小时**。「应用插件清单」这一步会对每个包做 `grep` 校验，名字不存在或依赖不满足时立刻 `::error::` 并退出。`check_only` 模式会跳过编译依赖安装和三类缓存恢复，只保留上游 clone、feeds 与外部插件准备，通常 2~5 分钟就能出结果——仍远好过等一小时编译完才失败。

---

## 支持的机型

上游 `master` 已把 **ZX279132 / ZX279133** 拆成两个独立子目标，`target/linux/zte/image/` 共定义了 **18 个常规机型 + 25 个 `-nowifi` 变体 = 43 个 profile**，**全部 43 台都已接入工作流**，通过 `preset` 预设 + `devices` 机型清单选择（GitHub 限制 `workflow_dispatch` 最多 25 个 inputs，无法为每台机型单独放勾选框）；手动默认预设 `default` 为 2 台（`zte_g7615` 路由 + `zte_g7615tv2` AP），并行上限 4。

子目标由工作流根据上游 `image/Makefile` 的 `ZX279132_COMMUNITY_MKS` 清单与 `ifeq ($(SUBTARGET),...)` 门控自动判定，文件名里会带上对应的 `zte-zx279132` / `zte-zx279133`。

### 常规机型（17 台）

| 默认 | input | Profile | 子目标 | 机型 | 产物 |
|:---:|---|---|---|---|---|
| ✅ | `dev_star_sg350h` | `star_sg350h` | zx279133 | STAR SG350H<br>*兼容 SG351 / SG350 v1.1* | sysupgrade + itb |
| ✅ | `dev_zte_f7005mv3` | `zte_f7005mv3` | zx279133 | ZTE ZXHN F7005MV3 | sysupgrade + itb |
| ✅ | `dev_zte_g7615` | `zte_g7615` | **zx279132** | ZTE ZXHN G7615<br>*上游已恢复 PCIe/Wi-Fi 与 sysupgrade，测试/PON口还没完善* | sysupgrade + itb |
| | `dev_zte_f7005tv3` | `zte_f7005tv3` | zx279133 | ZTE ZXHN F7005TV3<br>*中国电信 10G-EPON 无 Wi-Fi，2026-12-09 新增* | sysupgrade + itb |
| | `dev_zte_g7615av5` | `zte_g7615av5` | zx279133 | ZTE ZXHN G7615AV5<br>*已实机测试验收（LAN/5GHz/2.5G/Combo PON）* | sysupgrade + itb |
| | `dev_cmdc_hx5-9salite` | `cmdc_hx5-9salite` | zx279133 | CMDC HX5-9saLite<br>*OEM F627 V6.0* | sysupgrade + itb |
| | `dev_skyworth_sk-d840n` | `skyworth_sk-d840n` | zx279133 | Skyworth SK-D840N<br>*中国移动无 Wi-Fi ONU* | sysupgrade + itb |
| | `dev_skyworth_sk-d849n-cu` | `skyworth_sk-d849n-cu` | zx279133 | Skyworth SK-D849N CU<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_f7015uv3b` | `zte_f7015uv3b` | zx279133 | ZTE ZXHN F7015UV3b<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_f7015tv3` | `zte_f7015tv3` | zx279133 | ZTE ZXHN F7015TV3<br>*2026-12-05 新增* | sysupgrade + itb |
| | `dev_zte_f7615uv3b` | `zte_f7615uv3b` | zx279133 | ZTE ZXHN F7615UV3b<br>*2026-12-05 新增，测试 / 实机验证中* | sysupgrade + itb |
| | `dev_zte_f7615mv3` | `zte_f7615mv3` | zx279133 | ZTE ZXHN F7615MV3<br>*Stage-1，仅内存引导，未实机验证* | **仅 itb** |
| | `dev_zte_f7615mv30` | `zte_f7615mv30` | zx279133 | ZTE ZXHN F7615MV30<br>*已实机验证刷机/Wi-Fi/USB，O5 待带纤实测* | sysupgrade + itb |
| | `dev_zte_g7615v2` | `zte_g7615v2` | zx279133 | ZTE ZXHN G7615V2<br>*测试，未实机验证* | sysupgrade + itb |
| | `dev_zte_g7715v5` | `zte_g7715v5` | zx279133 | ZTE ZXHN G7715V5<br>*持久化 NAND/PON/USB 已实机验证，Wi-Fi 7 QCN9224 待修复* | sysupgrade + itb |
| | `dev_zte_zxslc-sr1010` | `zte_zxslc-sr1010` | zx279133 | ZTE ZXSLC SR1010 | sysupgrade + itb |
| | `dev_zte_zxslc-sr1010-max` | `zte_zxslc-sr1010-max` | zx279133 | ZTE ZXSLC SR1010 Max | sysupgrade + itb |

### NoWiFi 变体（25 台）

NoWiFi 变体禁用 PCIe / Wi-Fi 驱动与供电以降低功耗，**不带无线功能**；`BOARD_NAME` 与普通版相同，固件文件名与 profile 带 `-nowifi`，刷机时注意区分。

| input | Profile | 子目标 | 机型 |
|---|---|---|---|
| `dev_zte_g7615-nowifi` | `zte_g7615-nowifi` | **zx279132** | ZTE ZXHN G7615 NoWiFi |
| `dev_zte_g7615a-nowifi` | `zte_g7615a-nowifi` | **zx279132** | ZTE ZXHN G7615A NoWiFi |
| `dev_zte_hx5_fm1pro-nowifi` | `zte_hx5_fm1pro-nowifi` | **zx279132** | ZTE HX5-FM1Pro NoWiFi |
| `dev_cmdc_hx5-fm1pro-nowifi` | `cmdc_hx5-fm1pro-nowifi` | **zx279132** | CMDC HX5-FM1Pro NoWiFi |
| `dev_zte_g100-nowifi` | `zte_g100-nowifi` | **zx279132** | ZTE G100 NoWiFi |
| `dev_cmcc_fxm6000-nowifi` | `cmcc_fxm6000-nowifi` | zx279133 | CMCC FXM6000 NoWiFi |
| `dev_cmdc_dcmg150-nowifi` | `cmdc_dcmg150-nowifi` | zx279133 | CMDC DCMG150 NoWiFi |
| `dev_skyworth_sk-d847n-nowifi` | `skyworth_sk-d847n-nowifi` | zx279133 | Skyworth SK-D847N NoWiFi |
| `dev_skyworth_sk-d849l-nowifi` | `skyworth_sk-d849l-nowifi` | zx279133 | Skyworth SK-D849L NoWiFi |
| `dev_skyworth_sk-d849n-cu-nowifi` | `skyworth_sk-d849n-cu-nowifi` | zx279133 | Skyworth SK-D849N CU NoWiFi |
| `dev_star_sg659hz-nowifi` | `star_sg659hz-nowifi` | zx279133 | STAR SG659HZ NoWiFi |
| `dev_zte_f7615mv3-nowifi` | `zte_f7615mv3-nowifi` | zx279133 | ZTE ZXHN F7615MV3 NoWiFi |
| `dev_zte_f7615mv30-nowifi` | `zte_f7615mv30-nowifi` | zx279133 | ZTE ZXHN F7615MV30 NoWiFi |
| `dev_zte_f7615tv3-nowifi` | `zte_f7615tv3-nowifi` | zx279133 | ZTE ZXHN F7615TV3 NoWiFi |
| `dev_zte_f7615uv3b-nowifi` | `zte_f7615uv3b-nowifi` | zx279133 | ZTE ZXHN F7615UV3b NoWiFi |
| `dev_zte_g100l-cu-nowifi` | `zte_g100l-cu-nowifi` | zx279133 | ZTE G100L CU NoWiFi |
| `dev_zte_g100p-17n3-256m-nowifi` | `zte_g100p-17n3-256m-nowifi` | zx279133 | ZTE G100P-17N3 256M NoWiFi |
| `dev_zte_g100s-17n3-nowifi` | `zte_g100s-17n3-nowifi` | zx279133 | ZTE G100S-17N3 NoWiFi |
| `dev_zte_g1615-cmcc-nowifi` | `zte_g1615-cmcc-nowifi` | zx279133 | ZTE G1615 CMCC NoWiFi |
| `dev_zte_g7606v6-nowifi` | `zte_g7606v6-nowifi` | zx279133 | ZTE G7606V6 NoWiFi |
| `dev_zte_g7611v2-nowifi` | `zte_g7611v2-nowifi` | zx279133 | ZTE G7611V2 NoWiFi |
| `dev_zte_g7615av5-nowifi` | `zte_g7615av5-nowifi` | zx279133 | ZTE ZXHN G7615AV5 NoWiFi |
| `dev_zte_g7615v2-nowifi` | `zte_g7615v2-nowifi` | zx279133 | ZTE ZXHN G7615V2 NoWiFi |
| `dev_zte_g7715v5-nowifi` | `zte_g7715v5-nowifi` | zx279133 | ZTE ZXHN G7715V5 NoWiFi |
| `dev_zte_zxslc-sr7420-nowifi` | `zte_zxslc-sr7420-nowifi` | zx279133 | ZTE ZXSLC SR7420 NoWiFi |

手动触发时默认预设 `default` 编 `zte_g7615`（路由）+ `zte_g7615tv2`（AP）两台；定时触发（`schedule`）不读取面板输入，同样固定编这两台。

### 接入一个新机型

上游加了新机型时，在 `build-firmware.yml` 的 `prepare` 步骤里改两处：

1. `KNOWN=` 白名单里追加 **Target Profile 名**（必须与 `target/linux/zte/image/**/*.mk` 中 `define Device/<名字>` 完全一致）
2. 若需要加入预设，把该 profile 加进对应 `preset` 的列表（`default` / `nowifi_132` / `nowifi_133` / `all_nowifi` / `all`）；不需要预设时，直接在 `devices` 输入里填即可

写错不会静默出错，`prepare` 会立刻校验并在白名单里比对，报 `未知机型 profile`；子目标根据上游定义自动判定，含 `-` 的 profile 在 Kconfig 符号被规范化为 `_` 时会自动重试。

## 怎么触发

**手动**

Actions → 左侧 `Build Firmware` → `Run workflow`，按需勾选：

| 参数 | 默认 | 说明 |
|---|:---:|---|
| `preset` | `default` | 机型预设：`default`（2 台：G7615 + G7615TV2）、`nowifi_132`（5 台）、`nowifi_133`（20 台）、`all_nowifi`（25 台）、`all`（43 台）、`custom`（仅按 `devices`） |
| `devices` | 留空 | 逗号/空格分隔的 profile 列表，可单独用，也可在预设基础上追加，例如 `zte_g7615-nowifi, zte_g7615a-nowifi` |
| `release` | ✅ | 编完创建 Release；定时触发总是创建 |
| `check_only` | ⬜ | 只验证配置不编译，约 2~5 分钟，用来验证包名 |
| `upstream_ref` | 留空 | 上游的 ref，可填分支 / 标签 / commit；留空时用 `vars.UPSTREAM_REF` 或 `master` |

示例：要编译全部 NoWiFi 变体，选 `preset=nowifi_133` 再加 `devices=zte_g7615-nowifi, zte_g7615a-nowifi`；或直接选 `preset=all_nowifi`。

只想验证配置时勾 `check_only` 即可，编译、上传 artifact 和 Release 都会自动跳过（不需要再手动关 `release`）。

`preset=custom` 且 `devices` 为空会直接 `::error::` 退出，不会偷偷回落到默认两台（回落只对定时触发生效）。


## 固定上游版本

不填 `upstream_ref` 时，优先读取仓库变量 `UPSTREAM_REF`（Settings → Secrets and variables → Actions → Variables），变量未设置则跟随 `master`，上游推什么就编什么。手动触发可在 `upstream_ref` 输入框直接覆盖。想复现某次成功的构建，或者上游推了半成品想回退：

```yaml
upstream_ref: '9c7a7060'          # 某个 commit（示例）
upstream_ref: 'master'            # 跟随最新
```

上游原先的 `next` / `nnp` 分支已合并删除，ZX279132 与 ZX279133 现均在 `master` 下按子目标区分。这比 fork + Sync 更直接：不需要合并，不需要解决冲突，只改一个输入或仓库变量。每次 Release 的发布说明都会记录本次实际构建的上游短 commit 与 ref。

---

## 产物

**命名**

```
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin
immortalwrt-<版本号>-<时间戳>-zte-zx279133-star_sg350h-initramfs.itb
immortalwrt-<版本号>-<时间戳>-zte-zx279132-zte_g7615-nowifi-squashfs-sysupgrade.bin
```

`时间戳` 为北京时间 `yymmdd-HHMM`（如 `261205-2130`），同一次构建的版本号会同时写进文件名和 `/etc/openwrt_release`，刷完后在 LuCI 概览页可以对照。

**两种镜像**

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 系统内升级（LuCI「备份/刷写固件」或 `sysupgrade`） |
| `*-initramfs.itb` | U-Boot / 原厂工具首次刷入、救砖 |

**保留策略**

- Actions artifact：30 天
- Release：每个机型（AP / 路由分开）自动保留最近 2 次
- Actions 缓存：拆成三类独立缓存——**工具链缓存**（按 `toolchain/`+`tools/` 的 git 索引指纹命中，跨 commit 复用，保留最近 2 份）、**dl 源码包缓存**（保留最近 1 份）、**ccache 滚动缓存**（每次运行写新版本，保留最近 2 份）；旧版 `zwrt-shared-*` 等缓存会被自动清理

---

## 刷机

1. 核对机型，确认文件名里的 `DEVICE` 与你的设备一致
2. 备份原厂固件和当前配置（`sysupgrade -b`）
3. `squashfs-sysupgrade.bin` 用于系统内升级；`initramfs.itb` 用于 U-Boot 救砖
4. 刷入后首次登录**立刻修改密码**

默认管理入口：路由机型为固定 IP `192.168.2.1`（由 `files/etc/uci-defaults/99-zwrt-luci-defaults` 设置）；AP 机型 LAN 为 DHCP 客户端、**没有固定管理 IP**，系统主机名与 DHCP 主机名均为 `ZWRT-AP`（LuCI 概览页可见），请从上级路由器的 DHCP 客户端列表查到地址后再访问（由 `files-p/etc/uci-defaults/99-zwrt-p-luci-defaults` 设置）。两者用户均为 `root`，密码按上游默认（空）。刷机有风险，务必保留原厂固件备份。

## 编入的内容

路由机型的插件清单以 `plugins.conf` 为准，AP 机型以 `plugins-p.conf` 为准（当前是 `plugins.conf` 的副本），当前实际启用的内容包括：

- **ZTE 光猫（机型默认）**：`luci-app-zte-pon`、`luci-app-zte-sqm`、`npu-qos`、`sqm-npu-policy`（NPU 硬件整形，Smart SQM v4，含 USB WAN 自动选择与热插拔）、`zte-pon-tools`、`zte-core`
- **ZTE 专用功能**：`luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd`（IPTV）、`luci-app-zte-mesh`（EasyMesh 管理，配合上游 `zte-meshd`）
- **代理 / 网关**：`luci-app-prism`（轻量透明代理与 NPU TUN 控制器）、`luci-app-lumen`（纯 C 轻量网关）、EasyTier（`easytier` + `luci-app-easytier`，来自额外 feed）
- **端口映射**：`natmap` + `luci-app-natmap`（全锥型 NAT 下的 TCP/UDP 端口映射，来自上游 packages/luci feed）
- **工具**：`luci-app-ttyd`（Web 终端）
- **主题**：Maofan（`luci-theme-maofan` + `luci-app-maofan` + `maofan-data` + `maofan-stun`，默认主题）、Vantage（`luci-theme-vantage` + `luci-app-vantage`）、Carbon（`luci-theme-carbon`，毛玻璃风格，仅编入可选，保持 Maofan 为默认主题）
- **默认主题保护**：Carbon 自带脚本首次启动会把自身设为默认主题，本仓库用 `files/etc/uci-defaults/30_luci-theme-carbon` 同名覆盖为只注册主题，不修改 `luci.main.mediaurlbase`
- **中文界面**：`CONFIG_LUCI_LANG_zh_Hans=y`，已启用包的中文翻译自动编入；`files/etc/config/luci` 中 `lang` 为 `auto`，按浏览器语言自动选择

完整清单在每次 Release 的 `packages-<机型>.txt` 附件里，可逐项核对。`plugins.conf` 中仍保留 ZeroTier、Lucky、Argon、FlowProxy、LXC、Docker、fwupdate、dae 等注释项，需要时取消注释并在 `packages.extra.conf` / `feeds.extra.conf` 补齐来源即可。

---

## 致谢

- 源码与补丁：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- 上游基线：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt)
各组件版权归原作者所有，遵循各自的许可证。

---

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对任何设备损坏、数据丢失或法律风险负责。</sub>
