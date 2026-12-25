# 微信划线开关

<!-- no-claude-badge:start -->
[![Anthropic Claude: Opted Out](https://img.shields.io/badge/Anthropic_Claude-Opted_Out-dc2626.svg)](./CLAUDE.md)
<!-- no-claude-badge:end -->

关闭 / 还原 Windows 微信公众号文章里的「划线评论」绿色虚线及点击面板。带图形界面，单文件 exe，无需安装 Python。

**[下载最新版](https://github.com/xxhhlk/wx-underline-switch/releases/latest)** · `WxUnderlineSwitch.exe`

> **v1.4.0 起是版本锁定离线组合的多版本版。** 通过规格表同时识别并支持多组微信 / RadiumWMPF 文件基线，自动按组件包摘要选择对应规格；同时处理划线开关、组件校验初始化和主程序的一处摘要比较，并同步已识别的解压副本。无需常驻内存注入。只支持下列文件基线，不支持的文件会拒绝写入；不再对任意版本只改划线开关。新版本白名单与事务校验使用 SHA-256，遗留 4.1.15.56 / 25799 规格沿用其原有 SHA-1 基线。v1.4.1 起同一状态可登记多条可识别基线（例如 25799 主程序的官方安装包版本与本机修改版本），派生结果仍须落在已登记组合哈希内。

## 支持范围

当前内置规格（自动按组件包摘要匹配，互不影响）：

| 规格 | 微信版本 | RadiumWMPF | 白名单算法 |
|---|---|---|---|
| 当前 | 4.2.2.8 | 26772 | SHA-256 |
| 旧版 | 4.2.1.57 | 26540 | SHA-256 |
| 遗留 | 4.1.15.56 | 25799 | SHA-1（沿用 v1.2.0 基线，主程序含官方安装包基线） |

4.1.15.56 主程序此前登记的是本机修改过的基线（与同目录 `Weixin.dll.bak` 有差异），导致官方安装包的 DLL 摘要不在白名单内；v1.4.1 核实两者补丁点完全一致后，把官方安装包基线与其派生组合一并登记，其他文件与版本仍只接受表中列出的完整文件摘要。工具严格检查整个文件摘要，不按版本号或几个指令字节放行，不提供强制跳过校验选项；同一工具可处理上述任意一组已识别文件，无需换用旧版工具。

### 4.2.2.8 / RadiumWMPF 26772

| 文件 | 支持的输入 SHA-256 |
|---|---|
| 原始组件包 | `3b21b9e7be50aad39ec1ca66f7df76df2397f93c0c7a7f29e70225de2ec318eb` |
| 基础去划线组件包（仅字面量） | `d127568b62a6f9a7c76a5c323e1685105e865887617d04533c7a1db1ecea879a` |
| 完整组合组件包 | `691c7cc1638ec95ced864fdc1bd45a0b0400141f3fccdab24bb79c8611eb2344` |
| 主程序本机基线 | `a57e1f34493c9f108a07cd864894a6d537a51d93fdc777a52e422b9fa618a796` |
| 主程序完整组合 | `84d3ba43be5e5b9974feef7911102a542eb96e70b7b2c6b721679c87b23667a3` |

### 4.2.1.57 / RadiumWMPF 26540

| 文件 | 支持的输入 SHA-256 |
|---|---|
| 原始组件包 | `2c51763e1768a572afad9fc80725f990e6b33e0faf2b3d154a0706b7786e21ff` |
| 基础去划线组件包（仅字面量） | `0d852e224c31cfebbb08dc10c3f6f54bd5e23777386078d31a8bdc1a88f61d15` |
| 完整组合组件包 | `e8bc970da2c01fdb253e3682f64dfe870e28f7982fd073c03691ad6200fb0aaf` |
| 主程序本机基线 | `3107210442c554212154dfd0e22f447e79ffb8027ffa5959a71098d8a4ba9ba3` |
| 主程序完整组合 | `333d9b6236452b125e790d8464e304758caff91535a97abcca782930662854cd` |

### 4.1.15.56 / RadiumWMPF 25799（遗留 SHA-1 基线）

| 文件 | 支持的输入 SHA-1 |
|---|---|
| 原始组件包 | `df6e79f846c818ea5c625da09e434fef5f0dead6` |
| 基础去划线组件包（仅字面量） | `fa514c5befc8c8fa9cb7f088ecfb5fe9a72e38d0` |
| 完整组合组件包 | `c769afeec1325cf0fc497d1e0d6892c8f023f1b7` |
| 主程序本机修改基线（v1.2.0） | `2f43ada7d9119288c29ac0f262a034addc5ea520` |
| 主程序官方安装包基线 | `f1c016eda0a47009260afde7a3bed729221e020b` |
| 主程序完整组合（本机修改基线） | `22b3c7e74fa99203885af5eec2a51980b8917a15` |
| 主程序完整组合（官方安装包基线） | `ddbbb35106b7c915c5639601885b9601d2a1f97a` |

组件包和 `Weixin.dll` 必须在同一目录。目标、runtime、备份目录及其父目录不支持符号链接或重解析点（含目录 junction），多硬链接目标也会被拒绝。工具只分发补丁逻辑，**不分发腾讯 DLL 或组件包**。普通安装可定位当前 Windows 用户的缓存；Sandboxie 使用所选组件包对应沙盒的 `user/current` 缓存，不会退回宿主缓存。不符合预期的布局应使用 CLI 明确指定对应 runtime。目标、runtime、事务备份路径及其父目录不支持符号链接或重解析点（含目录 junction），遇到会拒绝操作，应使用普通目录。

## 使用方法

1. 完全退出微信及其内置浏览器，确认 `Weixin.exe`、`WeChat.exe`、`WeChatAppEx.exe` 全部退出。
2. 启动工具，检查选中的 `RadiumWMPF.bin` 及检测日志中的主程序、缓存路径。
3. 点「关闭划线」，确认组合修改。工具先完整备份并校验，再写入组件包、主程序及已有解压副本。
4. 成功后手动启动微信，打开公众号文章检查效果与网页功能。

**当前已安装完整组合且正常运行时，不必重新应用。** 运行中只检测状态可以正常进行；写入和还原会拒绝继续。遇到权限不足应先核对目标，必要时以管理员身份运行工具。

### 命令行

```bat
WxUnderlineSwitch.exe --cli status
WxUnderlineSwitch.exe --cli apply
WxUnderlineSwitch.exe --cli revert
```

`apply` 应用完整组合，`revert` 撤销完整组合。可追加：

```bat
WxUnderlineSwitch.exe --cli status --target "D:\Weixin\4.2.1.57\RadiumWMPF.bin"
WxUnderlineSwitch.exe --cli apply --target "D:\Weixin\4.2.1.57\RadiumWMPF.bin" --runtime "D:\cache\26540\extracted\runtime"
WxUnderlineSwitch.exe --cli apply --target "D:\Weixin\4.2.1.57\RadiumWMPF.bin" --backup-root "E:\wx-backups"
```

`--runtime` 指向与选中组件包对应的 `extracted/runtime` 目录，仅用于 CLI。`--backup-root` 指定事务备份目录，仅用于 CLI；不给则用组件包所在盘的默认目录。未知文件、异常缓存、未能确认进程已退出时，工具拒绝写入。

### 状态含义

| 状态 | 含义 |
|---|---|
| `original` | 已识别的原始组件包 / 主程序本机基线 |
| `basic` | 旧版基础去划线状态，尚未应用完整组合 |
| `combo` | 已应用对应组合部分 |
| `missing` | 对应 runtime 尚不存在；不会创建缓存目录，等待微信自行解压 |
| `unknown` 或错误信息 | 文件或路径不支持，不能写入 |

组件包、主程序和缓存分别检测；仅看到划线关闭不能说明完整组合已生效。已有 runtime 的关键资源缺失或不可读时，工具会拒绝操作，不自动删除资源目录。

## 备份与完整还原

v1.3.2 在修改前把**每个将写入的文件完整备份**，备份及候选副本均回读校验 SHA256。事务记录默认位于组件包所在盘：

```
<组件包所在盘>:\WxUnderlineSwitch\transactions\<事务编号>\journal.json
```

完整备份约 1 GB，写入量是整个流程里最慢的一步（`fsync` 强制落盘），所以默认放在组件包所在盘而不是系统盘。GUI 的「备份目录」或 CLI `--backup-root` 可改；留空即用默认。旧版默认目录 `%LOCALAPPDATA%\WxUnderlineSwitch\transactions` 仍会被检查，若其中留有未完成事务或事务锁，工具会拒绝继续。

配置中的旧版 `backups` 只有摘要和偏移，不能代替新版完整文件备份。

写入前再次检查进程和目标摘要；每个目标通过同目录暂存文件替换，写后回读。捕获到错误时，按相反顺序恢复已写文件；若目标已变成未知第三种内容，则拒绝强行覆盖并报告备份位置。跨多个文件的修改无法成为一次文件系统原子操作，断电或进程被强杀时仍可能留下中间状态。未完成事务会阻止后续修改，需按日志核对并恢复备份后再处理。

新版「还原」会：

- 把组件包的划线开关恢复 `true`，撤销初始化 NOP，并重算 ZIP CRC，核对原始组件包摘要。
- 撤销主程序定向摘要比较，恢复上述**本机基线**，保留该基线已有的其他修改。
- 把已有且受支持的 `runtime/flue.dll` 同步为原始组件条目。

它不会还原主程序基线中其他人的修改，也不会递归清理 `extracted` 或删除 ICU / pak 资源。备份保留，工具不自动清理。

**不要使用 v1.0.x 的 GUI / CLI 还原已安装的完整组合。** 旧版只处理划线字面量和 CRC，会让完整组合变成不匹配状态。早期 `scripts/weixin_gate_install.py --restore --apply` 也仅撤销主程序部分，不是完整回退；正常用户请使用新版「还原」。

## 本机验证记录

### v1.2.0（微信 4.1.15.56 / RadiumWMPF 25799）

2026-10-24，安装同一组合后：

| 项目 | 结果 |
|---|---|
| 用户反馈 | 连续约 8 小时无问题，内置浏览器正常 |
| 健康日志 | 07:20:50–16:26:52，9 小时 6 分 2 秒，无基线后资源失效事件 |
| 结束后复核 | ICU、flue、三项资源 pak、中文语言包六项均可打开 |
| 补丁离线验证 | 实际候选机器码 152 组仿真通过；主程序回退文件与安装前摘要一致 |
| 后台状态 | 用户要求收尾后已停临时只读监测，无常驻内存注入 |

原计划观察 24 小时，在用户要求收尾后提前结束，**不记为完整 24 小时通过**。这证明本机该版本组合通过长时间使用验证，不保证所有环境或永久稳定；组合各部分的独立贡献尚未拆分验证。

本机取证（资源监测日志、离线仿真输出、安装回执）不随发布包上传。新版事务测试在临时副本上完成，不改动正在正常使用的微信安装。

### v1.3.0（微信 4.2.1.57 / RadiumWMPF 26540）

2026-12-22 针对升级后的新版重新定位：划线字面量位于组件包 `0x10418423`；flue RVA 由 `0x25f5ca8` 变为 `0x27784f8`；Weixin 摘要比较调用由 `0xb3cc29` 变为 `0xb1e220`（原比较函数 RVA `0x22f690` → `0x1ffa30`，代码填充区 RVA `0x771d100` → `0x7bf4500`）。

离线验证：真实新版文件副本上完成完整 apply / revert 往返并逐字节还原一致；组件包 `zipfile.testzip()` 通过；解压 `flue.dll` 与包内条目一致；新版摘要比较谓词 152 组 Unicorn 仿真通过；合成事务测试与 GUI 桩件冒烟通过。

**v1.3.0 尚未完成长时间实际使用验证**，升级后需用户实测确认；不保证与 v1.2.0 相同的稳定性。

### v1.3.1（校验算法与哈希性能）

- 白名单、状态判定、事务回执和写前写后校验统一改用 SHA-256，不再计算 SHA-1。
- 哈希实现改为读线程 + 压缩线程流水线（8 MiB 双缓冲），`inspect_combo` 三个文件并行计算。
- 去掉写入前后重复的整包重扫（准备后第二次 `inspect_combo`、写前全量候选重校验、提交前第三次 `inspect_combo`），保留备份校验、每个目标写前摘要核对与写后回读；`apply` / `revert` 哈希调用 30 次 / 9.61 GB → 21 次 / 6.73 GB。
- 实测（本机，warm cache，真实副本）：`inspect_combo` 1.27 s → 0.29 s；`apply` 17.6 s → 8.2 s；`revert` 8.6 s → 7.7 s；全部只算 SHA-256。
- 校验点与事务安全语义未变，真实副本 apply → revert 仍逐字节还原一致。
- v1.3.1 与 v1.3.0 使用同一份 4.2.1.57 / 26540 基线，同样尚未完成长时间实际使用验证。

### v1.3.2（事务备份目录默认改为组件包所在盘）

- 实测定位：v1.3.1 在 GUI 里点「关闭划线」仍要 20 多秒，瓶颈不是哈希（21 次共 4.2 s），而是把约 1 GB 完整备份 `fsync` 落盘到系统盘（`%LOCALAPPDATA%`），9 次大文件 `fsync` 共 11.9 s，其中 3 个备份文件 2.26 s / 5.72 s / 3.07 s；事务日志等小文件 `fsync` 13 次合计仅 0.04 s。
- 默认事务目录改为组件包所在盘的 `WxUnderlineSwitch\transactions`，GUI 新增「备份目录」输入框、CLI 新增 `--backup-root`，留空用默认。
- 旧默认目录仍会被检查未完成事务与事务锁，避免切换目录后漏掉未恢复的修改。
- 实测（本机，真实副本）：`apply` 21.6 s → 10.2 s，`revert` 9.8 s；备份写在 D 盘时大文件 `fsync` 约 0.8 s。
- 补丁点、白名单与校验点未变；真实副本 apply → revert 仍逐字节还原一致，同样尚未完成长时间实际使用验证。

### v1.4.0（多版本兼容规格表 + 微信 4.2.2.8 / RadiumWMPF 26772）

- 将单版本常量重构为 `offline_combo.SPECS` 规格表：每个规格带自己的微信版本目录、RadiumWMPF 目录、白名单算法、三文件各状态哈希与补丁参数。`inspect_combo` 按组件包摘要自动匹配规格；同一 exe 同时支持 4.2.2.8 / 26772、4.2.1.57 / 26540 与遗留 4.1.15.56 / 25799（SHA-1 基线），旧版本不再需要换回旧工具。
- 新增 **4.2.2.8 / RadiumWMPF 26772** 规格：划线字面量位于组件包条目偏移 `0xd15c8c2`；flue 调用点 `0x278a938`（`e893043b00`，上下文 `488d0d88be9e0c`，后随指令与 26540 相同）；Weixin 摘要比较调用点 `0xb52ef0`（原比较函数 `0x21f9d0`，由旧版函数字节指纹定位）；代码洞 `0x72878b0`（`.text` 内 0xCC 填充区）；实际/清单摘要 `089ed2e22e14622e61ec65901066e628` / `1d5d3bd8633126b5abb2c4e1c72da51a`。
- 事务回执改为按规格算法记录 `before` / `after` 与 `algorithm`；备份、候选、写前写后校验均按规格算法执行。
- 验证：在 D 盘临时副本上完成 26772 的 original → basic → combo → original 与 26540 备份（combo 态）的 revert → apply 往返，全部哈希吻合、往返逐字节一致、ZIP CRC 有效；合成事务测试 43 项通过；GUI 桩件冒烟通过。**4.2.2.8 规格尚未在本机真实微信上应用验证。**

### v1.4.1（4.1.15.56 补登记官方安装包 DLL 基线）

- 问题：重装 / 降级到 4.1.15.56 后状态显示 `dll_state unknown`、`supported false`。原因是 v1.2.0 的 25799 白名单记录的是当年本机修改过的 `Weixin.dll`（`2f43ada7…`），官方安装包的 DLL（`f1c016ed…`）摘要不同。
- 核实：当前官方 DLL 的 `.text` 节表（RVA `0x1000` / 原始偏移 `0x400` / 原始大小 `0x771c200` / 虚拟大小 `0x771c0f7`）、比较调用点 `0xb3cc29` 的原始指令 `e8622a6fff`、代码洞 `0x771d100` 的 0xCC 填充区全部与 25799 规格一致；离线派生组合 SHA-1 为 `ddbbb351…`，往返转换逐字节可逆。
- 规格表允许每个状态登记多条可识别基线：25799 主程序的 `original` / `combo` 各登记本机修改基线与官方安装包基线两条。事务回执的 `after` 改为由实际派生结果回填，但必须落在该状态已登记的组合哈希集合内，否则拒写。
- 新增回归测试：多基线时回执记录实际 `before` / `after` 并支持往返还原；派生结果不在登记集合时拒绝且目标文件不变。

## 原理

### 划线开关

公众号文章在微信内置浏览器 RadiumWMPF 中运行，运行时原生注入：

```js
WeixinJSBridge.support_mp_underline = true;
```

文章模块初始化时读取此标志。Windows 侧把它设为假值可关闭划线评论能力；修改页面 DOM / CSS 无法可靠关闭该能力。组件包中将 UTF-16LE 的 `true` 等长替换为 `null`，各 8 字节。`false` 是 5 字符，会破坏等长约束，不能使用。

### 组件完整性校验

本机 `RadiumWMPF.bin` 是含 stored 条目的 ZIP，开关落在 `runtime/flue.dll` 中。修改后需区分三层信息：

| 层 | 修改后的状态 | 处理方式 |
|---|---|---|
| ZIP CRC32 | 条目数据改变后失配 | 重算本地头与中央目录两处 CRC |
| 清单 MD5 与签名 | flue 实际摘要不再等于签名清单 | 保留清单原文，只对指定摘要对作定向比较处理 |
| flue Authenticode | 签名覆盖数据改变后摘要失配 | 不恢复官方签名；调整组件校验初始化调用 |

无法用腾讯私钥重新签名，与能否通过其他文件修改保持本机功能正常，是两个不同问题。早期“改文件无法消除弹窗”的结论已由本机后续验证纠正。

### 网页故障链与组合修改

仅跳过 `ComponentVerification::Initialize` 后，用户实测弹窗消失，但网页仍会故障。动态捕获显示新网页进程在 `flue.dll+0x14bfd8f` 的 ICU 初始化失败路径断点退出，`icudtl.dat` 同时处于 `STATUS_DELETE_PENDING`；旧进程仍持有文件，新进程无法打开。其他 pak 也出现待删除。

ETW 观察到微信组件线程以包含 `FILE_DELETE_ON_CLOSE` 的选项批量打开资源。这支持组件清理参与故障链，但没有逐请求关联全部完成状态，也未捕获当次清理的完整校验调用栈；不能仅凭签名失配或 `WinVerifyTrust` 导入断言唯一根因。

最终组合包含：

1. `true → null` 及 ZIP CRC 修复。
2. flue 初始化调用改为 5 个 NOP：4.2.1.57 / 26540 为 RVA `0x27784f8`（文件偏移 `0x2777af8`，目标 RVA `0x2b0a2b0`）；4.2.2.8 / 26772 为文件偏移 `0x278a938`（`e893043b00`，目标 RVA `0x2b3add0`）。
3. Weixin 的单个摘要比较调用转向 `.text` 内的 0xCC 填充区：26540 为 RVA `0xb1e220` → 洞 `0x7bf4500`，只接受 `753731c66f5d4e67ccd3c96285dc315b` / `ea7a48ec4f2f071dae84b53128037717` 这一对，其他输入回原比较函数 RVA `0x1ffa30`；26772 为 RVA `0xb52ef0` → 洞 `0x72878b0`，只接受 `089ed2e22e14622e61ec65901066e628` / `1d5d3bd8633126b5abb2c4e1c72da51a` 这一对，其他输入回原比较函数 RVA `0x21f9d0`（由旧版比较函数字节指纹在 194 MB 主程序里唯一命中）。

直接修改清单 MD5 的实验使内置浏览器不可用，已撤销；新版保留签名清单原文。不禁用全局删除，不跳过整个主程序组件验证。官方数字签名仍不恢复。

## 微信更新后怎么办

更新可能覆盖组件包、主程序或两者。未知摘要会拒绝修改，**不要套用旧 DLL、偏移或强行绕过白名单**。多版本规格表意味着适配新版只需**追加**一个规格，已有规格保留，旧版本仍可继续使用同一工具。

新增规格的最小流程（可复用 `scripts/recon` 与临时推导脚本）：

1. 在组件包条目内找唯一 UTF-16LE 字面量 `support_mp_underline = true`；在 flue 内沿 `4c89e9e8??` 之后的结构找初始化调用点（`lea rcx` + `call rel32` + `mov r9,r13` + `call`），核对调用前后字节。
2. 用旧版比较函数的机器码字节（不含 rel32 的片段）做锚点，在新 `Weixin.dll` 中定位比较函数 RVA，再找上下文与旧版一致的单个摘要比较调用点；在 `.text` 中找 ≥0x100 的 0xCC 填充区作为代码洞（若在原始 vsize 之外再相应上调 `.text` VirtualSize 到对齐值）。
3. 新 `ACTUAL` = 写好字面量与 NOP 后 flue.dll 的 MD5；`EXPECTED` = 新组件包 `file_component.xml` 中 `runtime\flue.dll` 的 MD5。
4. 在临时副本上用新规格参数跑 original → basic → combo → original 往返，把三文件各状态哈希填入 `SPECS`；重跑 `scripts/combo_test.py` 与临时集成往返后再发布。

自动升级后的恢复能力不在当前版本保证范围内。

## 构建与测试

源码启动需 Python 3.8+ 并带 tkinter；构建推荐 Python 3.12，依赖见 `requirements-build.txt`。构建脚本兼容 Windows PowerShell 5.1，正文仅 ASCII。

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

可通过 `-PythonPath` 指定带 tkinter 的 Python，通过 `-BuildEnv` 指定隔离构建环境。默认位于 `%USERPROFILE%\.workbuddy\binaries\python\envs\wx-release312`。脚本依次安装依赖、静态检查、事务测试、GUI 桩件冒烟、生成图标、打包，并生成英文 / 中文名 exe。

```bat
python scripts\combo_test.py
python scripts\gui_smoketest.py
python scripts\zip_crc_test.py
```

事务测试涵盖运行中拒绝、未知基线拒绝、写入失败回滚等边界。真实文件测试使用工作区副本，不包含在公开仓库；GUI 冒烟以桩件替换 tkinter，不弹窗口。

## 项目结构

```
src/wx_underline_switch.py   GUI / CLI、目标定位、离线扫描和 CRC helpers
src/offline_combo.py         严格白名单、组合变换、缓存同步与事务回滚
scripts/combo_test.py        组合事务回归测试
scripts/gui_smoketest.py     GUI 桩件冒烟
scripts/zip_crc_test.py      ZIP CRC 离线自检
build.ps1                   单文件 exe 构建
scripts/recon/              早期只读侦察工具
```

## 已知限制

- 仅 Windows；iOS / Android 使用独立通路，本工具不能关闭移动端划线。
- 关闭的是整套划线评论能力，点击讨论面板也会失效。
- 不提供通用微信版本支持或自动更新补丁。
- 不删除异常资源目录；已有缓存损坏时需按备份和日志另行处理。
- Tk 8.6 的 per-monitor 动态 DPI 切换有限，系统缩放改变后需重启工具。

## License

MITNC-1.0 — see [LICENSE](LICENSE).
