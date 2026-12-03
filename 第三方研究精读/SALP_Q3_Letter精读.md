# SALP Q3 Letter 精读：RSI、HPMA 与 ASI 投资序列

> **来源**：Situational Awareness LP（Leopold Aschenbrenner）Letter 5，2026-11-24，全文约 160 页
> **一句话结论**：RSI（递归自我改进）已启动，2027 是"一年顶三年"的进度年；agent 从工具变"虚拟部门"；瓶颈从算力转向内存/互连/电力；商业化靠使用强度自我造血；ASI 阶段绝大多数"AI 受益者"将被颠覆——持有标准只剩"几年内现金回本"或蒙娜丽莎。
> **立场声明**：第三方对冲基金信件，单方口径，非投资建议。

---

## 一、基金与作者事实卡

| 项 | 内容 | 出处 |
|---|---|---|
| 基金 | Situational Awareness LP，2024-11-01 正式成立，11 月中开始实质性建仓 | 【p.70】 |
| 规模轨迹 | $100M 起步 → 峰值 $4B+；2026 年 7 月单月 **-67%**；YTD +115.2%（gross） | 信内自述 |
| 作者背景 | Leopold Aschenbrenner，前 OpenAI 超级对齐团队；2024 年发表《Situational Awareness》长文 | 公开资料 |
| ⚠️ 利益相关 | 作者妻子为 Anthropic CEO Dario Amodei 幕僚长；基金最大私募持仓=Anthropic | 公开信披 |
| 基准对比 | 2024-11-12→2026-11-24：NVDA +5%、2x 杠杆 NVDL **-47%**、SMH +71%、2x 半导体 USD +16%（"买 NVDA 就是表达 AI 观点"的共识被证伪） | 【p.70】表 1 |
| 私募持仓 | Anthropic：2025 年初 $60B 估值首次进入，此后每轮跟投，现已是"万亿美元上市公司"；另小额投资 Physical Intelligence（2026 春） | 【p.70-71】 |

## 二、全书结构地图

| 章节 | 主题 | 页码 |
|---|---|---|
| I | RSI：技术轨迹（算力直线+算法弯曲线） | p.10-29 |
| IIa | Agent→HPMA：从工具到虚拟部门 | p.36-39 |
| IIb | 实验室经济学：$136B→$1T 路径 | p.40-92 |
| IIc | 硬件瓶颈迁移：内存/互连/电力/现货算力 | p.88-105, p.151-156 |
| IId | 机器人的 ChatGPT moment | p.106-109 |
| IIe | Investing in ASI：做空清单与蒙娜丽莎 | p.110-121 |
| III | 7 月 -67% 复盘与组合构建反思 | 信末 |

## 三、核心论点一：RSI 已启动（p.10-29）

- **有效算力 ~10x/年**的直线未变，算法效率线开始**向上弯曲**——两条线叠加=能力曲线陡于市场任何模型。
- Anthropic 内部数据：**15% 算力用于内部 Claude**（Q1 仅 0.6%）；agent 工时/人类工时 **6.2x→19x**；人均代码产出 **45x**；内部使用约占全部 Claude 使用量的 **1/3**。
- METR 口径能力进步 ~2x，其中 **80% 归因 AI 自身**；模型已解 Riemann Hypothesis / Navier-Stokes 级别问题（~10,000 并发 agent）。
- 当前自我改进速率 1.5-2x；**2027 中位情景=3 年进度一年走完**；2027 底出现 superhuman AI researcher；2028 superintelligence。
- **可证伪锚**：R&D 自动化 2027-06 达 50% → **2027-11 达 95%**——作者主动给出的打脸时间表。

## 四、核心论点二：Agent→HPMA（p.36-39）

| 概念 | 内容 |
|---|---|
| HPMA 定义 | Highly Persistent Multi-Agent：数百 agent+常驻 manager（"Chief of Staff"）连续运行数周=**virtual department** |
| 能力传导时序 | math 领先 code **6-9 个月**；code 领先广义白领 **12-18 个月** |
| 渗透锚 | Remote Labor Index 98% 自动化对应 **2027-08~2028-02** |
| 作者原话 | "2026 = drop-in software engineer；2027 = drop-in remote knowledge worker" |

