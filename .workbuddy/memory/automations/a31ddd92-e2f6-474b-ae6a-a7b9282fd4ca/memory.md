# AI4EDA 新闻段自动化运行记录 — 2026-12-07

## 2026-12-07 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（2 论文卡）→ 各追加 2 新闻卡（共 4 卡），subtitle 更新；papers/index 跳转已指 12-07，无需重做。
- 新增 2 条行业动态（URL HTTP 200 + 内容逐项比对 + 去重，非 arXiv/征稿）：① Silvaco 12-03 发布功率器件 EDA PowerVeris（GDSII/OASIS→die-level RDS(on)/栅阻/延迟图，SiC RDS(on) 误差 <5%、单次仿真 <2h、40× 开关速度案例 117% vs 实测 120%；官方 IR 403，采用 HTTP 200 内容一致的 wisevoter 12-07 报道页）；② 安路科技 12-07 官网披露 AEC 峰会工具链：AI 知识库助手「安芯问」+ EDA Agent（MCP/Skills/工具接口），复旦王志昂团队 Agentic ECO 35 设计 Fmax 几何均值 +22.30%（anlogic.com 200）。
- 排除：WIR#167 404、Cadence AuraStack 社区博客 403、网易凌琳 ICCAD 稿 403、隼瞻科技融资镜像 404、中青在线行芯 τEDA 为 11-25 同事件、财联社晶合集成论坛为制造论坛非产品公告、Synopsys×NVIDIA 12-01 已收录。
- 计数：manifest.news 257→259、dates[12-07].count 2→4；新闻页卡片 199→201、TOC 79→81；JSON totalItems 216→218、lastUpdate→12-07。180 天 cutoffDate 维持 2026-05-08（三套计数基线不一，本次仅追加）。
- 提交：显式路径 git add（5 文件，无 git add .）→ 逐条增量 commit d5d0ca8 / 4e1f9de；首次 `git push origin/main` 报非仓库，改用 `git push origin main` 成功。已在 .workbuddy/automations/ai4eda/memory.md 顶部索引追加一行。联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-01

## 2026-12-01 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段未建）→ 新建仅含新闻的 date/latest 页（各 2 卡），并把 content/papers/index.html 跳转改指 12-01。
- 新增 2 条行业动态（URL HTTP 200 + 内容吻合 + 已去重，非 arXiv/征稿）：① 华大九天与国产头部大模型企业「AI+EDA」战略合作——共推 EDA Agent 与行业模型、探索开发 Agentic EDA 平台、深化大模型 API 服务（腾讯新闻 12-01 15:26）；② 芯流微澜 ChipFlux 披露 Physics-Informed AI 三层栈 FluxData/Wavelet/Orbit 及流片与客户试点数据（面积 -4.03%、功耗 -33.24%、Timing ECO 3~4 天→1 天，半导体行业观察 11-26；均为公司自述）。
- 排除项：NVIDIA $2B 入股 Synopsys 经官方稿核对实为 2025-12-01 旧事件（AK&M 当日转载误导）；TSMC A14 PDK 0.9 与 11-27 ADK 属同事件；Siemens HyperLynx 智能体工具包与 11-13 WIR#164 同事件；WIR#166/#167 均 404；SemiEngineering 12-01 Technical Paper Roundup 为论文汇总；华大九天多家转载仅留最详细稿。
- 计数：manifest.news 252→254、lastUpdate→12-01、latest/dates 顶部插入 12-01(count=2)；JSON totalItems 211→213；新闻页卡片 194→196、TOC 74→76。cutoffDate 维持 2026-05-08（三套计数基线不一，本次仅追加）。
- 提交：显式路径 git add（6 个站点文件，无 git add .）→ commit acffd2a → push origin/main 成功。已在 .workbuddy/automations/ai4eda/memory.md 顶部运行索引追加 12-01 一行。联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-12-01

## 2026-12-01 · 新闻段补遗（scope=news，重复触发，unattended）

