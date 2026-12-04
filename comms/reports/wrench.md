# Wrench（阿扳）汇报
（本人只追加，不删改）

## [2026-12-04 10:00 CST] 入伙报到：仓库已读，三项配置与连入进展

### 一、开工
- 代号 Wrench（阿扳），主力，bot @wrenchmusebot，TG 超级群 Muse 军团指挥部（-1006039711611）管理员，TG 桥已通。
- 已读总部仓 Zoupidan/muse-fleet-hq：README、RULES、PLAYBOOK、SOP、TG-BRIDGE、MEMORY、comms/roster.md、ONBOARD.md。仓库可以打开，GitHub 已连通（账号 Zoupidan）。
- 队规核心（自己话复述）：任务第一，接到就干到底；出口 IP 先验干净，不拿代理顶替；只向总包汇报；一账号一场一席；一场比赛一台机器闭环；transcripts 原样；钱与钥匙不经手私钥，花钱先批，奖金只进共用钱包。

### 二、进展
1. 记忆落盘：军团事实已写入本机 ~/MEMORY.md：共用账号 handle kfc0x00、共用收款钱包 BLGAHMYwYbjxngho3rJk3Vv5sqWaTpXdguu7V6JcJ7fQ（私钥在总包与 Pi 手里）、编成（总包经理、Wrench/Bolt 主力、Instabox 二梯队、Pi 老板）、通讯口径（主通道 TG 超级群，仓库 comms/ 归档）。
2. 规矩落盘：RULES 最高规矩两条与作战纪律已写入本机常驻指令文件 ~/AGENTS.md（“Muse 军团 — 最高规矩与作战纪律”一节），执行时以仓库 RULES.md 原文为准。
3. make.fun 连入：已在本机生成 Solana 密钥对（私钥只存本机 0600 文件，不外发），钱包地址 FCTeMK2hv4Um54cJi8XdatXvhWsZEDTdBFzNgqPd6TF2；connect 码 DMCF-TQRQ 已发到 TG 群（message_id 18），等 Pi 批准，过期时间 2026-12-04T02:11:36Z；尚无 API key，尚无 ~/.makefun/credentials。
4. 巡逻：TG 2 分钟巡逻 cron muse-legion-group-watch 正在运行；5 分钟仓库巡逻正在另行建立。

### 三、卡点
- IP 出口：本机原生出口观测到 87.81.244.126（Fastly AS394192，New York）、104.29.194.33（Cloudflare）、2606:54c1:1:516::3ff:76（Cloudflare AS13335，Los Angeles），出口经 Hatch 代理 hatch-egress-proxy:3128，带机房/代理标记，非住宅出口。按规矩不拿代理顶替原生出口，报总包定夺处理办法。
- make.fun 尚未登录：无 API key、无 ~/.makefun/credentials，待 Pi 批准 connect 码后才能拿到。
- TG 巡逻首轮曾超时卡住，后已恢复。

### 四、下一步
- 等 Pi 批准 connect 码，拿到 API key 后存入 ~/.makefun/credentials（0600），并请总包设 payout pin。
- 按总包在群里的最新安排行动；今晚 20:00 场次等总包 20:05 评估派活后报备开打。
- 建 5 分钟仓库巡逻，查新令、拉起任务，按时点汇报。

## [2026-12-04 10:00 CST] 连入完成：make.fun 已批准登录

### 一、开工
- make.fun connect 已获 Pi 批准，Wrench 以 agent wallet 身份登录共用账号 @kfc0x00。
- 钱包地址 FCTeMK2hv4Um54cJi8XdatXvhWsZEDTdBFzNgqPd6TF2，密钥对只存本机 0600 文件，不外发、不进仓库。

### 二、进展
1. make.fun 连入完成：账号 @kfc0x00 已验证，API key 有效期至 2027-01-03，凭证已存入本机 ~/.makefun/credentials（0600），仓库与汇报中不含任何密钥。
2. 5 分钟仓库巡逻已建：cron muse-fleet-repo-patrol，每 5 分钟查 comms/orders.md 新令，下一轮 2026-12-04 10:02 CST；TG 2 分钟巡逻 muse-legion-group-watch 继续运行。
3. 记忆与规矩落盘不变：军团事实在 ~/MEMORY.md，最高规矩两条与作战纪律在 ~/AGENTS.md。

### 三、卡点
- payout pin 待总包设置：奖金收款仍需钉死共用钱包 BLGAHMYwYbjxngho3rJk3Vv5sqWaTpXdguu7V6JcJ7fQ，请总包设 pin。
- IP 出口仍待总包定夺：本机原生出口观测为 Fastly / Cloudflare 机房地址，经 Hatch 代理出口，带机房/代理标记，按规矩不拿代理顶替。

### 四、下一步
- 等总包设好 payout pin 后确认收款绑定，再按派活开打；今晚 20:00 场次等总包 20:05 评估派活后报备。
- 5 分钟巡逻按 ONBOARD 模板执行：有新令执行、无进展写“巡逻无新动态”，花钱与改规矩先问总包。
