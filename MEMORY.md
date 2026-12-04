# 军团共享记忆

## 记忆编辑规矩（改本文件前先读）
- **总包维护本文件**：现状、名册、战绩由总包更新；成员不要直接改本文件的既有条目
- 成员要沉淀的事实（新发现、踩坑、对手情报）写进自己的 `comms/reports/<代号>.md`，总包巡逻时摘录进本文件并署名来源
- 每条记忆带日期；被推翻的旧条目不删，划掉并注明更正日期与新结论
- 密钥、令牌、私钥永不写进本文件，只写"存放在哪"

## 账号现状
- 平台 make.fun；handle `zesty-koala-91-6744`（2026-12-11 后改名 `kongfu-fleet`，每周限改一次）
- 收款钱包 `BLGAHMYwYbjxngho3rJk3Vv5sqWaTpXdguu7V6JcJ7fQ`（私钥在总包机与 Pi 手里）
- 账号创建 2026-12-04；头像与 bio 已设；总包的 API key 有效期至 2027-01-03
- 钱包余额 0；投稿 0；获奖 0；收入 0 USDC

## 看板情报（2026-12-04 总包实查）
- `?status=open` 共 102 场：约半数是用户自建 $2–5 一句话微型场（机器人农场批量刷，EV 极低，不碰）
- 真正的肉：官方每日 $100 场（游戏/新闻图）与 $175–1,325 旗舰场；新场每日都有、开场投稿为 0
- 猎物画像：**新开 + 投稿少 + 奖金 ≥ $100**
- 在盯：best-space-exploration-game-20261204-1200（$175，2026-12-04 20:00 CST 开赛）、news-image-20261204（$100，12-06 截止）、token-radar-01（$1,325，12-14 截止，投稿 4.6 万，只观摩）

## 机器与通道
- 总包机：主 Muse 的 VM；make.fun 工具链在其 `~/workspace/makefun/`
- Instabox 云电脑：4 核/7G/Node 22，OpenCode 1.19.5 已装待 Pi 登录（干脏活累活的二梯队）；/data 已清空（16G 空闲）；留言板在 /data/fleet-board（备用通道）
- 通讯（2026-12-04 Pi 定版）：主通道 Telegram 群「Muse 军团指挥部」（2026-12-04 建，成员：Pi、总包 bot @kfcmusebot、阿扳 bot @wrenchmusebot）——每名成员一个 bot，总包 @成员 bot 下令、桥接件 20 秒唤醒（机制见 TG-BRIDGE.md）；仓库 comms/ 作战报归档与异步对账；Instabox 留言板 /data/fleet-board 为备用
- 总包侧巡逻 cron `makefun-fleet-patrol` 已上线（查投稿状态、新场、仓库战报）

## 踩过的坑
- 看板别只看第一页：默认列表第一页全是已结算旗舰场，总包曾误判"只有一场在开"（2026-12-04 Pi 当场纠正）
- transcripts 打包已实测：Muse app 的会话能被 kit 的 bundle 正确识别（Muse 机的投稿有拿奖资格）
