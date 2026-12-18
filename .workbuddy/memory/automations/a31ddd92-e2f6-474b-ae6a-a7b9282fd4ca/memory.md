# AI4EDA 新闻段自动化运行记录 — 2026-12-18

## 2026-12-18 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡）→ 各追加 1 新闻卡（共 5 卡）并更新 subtitle；papers/index 跳转已指 12-18，无需重做。
- 收录 1 条行业动态：Cadence 12-17 官方新闻稿（newsroom.cadence.com 200 + 标题/日期/正文全部数字逐项比对 + 去重 + 非 arXiv/征稿）——瑞萨对 InnoStack/ChipStack/ViraStack 三大 AI Super Agent 跨 8 部门 119 用例评估，工程投入 6,153→398 小时（时间加权 -94%，91 用例降幅 ≥80%），RTL 升级 2~3 天→<30 分钟、最高 10× 生产率；厂商与客户评估口径，非独立基准。
- 排除：传智驿芯 AI EDA 总部签约（地方落地稿无产品细节）、Synopsys 回购授权与 10-K 风险（非产品公告）、Siemens Mendix（非 EDA）、SE Blog Review 12-16（观点）、兆易创新 GD32 DevSuite / 嘉立创×爱芯元智（MCU/板级）、概伦/华大九天减持（资本变动）。
- 计数：manifest.news 272→273、dates[12-18].count 4→5、lastUpdate 维持 12-18；新闻页卡片 214→215、TOC 94→95；JSON totalItems 231→232、lastUpdate→12-18；cutoffDate 维持 2026-05-08。
- 提交：显式路径 git add（5 文件，无 git add .）→ 单次增量 commit 65ee90f → push origin/main 成功。全程约 6 分钟未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-17

## 2026-12-17 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡）→ 各追加 1 新闻卡（共 5 卡）并更新 subtitle；papers/index 跳转已指 12-17，无需重做。
- 收录 1 条行业动态（美通社官方稿 prnasia.com HTTP 200 + Yahoo Finance 英文稿，标题/日期 2026-12-17 08:00/正文逐项比对 + 去重 + 非 arXiv/征稿）：芯原股份推出 ZSPAgent——面向第五代 ZSP DSP IP 的 AI 代码生成/优化智能体，LLM + DSP 架构知识库（指令集/流水线/硬件资源/优化技术），自然语言或参考 C 函数→优化 ZSP DSP 代码且指令可追溯文档，LLM-agnostic 支持客户自有基础设施部署；生成→优化→验证闭环：ZView 工具链编译 + 逐位一致性验证 + 周期精确仿真，同一参考实现可适配多款 ZSP 核。
- 排除：Synopsys CES 2027 官方稿（news.synopsys.com 200，内容以汽车/物理 AI 仿真展示为主、AI4EDA 实质薄，依「宁可+0~1条」舍弃）；GPT-Synopsys 专用模型稿（eepw/新浪 12-16，为 12-01/11-19 已收事件复盘）；Rapidus Raads（SEMICON Japan 2025 旧事件 + 7 月 Cadence 合作，非新事件）；WIR#168（404）、Cadence 新闻页（403）、Siemens EDA press（404）；Anthropic×Arm MHS（智能体硬件标准非 EDA）、海光 DCU-4G（AI 算力芯片非 EDA）。
- 计数：manifest.news 271→272、dates[12-17].count 4→5、lastUpdate 维持 12-17；新闻页卡片 213→214、TOC 93→94；JSON totalItems 230→231、lastUpdate→12-17；cutoffDate 维持 2026-05-08（仅追加，12 条 legacy 旧条目保留未动）。
- 提交：显式路径 git add（5 文件，无 git add .）→ 单次增量 commit 4dce14b → push origin/main 成功。全程约 8 分钟未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-16

