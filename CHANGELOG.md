# Changelog

## 1.2.1 (2026-12-20)

- 队列路径迁移收尾：relayhand.md 夜跑 delta 3、md-project-manager SKILL.md「夜跑结果晨间同步」与其面板模板中的 `~/.cc-connect/night-queue*.json` 全部改为 `~/.orca/bots/bot/data/night-queue*.json`（2026-12-14 夜跑系统迁入 Orca 大总管 bot home，旧路径已废；12-20 实测旧路径仍在误导登记，致当晚棒落错账本，靠人工搬账补救）

## 1.2.0 (2026-12-01)

- relayhand 模板增可选节「Done criteria (contract) 完成标准（合同）」+ 写作纪律 #11：合同行须第三方可判、写量化门槛、禁形容词，下一会话不得口头声称完成
- 新增「Goal mode 带目标开工」【Claude Code 增强】：触发词 goal/目标 → Step 4 文件版输出整体替换为单块 /goal 粘贴框（粘贴即设目标+自动验收+兜底轮数一体）；含官方机制五条、宿主检查与降级句（原生 /goal 文档：code.claude.com/docs/en/goal，2026-12 查证）；Step 4 goal gate 指针化（避免 /goal 块与普通 prompt 拼一条失效——命令仅在消息开头被识别）；写作纪律 #12：goal 条件行三必带（棒路径+对账 / "对话中出现证据原文"句式 / 兜底轮数），禁写免审批措辞
- 夜跑变体增强：触发词扩为"今晚跑/夜跑/值夜班/晚上跑"；与 goal 双触发时追发 headless 工人命令 `claude -p "/goal …" --output-format stream-json --verbose`（官方文档明示不加 stream-json 长循环看似卡死）
- frontmatter argument-hint 扩充；Distribution notes【Claude Code 增强】层补全条目
- Step 0 更新检查增**防倒灌条款**：先判哪侧更新再同步——本地副本含上游没有的内容时视为本地领先（"项目会话先迭代、市场仓后推送"的常态窗口），跳过不覆盖；仓版与 ~/.claude raw 安装副本两处同步改写
- universal/relayhand.md 同步通用核心子集：合同节 + 纪律 #11 + 夜跑触发词扩充（Goal mode / 纪律 #12 / delta 5 属增强层，不进通用版）；双语门面触发说明同步订正

## 1.1.0 (2026-11-26)

- relayhand 夜跑变体（opt-in 触发词"今晚跑/夜跑"）：持久接力棒 `<work_dir>/docs/relayhand/night-<YYYYMMDD-HHmm>.md`、夜跑头（完成标准/敏感操作白名单（动作+对象粒度）/问题政策固定文案/结果哨兵契约 status·done_criteria·questions_path）、【cc-connect 增强】night-queue.json 入队与关机预授权询问；普通交接行为不变
- 分发链收敛：合辑为 relayhand 唯一正本；`universal/relayhand.md` 迁入本仓并同步夜跑通用核心层；门面 universal 指针改指本仓（单仓降级为镜像）
- 恢复【Claude Code 增强】知识库日志步骤（默认跳过，"入库/记日志"触发）

## 1.0.0 (2026-09-22)

- 首版发布：合辑插件 yanlin-skills
- 收编：relayhand 命令（会话接力）、md-project-manager 技能（Markdown 项目管理）