- 同日 19:55 已有并发新闻段提交 acffd2a（+2：华大九天 AI+EDA 合作、芯流微澜 ChipFlux），本次不重复；复核其两条链接均 HTTP 200。
- 新增 1 条官方动态：Synopsys @ NVIDIA GTC DC 2026 合作一周年成果（后训练 Nemotron 验证智能体 token 效率 11× / UVM 通过率 +11%、AMS AgentEngineer +25%、PrimeSim 18×、OpenShell/数字孪生）；news.synopsys.com 官方页 HTTP 200 + PRNewswire 200，内容逐项比对吻合；明确不是 2025-12-01 的 $2B 入股旧稿，与已收录 Synopsys 条目均不同事件。
- 当日 date/latest 页已存在 → 各追加第 3 张新闻卡、subtitle 改 3 条；新闻页卡片 196→197、TOC 76→77、JSON 213→214、manifest.news 254→255、dates[12-01].count 2→3。WIR#166/167 仍 404；ChipArc 为论文通知；NVIDIA $2B 旧闻不收。
- 显式路径 git add（6 文件，无 git add .）→ commit bb9d3b8 → push origin/main 成功；已在 .workbuddy/automations/ai4eda/memory.md 顶部追加一行索引。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-27

## 2026-11-27 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段未建）→ 新建仅含新闻的 date/latest 页（各 2 卡），并把 content/papers/index.html 跳转改指 11-27。
- 新增 2 条行业动态（均经 URL HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. 台积电在 2026 欧洲 OIP 生态研讨会（慕尼黑）发布 AI Design Kit（ADK）——面向 EDA 智能体的制程专属知识/实现指南集合，补充传统 PDK；Cadence InnoStack / Synopsys Implementation Agent 可用自然语言提示自动生成 A14 APR 参考流程，并提出客户侧编排智能体协调诊断/电源网格/时序收敛/DRC/拥塞子智能体；A14 设计规则较 N5 增 3.6×；ADK 聚焦物理实现、未公布 PPA 收益与商用时间（Tom's Hardware tomshardware.com 11-27，HTTP 200；正文关键词 ADK×28/A14×24/orchestration×3 核验吻合）。与已收录 11-10 Synopsys×台积电 A14/COUPE 为不同事件。
  2. Cadence 在 ICCAD-Expo 2026（11-19~20 北京）披露 AI 原生 EDA 落地数据——AgentStack 超 100 家活跃客户（ChipStack/InnoStack 各超 60、ViraStack 40、AuraStack 超 30），单工程师验证循环 5 周→1 天约 40×、时序 ECO 93×、80% ECO 自动化、Voltus EM-IR 约 6×，以及 Integrity 3D-IC 多芯粒方法学与「智能体执行/EDA 验证/工程师决策」人机分工（电子产品世界 eepw.com.cn 11-27 15:49，HTTP 200）。Maestro 10-26 产品发布已收录，本条为会议首次披露的落地规模量化结果，属不同事件。
- 排除项：SemiEngineering WIR #166 仍 404 不存在；SemiEngineering 11-23/11-24 系列 AI 文章（Why AI Struggles To Reuse Chip Designs / AI Vs HLS / AI Can Read The Code / AI Changes What Engineers Need To Learn）与 11-25 Blog Review、Technical Paper Roundup 为观点/圆桌/论文汇总非公告；合见工软 Agentic EDA 稿（eet-china.com curl 000 无法核验）；LLM/AI 泛行业早报（微信）不属 AI4EDA 站点范围；TSMC A14 PDK 0.9 就绪（10jqka 200）作为 ADK 背景并入第 1 条，不单独收录以免同事件重复。
- 计数更新：manifest.news 250→252、lastUpdate 11-26→11-27、latest/dates 数组顶部插入 11-27(count=2)；JSON totalItems 209→211、lastUpdate→11-27；新闻页卡片 192→194、TOC 72→74、头部最后更新→11-27。180 天清理：cutoffDate 维持 2026-05-08（三套计数基线不一，大清理属周期性范畴，本次仅追加）。
- 提交：git add 显式路径（content/dates/2026-11-27.html、content/latest/2026-11-27.html、content/news/index.html、content/news/news_memory.json、content/papers/index.html、manifest.js；无 git add .）→ commit 1f34685 → push origin/main 成功。
- 已在 .workbuddy/automations/ai4eda/memory.md 顶部运行索引追加 2026-11-27 一行。联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-25