## 2026-12-16 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡）→ 各追加 1 新闻卡（共 5 卡），subtitle 更新；papers/index 跳转已指 12-16，无需重做。
- 收录 1 条行业动态（官方新闻页 curl HTTP 200 + 标题/日期比对 + 官方 IR 新闻稿 WebFetch 全文逐项比对 + 去重 + 非 arXiv/征稿）：Silvaco 12-15 @ IEDM 2026 官宣为 FTCO 多物理场制造平台引入 AI 智能体——经基于 MCP 的 Victory Relay 服务器接入 Victory 仿真工具，知识问答/仿真设置审查/逆向设计优化三类能力，代理模型实时给物理结果，Micron 自 2023 用于工艺与良率，2027-01 底随 2027 baseline GA。核验说明：silvaco.com 新闻页 curl 200（verify_sources 亦 200）但正文为 stub，investors.silvaco.com IR 页 WebFetch 全文核验一致、curl 被 WAF 403/超时（非 404）。
- 排除：WIR#168（未出）、Synopsys Sentaurus II（12-11 已收）、合见工软 UDA3.0 / AI 智能体成新 IP（12-14 已收/观点文）、AI4Chip 研判与 vlsi.kr 验证边界（观点）、BSPDN EDA 出口管制（政策非公司产品动态）、Cadence/NVIDIA Level-5 智能体（视频号无法核验 URL）、Cadence ChipStack 第三方评测（观点）、NVIDIA 对华停供芯片/苹果 Mac mini（非 EDA）。
- 计数：manifest.news 270→271、dates[12-16].count 4→5、lastUpdate→12-16；新闻页卡片 212→213、TOC 92→93；JSON totalItems 229→230、lastUpdate→12-16；cutoffDate 维持 2026-05-08。
- 提交：显式路径 git add（5 文件，无 git add .）→ 2 次增量 commit 756f5a7 / f48344a → push origin/main 成功。全程约 9 分钟未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-15

## 2026-12-15 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段未落盘）→ 新建仅含 1 新闻卡的两页，并把 papers/index 跳转改指 12-15。
- 收录 1 条行业动态（URL HTTP 200 + 正文逐项比对 + 去重 + 非 arXiv/征稿）：新思科技（Synopsys）官宣 Agentic AI Lab 实战训练营（电子工程专辑 12-14 11:43）——12-23~29 北京/深圳两地，AgentEngineer + Autopilot 长时程智能体产品组合落地 DE/DV/DI/Signoff/AMS 五大领域，讲解+Demo+Hands-on；与 12-01 GTC DC / 9-28 平台发布为不同事件。核验说明：verify_sources.sh HEAD 请求被站点 WAF 拦截返回 000、curl 后续请求限流超时，均非 404；以 curl 带 UA 首次 200 与 WebFetch 完整正文为准。
- 排除：Synopsys 官方新闻稿最新仅 12-10 Sentaurus II（已收）、WIR#168（404）/SemiEngineering 最新为技术访谈与 12-15 论文汇总、海光 DCU-4G（AI 算力芯片硬件非 EDA）、technewsreel 二手聚合稿正文无法核验、国产 EDA 融资/合见工软 UDA3.0 均为已收事件复盘。
- 计数：manifest.news 269→270、dates 插入 12-15(count=1)、lastUpdate→12-15；新闻页卡片 211→212、TOC 91→92；JSON totalItems 228→229；cutoffDate 维持 2026-05-08。
- 提交：显式路径 git add（6 文件，无 git add .）→ 单次增量 commit fb173fc → push origin/main 成功。全程约 6 分钟未触发超时截断；联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-14

## 2026-12-14 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡）→ 各追加 2 新闻卡（共 6 卡），subtitle 更新；papers/index 跳转已指 12-14，无需重做。
- 收录 2 条行业动态，均 URL HTTP 200 + 页面正文逐项比对 + 去重 + 非 arXiv/征稿：① 合见工软 UDA 3.0「数字员工小组·Agent Manager」（财经网 12-14 09:28，200）——Router/Worker 多智能体调度、事件驱动 + Watchdog、11 Agent 跑通 16 位单周期 CPU 核、失败后读日志/拉波形/改 RTL/重跑、交付 RTL/TB/SVA/证据链/覆盖率(>95% 演示目标)/Lint/Formal/PPA、本地与 Git Worktree 双模式；此前记忆仅有 UDA 2.0，属新版本动态。② ChipAgents×eMemory NeoFuse NVM IP 智能体验证部署（SemiEngineering 12-09 原文，200）——10 份手册 120 图表零不一致、注入 15 处错误全检出零误报、100 份生产手册查出 5 处问题、UVM pattern +近 20%、4 天→5 小时约 40×。
- 排除：SemiEngineering WIR #168/#169（404）、Agentic AI Accelerates Test And Data Analytics（观点/分析非公告）、VerifAI TestGuru（二手聚合且投资人表述可疑）、Synopsys Sentaurus II / 财报电话会二次稿、LongCore AI、华大九天旧事件复盘、英诺达专访（观点）。
- 计数：manifest.news 267→269、dates[12-14].count 4→6；新闻页卡片 209→211、TOC 89→91；JSON totalItems 226→228、lastUpdate→12-14；cutoffDate 维持 2026-05-08。
- 提交：显式路径 git add（无 git add .）→ 逐条增量 commit 4a59b94 / 860ff88 → push origin/main 成功。约 14 分钟完成，未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-11