## 五、核心论点三：实验室经济学（p.40-92）

- **收入**：实验室合并 run rate **$136B（2026-10）→ EOY27 $1T+ 大概率**；买方一致预期仅 $120-200B=隐含"停滞一年"。
- **两条 $1T 路径**：coding $90B≈美国软件工资单 15%；+2% 全球白领渗透=$600B；或 HPMA 5 万"人"×$20M/人/年=$1T。
- **单位经济**：推理毛利 **85-86%**；含训练摊销 42-43%；经营现金流已转正；训练单季度回本倍数 **4.0x**。
- **capex 造血化**：芯片/内存厂用自身资产负债表 backstop+prepay（p.61-62）；"RSI 若启动，**200bps 资本成本上升挡不住建设**"。
- **三情景收入**（p.58）：无 pacing **$1.2T** / 有 pacing $780B / 重压 $420B——最压情景也远超买方预期；shutdown 情景 "-80% across the board"（作者自估概率 ~10%）。
- **每 GW 价值 $66.6B**=芯片毛利 $20.3B+云 $8.5B+实验室 $37.8B（p.76-92）。

## 六、核心论点四：硬件瓶颈迁移（p.88-105, p.151-156）

| 瓶颈 | 关键数据 | 投资含义 |
|---|---|---|
| **内存** | RL/推理 memory-bound，FLOPS 利用率 <5%；HBM 以 **3:1** 消耗 DRAM bits；AI 占三大厂 DRAM 供给 **~75%**；DRAM 一年翻两番；NAND=KV cache 卸载逻辑验证；价格涨 3 倍+ | 海力士="RL 时代的 Nvidia"（作者原话） |
| **互连** | FLOPS 3.1x/2yr vs 带宽 1.5x/2yr → **scale-up 必然铜转光** | NVDA $2B 锁定 Lumentum 激光产能 |
| **电力** | 短租 **$50M/MW/年** vs 长约 $20M——为提前 6 个月上线付 50% 溢价是 no-brainer | 燃机（西门子能源，已退出获利）/燃料电池（Bloom Energy） |
| **现货算力** | SpaceX→Anthropic 325k GPU：$3.50→**$5.50/kWh（+60% 重定价）**；Google 110k GPU 同价；Nebius 短约 $40-50M/MW/年；**现货回收期 <1 年** | CRWV/NBIS/IREN 仅 1.0-1.2x 已签合同价值=2028 后期权免费 |
| **AICP 模式** | Sharon AI（SHAZ）：NVDA 担保 6 年 $4.9B/4 万卡（~$1.30/kWh），超出部分 50/50 分成；公告日股价 **-13%**，SALP 领投股权，自称"10-50x upside" | 芯片厂用资产负债表为 neocloud 兜底的新范式 |
| **政治风险** | 数据中心反对潮→算力外迁澳大利亚/加拿大，利好头部 builder | 电力/选址成新护城河 |

## 七、核心论点五：机器人的 ChatGPT moment（p.106-109）

- **RoboDojo 基准**：专用机器人模型最佳 43 分；GPT-6 Astra **无机器人微调**得 29 分已超多数专用模型；两个月后 Claude Fable 5.2 得 **65 分**（任务从未显式训练）。
- OpenAI 已**解散专用机器人团队**，并入通用模型——"机器人是软件问题，不是硬件问题"。
- 经济账：机器人运行 **$22/时**（1/4 人速）→ 人速后 **$1/时**；$10K 机器人替代 $100K/年岗位（对照：美国时薪 快餐 $15/仓库 $19/电工 $30/水管工 $30）。
- **时点判断（与本库框架的真分歧）**：作者认为 ChatGPT moment "或许明年晚些"，机器人**与 ASI 同步到来**而非之后；本库此前框架=2027H2 后，维持原判待验。
- "buildout to billions of robots"被列为**未来一年重点加仓主题**，公开市场表达机会正在出现。

## 八、核心论点六：Investing in ASI, not AGI（p.110-121）