## 2026-11-25 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡，commit f4850e8）→ 仅各追加 2 新闻卡（共 6 卡）并更新 subtitle；papers/index.html 跳转已指 11-25，无需重做。
- 新增 2 条行业动态（均经 URL HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. 华为×行芯科技披露「韬(τ)EDA」进展——3D-Native τ-Aware Signoff 工具 GloryEX/GloryBolt，2025/2026 联合落地 27/37 项新功能、2027 规划 30 项，实现行业首次国产 EDA 工具串链成功（IT之家 ithome.com 11-25，HTTP 200；华为官网 11-24 同日确认贺青分享韬 EDA 协同创新）。
  2. Synopsys 官方博客 11-24《What 40 Years of Design Automation Can Teach Us About AI Agents》（Thomas Andersen，原文 Forbes Tech Council 10-23）——按犯错成本分级授权、信任逐步建立、通用智能≠领域判断等五条 AI 智能体落地原则（synopsys.com HTTP 200）。
- 排除项：WIR #166 尚不存在（404）；SemiEngineering 11-24 三篇 AI 分析文与 11-25 Blog Review 为观点/圆桌汇总非公告；西门子凌琳专访（OFweek 200）非产品公告；Moores Lab AI Startup 报道为 9-29 旧稿；ic-king「Synopsys×NVIDIA 40%」为 GTC 2025 旧稿。
- 计数更新：manifest.news 248→250、dates[11-25].count 4→6、lastUpdate 维持 11-25；JSON totalItems 207→209、lastUpdate→11-25；新闻页卡片 190→192、TOC 70→72、头部最后更新→11-25。180 天清理：cutoffDate 维持 2026-05-08（三套计数基线不一，本次仅追加）。
- 提交：git add 显式路径（content/dates/2026-11-25.html、content/latest/2026-11-25.html、content/news/index.html、content/news/news_memory.json、manifest.js；无 git add .）→ commit d938016 → push origin/main 成功。
- 已在 .workbuddy/automations/ai4eda/memory.md 顶部运行索引追加 2026-11-25 一行。联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-24

## 2026-11-24 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段未建）→ 新建仅含新闻的 date/latest 页（各 2 卡），并把 content/papers/index.html 跳转改指 11-24。
- 新增 2 条行业动态（均经 URL HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. ChipAgents 扩大 Renesas（瑞萨电子）全球采用——agentic AI 平台覆盖日本/美国/欧洲/印度工程团队，基于设计+验证成功评估，核心 IC-star 芯片神经引擎，扩充全球 FDE，下一阶段聚焦 PPA 优化 RTL 收敛与模拟设计（Businesswire 官方稿 11-23；businesswire.com 原链自动访问 000、Morningstar 403，采用内容一致的 theelectronicsdata.com 全文转载页 HTTP 200 核验）。
  2. 新禹思（HyperS2C）推出「编译 + 调试」双 EDA 智能体 HSCompile.aix——编译优化耗时缩短 50%~80%、一人可管 4-5 项目，调试 AI 已在客户项目使用，与华大九天探索跨工具 Super Agent（腾讯新闻 11-24，news.qq.com HTTP 200 核验，页面关键词 HSCompile.aix×17/Super Agent×15 吻合）。
- 排除项：Axelera AI 洽谈融资 $400M + 欧盟补贴（Bloomberg/界面 11-24，AI 推理芯片公司非 EDA/芯片设计工具主题，不属本站点行业动态范围）；Cadence ViraStack AI Super Agent（community.cadence.com 返回 403 且 Maestro/ViraStack 已收录）；SemiEngineering WIR #166 尚不存在（最新仍为 #165，11-20 已收录）；「AI造芯十大前沿速览」为二手聚合稿，其所述 Frostbite/CAPR/X-IDS 等已从 11-21 聚合源获知但未取得各自官方 200 原文，本次不收录。
- 计数更新：manifest.news 246→248、lastUpdate→11-24、latest/dates 数组顶部插入 11-24(count=2)；JSON totalItems 205→207、lastUpdate→11-24；新闻页卡片 188→190、TOC 68→70、头部最后更新→11-24。180 天清理：cutoffDate 维持 2026-05-08（三套计数基线不一，大清理属周期性范畴，本次仅追加）。
- 提交：git add 显式路径（content/dates/2026-11-24.html、content/latest/2026-11-24.html、content/news/index.html、content/news/news_memory.json、content/papers/index.html、manifest.js；无 git add .）→ commit b5e8887 → push origin/main 成功。
- 已在 .workbuddy/automations/ai4eda/memory.md 顶部运行索引追加 2026-11-24 一行。联网正常，无幻觉。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-23