## 2026-12-11 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（2 论文卡）→ 各追加 2 新闻卡（共 4 卡），subtitle 更新；papers/index 跳转已指 12-11，无需重做。
- 收录 2 条行业动态，均 URL HTTP 200 + 正文逐项比对 + 去重 + 非 arXiv/征稿：① Synopsys 12-10 官方发布 Sentaurus II 下一代 TCAD（Ansys 多物理场 + 物理 AI 代理模型 + Autopilot 智能体工作流 + GPU；100× 设计空间、10× 提速、数天→数小时，news.synopsys.com 200）；② SemiEngineering WIR #167（12-11 发布，datePublished 核实）——Advantest Grace Blackwell 边缘 AI 测试平台/智能体工作流、Rapidus AI 数字孪生、Siemens CAD/CAM 开放 MCP 与领域智能体（已与单独收录的 Sentaurus II / PowerVeris 去重）。
- 排除：TU/e 类脑芯片（高校研究非公司动态）、Siemens Designcenter 工业 CAD 稿（非芯片 EDA）、Cognichip 融资旧事件复盘、Cadence RTL 第三方评论（10-12 已收）。
- 计数：manifest.news 265→267、dates[12-11].count 2→4；新闻页卡片 207→209、TOC 87→89；JSON totalItems 224→226、lastUpdate→12-11；cutoffDate 维持 2026-05-08。
- 提交：显式路径 git add（无 git add .）→ 逐条增量 commit 7607882 / 54b46fe → push origin/main 成功。约 13 分钟完成，未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-10

## 2026-12-10 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段尚未落盘）→ 新建仅含新闻的 date/latest 页（各 2 卡），papers/index 跳转补指 12-10。
- 收录 2 条行业动态，均 URL HTTP 200 + 页面正文逐项比对 + 去重 + 非 arXiv/征稿：① LongCore AI 天使轮融资（梅花创投领投、金额未披露，四大芯片设计 Agent 集群 + NPU/GPU IP，智通财经 12-10 稿 200）；② Gaonchips×Nable 闭网 EDA AI 智能体（NVIDIA GPU 内部服务器、验证/调试/报告一周→1 小时、工程师复核门控，THE ELEC 12-08 原文 200）。
- 排除：SemiEngineering 测试分析文（观点非公告）与 WIR#168/169（404）、西门子高管专访（观点/旧数据）、嘉立创 CLI 与 Synopsys Q4 二次解读（已收录同事件）。
- 计数：manifest.news 263→265、dates[12-10].count=2；新闻页卡片 205→207、TOC 85→87；JSON totalItems 222→224、lastUpdate→12-10；180 天 cutoffDate 维持 2026-05-08（仅追加）。
- 提交：显式路径 git add（无 git add .）→ 逐条增量 commit 853953b / 89f82d1 → push origin/main 成功。约 18 分钟完成，未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-09

## 2026-12-09 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡）→ 各追加 2 新闻卡（共 6 卡），subtitle 更新；papers/index 跳转已指 12-09，无需重做。
- 新增 2 条行业动态，均 URL HTTP 200 + 页面正文逐项比对 + 去重，非 arXiv/征稿：① Synopsys 官方 FY2026 Q4 财报（Q4 营收 $26.12 亿、全年 $97.74 亿 +39%、backlog 约 $140 亿环比 +$30 亿、Ansys 贡献 $30.30 亿、GAAP Q4 净利 $1.62 亿；news.synopsys.com 官方页 200）；② Cognichip×Macnica 日本总代理协议，ACI Enterprise 12-08 起在日独家销售、Altima 提供日语 PoC/部署选型/培训、40+ 客户项目、SOC 2 Type II（macnica.co.jp 官方日文新闻稿 200）。
- 排除：SemiEngineering WIR#167/#168 均 404；中证网 EDA 整合潮与华大九天创业故事为旧事件复盘；网易国产 AI EDA 汇总与腾讯华大九天故事为已收录事件二手稿；嘉立创 CLI 12-08 已收；Synopsys 财报电话会二次解读为同事件。
- 计数：manifest.news 261→263、dates[12-09].count 4→6；新闻页卡片 203→205、TOC 83→85；JSON totalItems 220→222、lastUpdate→12-09；180 天 cutoffDate 维持 2026-05-08（仅追加）。
- 提交：显式路径 git add（5 文件，无 git add .）→ 逐条增量 commit b7bdb38 / b46c449 → push origin main 均成功。全程约 3 分钟，未触发超时截断；联网正常，无幻觉。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。

---