- **总账**：>$500T 财富被创造，**~$500T 被毁灭**；"很容易不小心做多了 AGI、做空了 ASI"。
- 美国非金融企业市值 $77T 中：**$28T 硬资产+$5T 记账 IP+$44T 表外**（人力/ know-how/关系/地位）——ASI 先毁灭的正是这 $44T。
- **做空/规避清单**（逐一点名）：NVDA（CUDA 正被模型贬值，"Claude 3 天跑上 AMD 平台，过去要几十名工程师数月"）、AVGO/AMD/QCOM/ARM/SNPS、ASML（EUV 垄断 DCF 从几十年砍到几年）、MSFT（Windows/Office/Azure 增值层）、AAPL（App Store 税被 agent 绕过）、LLY（专利被 AI 加速研发的廉价药绕过）、TSLA/SPCX（ASI CEO 更便宜）、IT 外包/软件/网安/AI wrapper。
- **TSMC 特例**：fab 在 RSI 期间价值极高（稀缺产能可收数倍市值现金），**但管理层不涨价=错失回收窗口**——"对客户关系的长情可能让它在 remaining years of relevance 里回不了本"。
- **持有标准**："几年内以现金回本"的资产，或**蒙娜丽莎**（文化 artifact 不可被技术淘汰、抗征用、随文明变富而升值；"不幸的是法国人不卖"）。
- **反直觉结论**：黄金 2030 年代崩盘（机器人采矿）；房产崩盘（机器人建筑压塌重置成本+利率飙升压 NPV）；S&P 500 里 **400+ 只将不值钱**（含许多"AI 受益者"），50 只保值，极少数（多数还没进指数）驱动全部回报。
- **Sequence of bets**：NVDA→电力（西门子能源）→内存→实验室——市场从不一次定价 singularity，逐阶段更新=超额收益来源；"未来五年是选股黄金时代"。

## 九、7 月 -67% 复盘（信末）

- 回撤三因：①对冲空头与多头 1:1 联动的假设失效；②**"AI disruption" alpha 空头**（IT 外包/咨询/软件）被反向打爆——空头端每亏 $1 需要多头赚回更多；③杠杆与流动性螺旋。
- 处置：平掉全部空头敞口+卖出部分多头，基金从 $4B+ 峰值收缩。
- 教训自述："我们的空头端没有 edge，多头端有 extraordinary edge"——**多空不对称是主动承认的能力边界**。

## 十、纪律数值速查表

| 数值 | 含义 |
|---|---|
| 10x/年 | 有效算力增速（未变） |
| 15% / 1/3 | Anthropic 内部 Claude 算力占比 / 使用占比 |
| 6.2x→19x | agent 工时/人类工时 |
| $136B→$1T+ | 实验室 run rate 2026-10→2027 底 |
| 85-86% / 42-43% | 推理毛利率 / 含训练毛利率 |
| 4.0x | 训练算力单季度回本倍数 |
| 3:1 / 75% | HBM 耗 DRAM bits 比 / AI 占三大厂 DRAM 供给 |
| $50M vs $20M /MW/年 | 电力短租 vs 长约 |
| +60% | SpaceX 算力租金重定价幅度 |
| 1.0-1.2x | neocloud 市值/已签合同价值 |
| 29→65 | RoboDojo：Astra→Fable 5.2 |
| $22/h→$1/h | 机器人时成本现状→人速规模化 |
| $77T=$28T+$5T+$44T | 美企市值=硬资产+IP+表外 |
| $500T / ~$500T | ASI 创造财富 / 毁灭财富 |
| 400+/50/少数 | S&P 500 归零/保值/驱动回报 |

## 💡 启示（与本库框架连接）