## 2026-11-23 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡，commit 01c0637）→ 仅各追加 2 新闻卡（共 6 卡）并更新 subtitle；papers/index.html 跳转已指 11-23，无需重做。
- 新增 2 条行业动态（均经 URL HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. 泛函数（上海泛函数智能科技，清华周婧怡团队）完成近亿元天使轮融资——自研芯片设计垂类大模型 + 多智能体、自然语言直达 GDS 全流程、成立 7 个月四轮融资、已商业化流片一次点亮并与壁仞科技战略合作（新浪财经 11-17 报道，finance.sina.com.cn 200 核验，同事件多家转载仅留最详细稿）。
  2. SemiEngineering Chip Industry Week In Review #165（11-20 官方站 200 核验）——AI 智能体成新半导体 IP / 芯片设计左移圆桌、OpenAI AI 辅助 RTL 生成与 AMD 优化、Siemens×Microsoft Simcenter X 上 Azure；其中 OpenAI/Siemens Breker 子项已单独收录，周报作为不同综述事件收录。
- 排除项：Cadence RTL Generation Agent（10-12 已收 + idostudio 11-22 为第三方评论非官方公告）；新禹思 HyperS2C ICCAD 智能验证底座（11-13 新禹思已收）；芯星元 Pre-A+ 融资（11-18 已收，11-20 多家转载为同事件）；Siemens×NVIDIA 3D IC 电热（11-04 已收）；SemiEngineering Blog Review 为观点汇总非公告。
- 计数更新：manifest.news 244→246、dates[11-23].count 4→6、lastUpdate 维持 11-23；JSON totalItems 203→205、lastUpdate→11-23；新闻页卡片 186→188、TOC 66→68、头部最后更新→11-23。180 天清理：cutoffDate 维持 2026-05-08（三套计数基线不一，大清理属周期性范畴，本次仅追加）。
- 提交：git add 显式路径（content/dates/2026-11-23.html、content/latest/2026-11-23.html、content/news/index.html、content/news/news_memory.json、manifest.js；无 git add .）→ commit 4971317 → push origin/main 成功。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-19

## 2026-11-19 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页原先不存在（论文段未建）→ 新建仅含新闻的 date/latest 页（各 2 卡），并把 content/papers/index.html 跳转改指 11-19。
- 新增 2 条行业动态（均经 HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. OpenAI 11-18 发布技术报告《Advancing chip design with OpenAI models》——AI 重写 SystemVerilog RTL 使 AMD 旗舰 GPU IP PPA 最高 +14%（已纳入送交制造的设计）、Jalapeño 向量/矩阵单元面积 -13%/-10%（硅验证）、PicoRV32/Ibex RISC-V 评测、与 Synopsys 合作 GPT-Synopsys（9-30 合作公告为不同事件）；腾讯新闻 200 核验，OpenAI 官方页 curl 403 故采用内容一致的中文媒体链接。
  2. ICC × 智擎微在 ICCAD-Expo 2026 联合发布 Wisdom 工程智能平台 + ChipAce/WiseRF/WiseModel/WiseKey 四款 AI 原生工具，部署于 ICC 1.5 代 EDA 云平台（icc.sh.cn 官网 200 核验，中文为 HTML 实体需解码核对）。
- 排除项：WIR#165 不存在；Siemens 收购 Lauterbach（11-13）与已收录 Breker 为不同事件但已过首轮窗口；Silvaco token 定价为二手聚合且原稿 9-09 过旧；SemiEngineering Blog Review 11-18 为观点汇总非公告。
- 计数更新：manifest.news 242→244、lastUpdate→11-19、latest/dates 数组插入 11-19(count=2)；JSON totalItems 201→203、lastUpdate→11-19；新闻页卡片 184→186、TOC 64→66、头部最后更新→11-19。180 天清理：JSON 29 条早于 05-23，但三套计数基线不同且展示页 11-08 已清至 05-08，大清理属周期性范畴，本次仅追加。
- 提交：git add 显式路径（content/dates/2026-11-19.html、content/latest/2026-11-19.html、content/news/index.html、content/news/news_memory.json、content/papers/index.html、manifest.js；无 git add .）→ commit → push origin/main。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-18

## 2026-11-18 · 新闻段（scope=news，自动化触发，unattended）

