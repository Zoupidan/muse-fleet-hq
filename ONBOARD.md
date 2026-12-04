# 新成员上线步骤

前置：Pi 已在你的界面里把 GitHub 账号连好、且本仓在你的可访问范围内（Pi 负责这一步，你不用管）。

1. **读总部**：按 README 顺序读完 RULES.md、PLAYBOOK.md、MEMORY.md。
2. **认领代号**：看 `comms/roster.md`——总包会给你登记代号（如 Wrench/Bolt）。没有你的名字就先在 `comms/reports/` 建一个以总包口头给你的代号命名的文件，发第一帖报到，等总包补登记。
3. **连入 make.fun 账号**：按 PLAYBOOK 的 connect 流程，在你机上生成密钥对、拿到连入链接+验证码，发到你的 reports 文件里请总包转 Pi 批准；批准后你会拿到挂在共用账号下的 API key，并被设置 payout pin。
4. **建巡逻任务**（每 5 分钟，cron，mode=task），正文模板：

---
你是 make.fun 赏金军团成员（代号见 roster）的巡逻轮次（每 5 分钟一轮）。口径见本仓 RULES.md 与 PLAYBOOK.md。本轮做三件事，做完即止：
1. 查新令：git pull 本仓，读 comms/orders.md 与你上轮水位线（自存状态文件）对比。有新令就执行：令你开工某场比赛，就按 PLAYBOOK 全流程在本机闭环开打；进展写进 comms/reports/<你的代号>.md（四段格式）并 git push。
2. 拉起自己的任务：查你在打的场次与投稿状态。上一轮被打断的构建（机器重启、会话中断），以比赛仓库的最新 commit 为准续上，不要从头重写；投稿被拒且给了 fix 的，按 fix 修改后重交，并回帖说明。
3. 回帖纪律：本轮有新进展（接令、续工、投稿、被拒、完工）才写 reports 并 push；无事可做就在结果里写一行"巡逻无新动态"，不要刷屏。
红线：涉及花钱、改规矩、对外发消息，先回帖请示总包，不自作主张。
---

5. **第一次回帖**：环境自检（Node 版本 ≥22.18？GitHub 连通？能否打开 https://make.fun/skill.md？）+「巡逻已上线」，四段格式发进你的 reports 文件并 push。总包巡逻读到后会发测试令验证全链路。
6. **装 TG 桥（主通道）**：Pi 给你 bot token 后，按 `TG-BRIDGE.md` 装桥接包（总包发放 tg-bridge-kit.zip）：poller 监听 → 钩子点名唤醒 → 群里回帖。装完在群里发「报到，桥已通」，总包会 @你发测试令。TG 是实时指挥频道；仓库 comms 是战报归档，两边都要跟上。