1. **与壹评级 DDM 零沟通互证**：SALP 判光模块/PCB/算力芯片为"几年内现金回本交易"（非十年资产），壹评级 423 池同链标的 DDM 全负（旭创 -44/深南 -76/英维克 -57/麦格米特 -55）——两套完全独立的方法论给出同一结论，该链只可按仓位纪律交易，不可按长逻辑持有。
2. **"现金回本"标准=A 股高股息逻辑**：SALP 的持有标准翻译到 A 股正是窗口 2 换仓方向——美的 +69/海尔 +82/茅台 +51/长电 +7（壹评级 DDM）。"蒙娜丽莎"的 A 股近似物=茅台（文化 artifact 属性）。
3. **内存瓶颈=A 股最强 singularity 映射**：长鑫（688825，HBM3E 良率 20-30%=高盛同口径的 2027 第一观察点）、兆易 -35/佰维 -9.2/澜起 -49（池内全负=等估值）；电力瓶颈映射质量最高：中恒电气 +16（HVDC）。
4. **机器人时点分歧记入账本**：SALP"明年晚些"vs 本库"2027H2 后"——可证伪锚=RoboDojo 分数曲线与特斯拉/ Figure 量产指引；A 股表达=非 Tesla 链整机（九号 +70/科沃斯 +21）优于 Tesla 链（三花 -57/拓普 -24）。
5. **黄金长期分歧**：SALP 判 2030s 金价崩盘（机器人采矿），与紫金 +35 的 DDM 前提（央行购金长牛）冲突——标记为 2030 年代验证项，不影响当期。
6. **Sequence of bets 的 A 股轮动翻译**：光模块/PCB（2023-25 的 NVDA beta）→电力设备（2026）→存储（2026-27）→实验室（A 股无标的，港股智谱/MiniMax 已上市）——当前正处于第二棒向第三棒切换窗口。

## ⚠️ 陷阱与批判性阅读

1. **利益冲突密度极高**：妻子是 Dario 幕僚长+最大持仓 Anthropic+"Anthropic 是最值钱公司"结论——实验室经济学全部数字（$136B/$1T/85% 毛利）应视为**利益相关方口径**，需等 S-1 审计数据验证。
2. **自披数据无第三方复测**：Anthropic 内部使用率、DeepSeek 式遥测、45x 代码产出均为单方口径；作者自己也在信末承认"我们的空头没有 edge"——**多头的 extraordinary edge 同样是自述**。
3. **幸存者偏差的镜像**：7 月 -67% 证明其风控曾失效；"YTD +115.2%"是 gross 口径，净额与回撤后期投资者的实际体验不同。
4. **可证伪锚是这封信最诚实的部分**：2027-06 自动化 50%、2027-11 达 95%——到期对照即可，不需要现在信或不信。
5. **做空清单的执行风险**：作者自己在"显而易见的做空"（IT 外包）上亏掉 67%——**方向对≠能赚到钱**，时点与拥挤度可以杀人；A 股映射时同样：知道软件/外包是 ASI 输家，不等于做空它们能盈利。
6. **政治变量被低估**：作者自估 shutdown 情景仅 ~10%，但把 pacing（监管减速）作为基准外情景——考虑到其利益立场，监管风险大概率被系统性低估；BIS 远程算力规则（2026-11-15）已在现实中落地。

## 关键金句摘录

- "Investing in ASI properly involved a sequence of bets."（【p.69】）
- "Claude 3 天跑上 AMD 平台，过去要几十名工程师数月。"（转述 Anthropic CCO，【p.113】）
- "The assets to own are those that return their value in cash before ubiquitous obsolescence—or the Mona Lisa."（【p.110】）
- "Robotics is a software problem, not a hardware problem."（【p.106】）
- "If RSI is underway, 200bps higher capital costs won't stop the buildout."（转述，【p.61-62】）
- " Unfortunately, the French Republic is not selling."（蒙娜丽莎段收尾，【p.120】）
- "It will also be a golden age for an edge rooted in an understanding of AI."（【p.120】）

## 术语对照

| 信中术语 | 含义 | 本库对应 |
|---|---|---|
| RSI | Recursive Self-Improvement 递归自我改进 | AI 硬件周期 2027 裁决年框架的加速引擎 |
| HPMA | Highly Persistent Multi-Agent | "虚拟部门"，agent 的 2027 形态 |
| pacing | 监管主导的能力减速 | 三情景中 $780B 情景 |
| AICP | NVDA 对 neocloud 的采购担保模式 | Sharon AI 案例；A 股无对应物 |
| sequence of bets | 逐阶段轮动的 singularity 定价 | NVDA→电力→内存→实验室 |
| Mona Lisa asset | 不可被技术淘汰的 artifact 资产 | A 股近似=茅台/核心城市能耗指标 |

---

*精读整理：Hermes，2026-12-03；原文为第三方对冲基金信件（单方口径），本笔记不构成投资建议。*