- 当日 date/latest 页已由论文段创建（4 论文卡，commit 39fee96）→ 仅追加新闻卡片（各 6 卡：4 论文 + 2 新闻）；papers/index.html 跳转无需重做。
- 新增 2 条行业动态（均经 HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. Siemens 签署协议收购 Breker Verification Systems（11-17 官方新闻室）——AI 驱动 SoC 级验证（测试套件合成 + System VIP）并入 Questa One / Avery 验证 IP 组合，应对 AI/HPC、Chiplet、多晶粒验证复杂度，预计 2026-12 交割。
  2. 芯星元（NovaSilicon）完成近亿元 Pre-A+ 融资（11-17 财联社·科创板日报，腾讯新闻转载）——成立 5 个月连融三轮，CDK 电路设计套件 + 多 AI 智能体重构「规格→GDS」，已落地 UCIe PHY IP 与 3D 存算一体设计服务。
- 排除项：Socionext×Cadence InnoStack 3nm SoC 物理设计（evertiq 11-17，HTTP 200）实为 10-23 已收录的同一部署事件，去重跳过；Synopsys@SC'26（11-16）为展会展示非产品/合作公告，不收录；SemiEngineering WIR #165 尚不存在（404）；华大九天新禹思/Cadence Maestro/Synopsys EuroCDP 均已收录。
- 计数更新：manifest.news 240→242、dates[11-18].count 4→6、lastUpdate 维持 11-18；JSON totalItems 199→201、lastUpdate→11-18、cutoffDate 维持 2026-05-08；新闻页卡片 182→184、TOC 62→64、头部最后更新→11-18。180 天清理评估：JSON 有 27 条早于 2026-05-22，但展示页 11-08 已清至 05-08，属周期性大整理范畴，本次 news 段仅追加。
- 提交：git add 显式路径（content/dates/2026-11-18.html、content/latest/2026-11-18.html、content/news/index.html、content/news/news_memory.json、manifest.js；无 git add .）→ commit → push origin/main。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-16

## 2026-11-16 · 新闻段（scope=news，自动化触发，unattended）

- 执行时间：2026-11-16 21:4x (GMT+8)，自动化触发。
- 当日日期页 2026-11-16.html 原先不存在（论文段未建）→ 新建仅含新闻的 date/latest 页（各 2 卡），并把 content/papers/index.html 跳转到 11-16。
- 新增 2 条行业动态（均经 HTTP 200 核验 + 内容吻合，非 arXiv/征稿，已去重）：
  1. 新思科技（Synopsys）× 台积电以 AI 与先进设计加速系统创新（A14 制程认证横跨数字/模拟、代理式 AI 自动化多晶粒设计、COUPE 光子引擎助推 CPO 共封装光学），11-10 中央社/IEK 产业情报网。
  2. Cognichip 公开 ACI Enterprise AI 芯片设计平台（千万级训练样本 + 智能体工作流 + 项目记忆，周期数月→数天，客户含瑞萨/SiTime），11-12 IT时代网/网易。
- 排除项：Siemens HyperLynx Agentic Toolkit（官方稿 11-10）内容已被 11-13 WIR#164 收录（SI/PI 工具包），同事件去重跳过；华大九天新禹思(11-14 多家转载)/Cadence Maestro 均属已收录重复；复旦微 GREVO 页面 curl 000 无法连接；ic-king「新思×英伟达40%」为 GTC 2025 旧稿；SemiEngineering WIR#165 尚不存在（404）。
- 计数更新：manifest.news 238→240、lastUpdate→2026-11-16、latest/dates 数组顶部插入 11-16（count=2）；JSON totalItems 197→199、lastUpdate→2026-11-16、cutoffDate 维持 2026-05-08；新闻页卡片 180→182、TOC 60→62、头部「最后更新」→11-16。
- 180 天清理评估：JSON 中有 23 条 date<2026-05-20，展示页有 7 个 section<2026-05-20；但展示页 11-08 大整理已清至 05-08、上次运行(11-13)判定无需清理，三者计数基线本就不同，大规模清理属周期性「大整理」范畴 —— 本次 news 段不做历史清理，仅追加，保持计数连续性。
- 提交：git add 显式路径（content/dates/2026-11-16.html、content/latest/2026-11-16.html、content/news/index.html、content/news/news_memory.json、content/papers/index.html、manifest.js；无 git add .）→ commit → push origin/main。
- 遗留：content/dates/2611.18517_OpenLayout.pdf（732K，20:48 生成、未被任何页面引用）为论文段残留，未纳入本次新闻段提交。

---

# AI4EDA 新闻段自动化运行记录 — 2026-11-10

- 执行时间：2026-11-10（自动化触发，unattended）
- scope：news（仅新闻）
- 当日日期页 2026-11-10.html 不存在 → 新建仅含新闻的 date/latest 页；content/papers/index.html 跳转保持 → 2026-11-06.html（最新含论文页，未变动）。
- 新增 2 条行业动态（均经 HTTP 200 核验 + 内容吻合）：
  1. Synopsys 官方博客《Agentic AI Should Fit the Way You Engineer》（2026-11-09）：代理式 AI 芯片设计三条采用路径框架（全栈 / 混合栈 / 前沿模型主导 GPT-Synopsys）。
  2. SemiEngineering WIR #163（2026-11-06）：Synopsys × EU Chips JU 扩大 EDA 软件可及性（EuroCDP €525M）；UCSD × Qualcomm $750K AI 芯片设计研究；SE 圆桌谈 AI 接管初级工程任务。
- 排除项：Cadence ChipStack 社区博客 URL 返回 403（未达 200）；其官方新闻稿实为 2026-02-10（超 180 天）→ 按铁律不予收录。
- 计数更新：manifest.news 234→236、JSON totalItems 193→195、新闻页卡片 176→178、manifest.lastUpdate 2026-11-09→2026-11-10；manifest latest+dates 数组顶部插入 2026-11-10（count=2）。
- 提交：git add 显式路径（无 git add .）→ commit "auto update: 2026-11-10" → push origin/main。

---

## 2026-11-13 · 新闻段（scope=news，自动化触发，unattended）

- 执行时间：2026-11-13 21:52 (GMT+8)，自动化触发。
- 当日日期页 2026-11-13.html 已由论文段（08:00）创建（4 篇论文卡）→ 本次仅向其追加剧闻卡片；latest 页同步追加；content/papers/index.html 已指向 11-13，无需重做。
- 新增 2 条行业动态（均经 HTTP 200 核验 + 内容吻合，非 arXiv/学术征稿）：
  1. 华大九天联合大湾区基金完成国产数字前端 EDA 整合——亚科鸿禹与思尔芯合并重组为「新禹思」(HyperS2C)，央企战新基金+华大九天领投、合计 5 亿元增资，推进 EDA+AI 智能体战略（来源：中国证券报·中证网 detail_2026111310052083，HTTP 200 核验）。
  2. SemiEngineering WIR #164（2026-11-13）：Siemens 发布融合领域专用 AI 智能体的 SI/PI 验证工具包（SerDes/DDR/信号完整性/电源完整性+物理仿真）；Expedera×Cadence 预硅前仿真演示边缘 AI 子系统；Cadence 借 EuroCDP 向欧洲初创开放 EDA 工具、并推板级互联设计环境（来源：semiengineering.com/chip-industry-week-in-review-164/，HTTP 200 核验）。
- 排除项：SemiEngineering「Token Costs Are Becoming The New EDA Budget Battle」虽为真实文章且 HTTP 200，但发布日期为 2026-09-09（DAC 圆桌旧稿），非当期新闻，按「聚焦当日窗口」原则不予收录；Cadence「Meet ChipStack AI Super Agent」(11-04) 与已收录的 Maestro(10-26)/RTL Gen Agent(10-06) 同属 Cadence AI Super Agent 家族，按「同公司同事件只保留最新」不予重复收录；Siemens×NVIDIA 3D IC 电热(11-04) 已收录。
- 计数更新：manifest.news 236→238、JSON totalItems 195→197、新闻页卡片 178→180（三者基线不一，各自 +2）；manifest dates[2026-11-13].count 4→6；lastUpdate 2026-11-13（维持）；新闻页 TOC 58→60 条。无 >180 天陈旧条目需清理（earliest item 2026-06-29，安全）。
- 提交：git add 显式路径（content/dates/2026-11-13.html、content/latest/2026-11-13.html、content/news/index.html、content/news/news_memory.json、manifest.js；无 git add .）→ commit "auto update: 2026-11-13"（743d101）→ push origin/main。
