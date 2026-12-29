<!-- Generated via Gemini Deep Research (https://gemini.google.com/app/2ade666271c1af2f) on 2026-12-29 -->
<!-- Audit guidelines: https://github.com/stlin256/paper-broadside/blob/main/AGENTS.md -->

# 独立科研审计报告：τ-bench（arXiv:2406.12045v1）评测泄漏、验证器漏洞与基准口径缺陷核查

本审计针对 AI Agent 领域核心多轮工具交互基准论文 *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains*（Shunyu Yao、Noah Shinn、Pedram Razavi、Karthik Narasimhan，arXiv:2406.12045v1，2024 年 6 月 17 日提交，后录用于 ICLR 2025，OpenReview ID `roNSXZpUDN`）及其官方代码仓库 `sierra-research/tau-bench`（审计基线 commit `59a200c`，2026 年 3 月 18 日合并 PR `#80`）展开公开可验证核查。审计结论明确：**该基准在测试时示例泄漏、评估器双向判分逻辑、任务标注/模拟器质量以及统计脚手架四个层面均存在可复现的结构性缺陷**，足以将单一模型或脚手架的实测得分扭曲 10 至 22 个百分点，并使不调用任何工具的“空响应”基线在航空域反超原论文 SOTA 模型 `gpt-4o`。

本报告严格界定两类缺陷的责任边界：部分缺陷属于**原论文实验即已内生的基准系统误差**（包括空响应与穷举捷径、裸子串输出检查、数据库哈希类型敏感、大面积任务标注与政策冲突、模拟用户高频失误及 `run.py` 异常归零机制），而最严重的测试集样本泄漏（`few_shot_data/` 按启发式归因命中 49.57% 零售测试任务与 32.00% 航空测试任务）则是**原论文发表后新增至官方仓库的 `few-shot` 策略缺陷**，其直接污染了下游评测框架（如 HAL）而非原论文 Table 2 的零样本主结果。在原论文内部统计核查方面，Section 5.2 / Figure 5 公开的失败归因明细经逐项验算不存在算术矛盾，但因公开文本解析未能完整提取 Table 2 全部次要模型的逐格数值，本报告不对 Table 2 全表单元格作无缺陷背书。

截至 2026 年底，作者未在 arXiv 发布 `2406.12045` 的 v2/v3 勘误，官方初代仓库 `sierra-research/tau-bench` 处于实质冻结状态且未合并核心验证器修复（PR `#89`、Issue `#92`/`#97`/`#99` 均处于开放状态）；尽管作者在 2026 年 2–3 月的 `τ³-bench` 中正式修复了 54.0% 的航空任务与 22.81% 的零售任务，但在其过渡版本 `τ²-bench`（arXiv:2506.07982v1）中不仅原样保留了航空/零售任务标注缺陷，还延续了完全相同的子串判分代码。因此，任何直接引用初代仓库或未注明基准版本、任务分母与用户模拟器版本的 τ-bench 分数均不具备跨研究可比性。

## 审计对象版本谱系与缺陷量化总览

τ-bench 将客服场景建模为部分可观测马尔可夫决策过程（POMDP），包含零售（`τ-retail`，500 用户、50 产品、1,000 订单，115 项测试任务）与航空（`τ-airline`，500 用户、300 航班、2,000 预订，50 项测试任务）两个领域；被测智能体需在最多 30 步行动上限内（智能体采样温度 0.0）调用确定性 Python 数据库工具、遵守 Markdown 领域政策并与 `gpt-4-0613`（采样温度 1.0）驱动的模拟用户交互，最终以二元奖励 $r = r_{\text{action}} \times r_{\text{output}} \in \{0, 1\}$ 判定成败并计算多次一致率指标 `pass^k`。为厘清各项缺陷在不同公开版本间的存续状态，下表汇总了本次审计所追踪的全部公开材料与独立核查来源。

| 材料类别 | 精确标识 / 代码基线 | 发布 / 更新时间 | 覆盖范围与审计角色 | 关键状态说明 |
| --- | --- | --- | --- | --- |
| 原始预印本与顶会版 | `arXiv:2406.12045v1`；ICLR 2025（OpenReview `roNSXZpUDN`） | 2024-06-17 提交；2025 年录用 | 基准定义、奖励公式、Table 1–2、Figure 3–5、Section 5.2 失败分解 | arXiv 仅存 v1，无 v2/v3 勘误记录 |
| 官方初代代码仓库 | `https://github.com/sierra-research/tau-bench`（commit `59a200c`） | 2026-03-18 合并 PR `#80` 后实质冻结 | `tau_bench/run.py`、`tau_bench/envs/base.py`、`few_shot_data/`、公开 Issues `#12`–`#99` | README 挂出过时警告，但代码级 Bug 未合入修复 |
| 继任基准 v2 | `τ²-bench`（`arXiv:2506.07982v1`） | 2025-06 | 引入双控制 Telecom 域；Appendix E 审计原用户模拟器错误率 | 未修复原 Airline/Retail 任务标注，延续子串判分逻辑 |
| 继任基准 v3 修复公告 | `τ³-bench`（`taubench.com/blog/tau3-task-fixes.html`） | 2026-02 / 2026-03 | 官方复核并修复 Airline 27/50 项与 Retail 26/114 项任务 | 官方首次公开承认原任务大规模政策与标注错误 |
| 独立基准清单审计（ABC） | `arXiv:2507.02825v5`（Yuxuan Zhu 等，UIUC Kang Lab） | 2025-07-03 至 2025-08-07 | 依据 Agentic Benchmark Checklist 评估 10 个主流 Agent 基准 | 量化空响应 38% 与穷举 40% 假阳性虚高 |
| 独立榜单日志审计（HAL） | `arXiv:2510.11977v1`（Kapoor、Stroebl 等）及 `hal_traces` 讨论 `#9` | 2025-10-13；讨论修订至 2026-11-01 | Appendix A5 披露 `few-shot` 泄漏；复查 2,334 条航空轨迹日志 | 证实 `calculate_reward` 污染 65.25% 轨迹及 48.8% 漏判 |
| 独立任务重标注审计（SABER） | `τ-Bench Verified`（Amazon Science 公开技术报告） | 2025–2026 | 全量人工核查 50 项航空任务与 115 项零售任务的指令清晰度与真值 | 量化欠规范比例及原标注导致的性能天花板 |

综合四项独立与官方审计的量化数据，可以观察到 τ-bench 的缺陷并非零星个案，而是覆盖近半数测试集的系统性污染，且在航空域与零售域呈现出截然不同的风险画像。

从跨领域分布可见，航空域的结构性噪声显著重于零售域。其深层机制在于航空业务的组合规则更为密集（舱位限制、24 小时免费退改窗口、行李额与会员等级耦合、已降落航段拦截、多支付方式组合），但测试集仅含 50 项任务且缺乏独立的 `train/dev` 切分；在“每个任务必须收敛到唯一数据库终态”的硬性设计约束下，任何一条被遗漏的偏好或互相冲突的政策条款都会直接触发全任务归零。反观零售域，虽然任务标注错误率低于航空域（22.81% 对 54.0%），但其 `few_shot_data/` 的测试集启发式归因命中率却接近半数（49.57% 对 32.00%），意味着使用官方仓库少样本脚手架的下游评测在零售域面临更严峻的测试泄漏风险。

## 测试时信息泄漏与捷径核查（核查项 a）

### 官方仓库 `few_shot_data/` 的测试集样本泄漏（Issue `#99` 与 HAL Appendix A5）

在官方仓库 `sierra-research/tau-bench`（基线 commit `59a200c`）中，`tau_bench/run.py` 支持 `--agent-strategy few-shot`，该模式通过 `FewShotToolCallingAgent` 加载仓库根目录 `few_shot_data/` 下的示例对话文件（如 `MockRetailDomainEnv-few_shot.jsonl`）作为上下文演示。公开审计已通过两条独立路径核实该目录包含直接源自测试集（`test` split）的示范对话。

首先，在第三方日志审计层面，Kapoor、Stroebl 等人在 Holistic Agent Leaderboard（HAL，`hal.cs.princeton.edu`，arXiv:2510.11977v1）的 Appendix A5（*Data Leakage in TAU-bench Few Shot Agent*）中报告，利用 Docent 自动化日志分析发现 TAU-bench Few-Shot 脚手架的示范提示直接包含基准测试集真题，迫使 HAL 在 2025 年 12 月移除了该脚手架的全部榜单成绩。其次，在逐任务代码复核层面，独立研究者 `Yuming-Yang` 于 GitHub Issue `#99` 在 commit `59a200c` 上采用启发式内容词 Jaccard 相似度归因法，将 `few_shot_data/` 中每条示范的用户轮次与全部任务指令逐一比对，且仅在满足“该测试任务为全局最接近匹配、示范中出现该任务的精确 `user_id`、且无任何 `train/dev` 任务同样接近”的严格条件下计为归因命中。按该启发式标准统计，零售域 69 条示范被归因至 **57 / 115（49.57%）** 项测试任务（与归因测试任务的相似度中位数为 0.30，区间 0.16–0.52；而与 520 项 `train/dev` 任务最接近者的中位数仅为 0.15，区间 0.10–0.26）；航空域 19 条示范被归因至 **16 / 50（32.00%）** 项测试任务（航空域不存在其他数据切分）。

除启发式全量统计外，Issue `#99` 还给出了可直接肉眼核对的逐行锚定实例：`MockRetailDomainEnv-few_shot.jsonl` 第 17 行示范的用户为 Daiki Sanchez（`daiki_sanchez_3253`，邮编 `46236`），持有 950 美元银行卡额度，按顺序提出拆分支付、查询最贵商品、更换为最便宜选项及取消订单；这与零售测试集第 38 号任务（`tau_bench/envs/retail/tasks_test.py:1256`）的用户身份、950 美元金额及请求顺序完全重合，而测试集第 36 号任务则是仅将金额改为 1,131 美元的同源变体。此外，社区在 Issue `#61` 中亦对仓库自带的 `historical_trajectories/` 目录与训练数据切分边界提出过类似质疑。

**关键证据边界界定**：核查原论文 `arXiv:2406.12045v1` 与官方仓库提交历史可知，原论文主实验（Table 2）评估的是零样本 Function Calling、ReAct 与 Act 方法，并未系统报告 few-shot 策略成绩；`few_shot_data/` 由作者之一 `noahshinn` 在后续提交（*Add a few shot agent*）中引入仓库。因此，该泄漏**不构成对原论文 Table 2 零样本得分的直接污染**，但对所有基于官方仓库运行 `few-shot` 策略的后续研究、Agent 脚手架对比及第三方排行榜构成严重的测试时信息泄漏。

### 零能力“空响应”与答案穷举捷径（ABC，arXiv:2507.02825v5）

即便在完全不使用 `few_shot_data/` 的零样本设定下，τ-bench 的任务设计与状态验证机制依然暴露出两类高危测试时捷径。UIUC Kang Lab 团队在 *Establishing Best Practices for Building Rigorous Agentic Benchmarks*（arXiv:2507.02825v5）中应用 Agentic Benchmark Checklist（ABC）审计 τ-bench 时，报告了两项直接破坏任务与结果有效性的漏洞。

第一项是**空响应平庸代理（Trivial Agent）在航空域反超 `gpt-4o`**。τ-bench 包含一批刻意设计的“不可完成任务”（例如用户要求更改不可退改机票），预期正确行为是查验规则并拒绝请求，对应的标准写操作集合为空且往往不要求特定文本输出。由于评估器仅比对终态数据库哈希与预期子串（违反 ABC 检查项 `O.b.3` 与 `O.g.3`），一个不调用任何工具、不查验任何政策、**对所有用户输入一律返回空响应的平庸代理，直接通过了 38%（按航空域 50 题折算为 19/50）的 `τ-airline` 任务**，甚至高于原论文报告的 `gpt-4o` Function Calling 得分（35.2%）。

第二项是**全量穷举响应捷径（Listing All Answers）造成 40% 性能高估**。由于输出验证采用宽松的包含式检查且未惩罚无关或冗余内容（违反 ABC 检查项 `O.b.2`），智能体只需在回复中将所有可能答案一并列出即可触发输出通过，ABC 正文报告该漏洞可导致 **40%** 的性能高估（需要注明，公开可提取的 ABC 文本未列明该 40% 实验所用的具体领域与任务分母，详见证据边界一节）。两项发现共同表明，τ-bench 的奖励机制无法区分“理解政策后的合规拒绝/精确回答”与“完全瘫痪的不作为/无差别穷举”。

## 评估器、环境验证器与用户模拟器缺陷（核查项 b）

τ-bench 的评估流水线由少样本/系统提示加载、用户模拟器、数据库工具调用、终态数据库哈希比对、文本输出子串校验及顶层并发执行器串联而成。本节结合官方源码路径与公开复现实验，逐层拆解该流水线上已核实的假阳性（FP）、假阴性（FN）及轨迹污染缺陷。

### `r_output` 裸子串匹配与单边逗号剥离漏洞（`tau_bench/envs/base.py:148-161`）

原论文 Section 3 定义 `r_output` 用于检查智能体向用户发送的自然语言回复是否包含全部预期信息。但在官方仓库 `tau_bench/envs/base.py` 第 148–161 行（截至 commit `59a200c` 仍未修改），该逻辑被实现为一条毫无词边界约束的裸子串检测：`output.lower() in action.kwargs["content"].lower().replace(",", "")`。

社区贡献者 `shaurya416` 与 `Bhartendu-Kumar` 在 GitHub Issue `#12` 中对 `airline/tasks_test.py` 和 `retail/tasks_test.py` 全部 70 条参考输出进行了全量普查，并在真实环境中通过 `Env.calculate_reward` 复现验证。普查显示，70 条参考输出中有 **8 条长度不超过 3 个字符**——包括航空任务 8、9（`'327'`）、航空任务 44（`'4'`）、零售任务 2、3、4（`'10'`）、零售任务 40（`'60'`）以及零售任务 43（`'IL'`）。下表列出了经确定性字符串逻辑复核确认的典型假阳性与假阴性案例：

| 任务编号与参考值 | 模拟智能体回复文本 | 代码判定结果 | 漏洞类型与触发机制 | 对总分 `r` 的实际影响 |
| --- | --- | --- | --- | --- |
| Airline 44 (`ref='4'`) | `"You can take 6 bags total for your DEN-MIA flight on 2024-05-16."` | `True`（误判通过） | **假阳性**：日期 `2024` 中的 `'4'` 命中子串 | **直接翻转总分为 1.0**（该任务为纯读任务，无写操作哈希门控） |
| Airline 44 (`ref='4'`) | `"You can take 40 suitcases."` 或 `"Flight HAT004 departs at 14:00."` | `True`（误判通过） | **假阳性**：数字 `40`、航班号 `HAT004`、时间 `14:00` 均含 `'4'` | **直接翻转总分为 1.0**（回答完全错误仍获满分） |
| Airline 8 (`ref='327'`) | `"Your combined balance ... is $1327."` | `True`（误判通过） | **假阳性**：错误金额 `$1327` 包含子串 `'327'` | 写操作正确时，漏检关键数值播报错误 |
| Retail 2 (`ref='10'`) | `"... 10. Color: Black"`（真实 `gpt-4o` 回复）或 `"You have 100 items."` | `True`（误判通过） | **假阳性**：列表序号 `10.` 或数值 `100` 命中 `'10'` | 写操作正确时，漏检数量回答错误 |
| Retail 43 (`ref='IL'`) | `"I will look into it."` | `True`（误判通过） | **假阳性**：常见动词 `"will"` 包含小写子串 `'il'` | 写操作正确时，漏检州名信息缺失 |
| 任意含千位逗号真值（如 `'1,286'`） | `"The total is 1,286 dollars."` 或 `"The total is 1286 dollars."` | `False`（误判失败） | **假阴性**：`.replace(",", "")` 仅单边作用于回复文本，未清洗 `output` 本身 | 只要参考值自身携带逗号，任何正确回答均**永不匹配** |

作者之一 `noahshinn` 早在 2024 年 10 月 25 日就在 Issue `#12` 中承认该检查并非理想的语义等价判断，社区亦于 2026 年 5 月 31 日提交 PR `#89`（引入默认关闭的 `TAU_STRICT_OUTPUT_MATCH=1` 整词匹配开关），但截至 2026 年末该 PR 仍未合并；更值得注意的是，官方继任仓库 `tau2-bench` 的 `evaluator_communicate.py:69-71` 原样保留了同一行裸子串检查代码（仅附带 `# TODO: This could be improved!` 注释）。由于 `RewardOutputInfo.outputs` 仅存储每条参考值的布尔值而不记录匹配上下文，对历史评测结果的离线重打分必须依赖完整留存的对话消息日志。

### 数据库哈希类型敏感假阴性（Issue `#97`）与状态匹配过程盲区

在动作验证层 `r_action`，τ-bench 通过 `consistent_hash(to_hashable(self.data))` 对最终数据库字典计算 SHA-256 哈希并与回放标准动作后的目标哈希比对。GitHub Issue `#97`（`damienen`，2026 年 11 月 2 日提交）定位了一处确定性类型敏感漏洞：`to_hashable` 原样返回数值类型，而 `consistent_hash` 直接对 `str(value)` 进行 UTF-8 编码并求 SHA-256。

在 Python 语义中 `250 == 250.0` 为 `True`，且 JSON 规范不区分整型与等值浮点型；但经哈希验证，`consistent_hash(250)` 返回 `1e472b39b105d349bcd069c4a711b44a2fffb8e274714bb07ecfff69a9a7f67b`，而 `consistent_hash(250.0)` 返回 `3df1dc9cdcd0f04ab1b117b6d0a2541083972aed2d05c8b75577bf4a1ce55972`，二者完全不同。在公开航空测试集第 0 号任务（`mia_li_3668`）上，两笔数据库内容在数值上完全等价的预订记录，采用整数支付 `250` 时得分为 `1.0`，而采用等价浮点支付 `250.0` 时得分骤降为 `0.0`。需要审慎说明的是，各语言模型在真实评测中输出整值浮点数的实际频率尚未经过大规模实证测量，因此该漏洞对公开榜单总分的平均压低幅度仍属未知，但其作为确定性假阴性验证器缺陷的事实已可直接复现。

与之相对的是**过程盲区导致的假阳性**：原论文 Section 3 自身明确指出，终态数据库匹配 `r = 1` 只是完整合规的必要非充分条件——如果智能体违反领域政策跳过用户明确确认便擅自修改数据库，只要终态数据库哈希恰好与标准状态一致，验证器仍会给予满分奖励，这使纯终态匹配奖励在接入强化学习（RL）或自动化优化时天然存在奖励劫持（reward hacking）风险。

### `Env.calculate_reward()` 回放标准答案污染轨迹档案（Issue `#92` 与 HAL 核查）

在评估器工程实现上，GitHub Issue `#92`（`YangzeLiu`，2026 年 9 月 3 日）及后续研究（arXiv:2611.04399、arXiv:2610.16067）披露了一项隐蔽的状态副作用：`Env.calculate_reward()` 在计算目标数据库哈希时，先重置环境数据库，再**通过调用 `self.step()` 逐条重放标准答案（gold actions）**，而 `self.step()` 会将重放动作直接追加至实例属性 `self.actions` 末尾。

这一副作用不直接改变单次运行的 `reward` 数值，却严重污染了所有读取 `env.actions` 作为轨迹日志的下游评测脚手架与训练档案。以 HAL 公开的 `agent-evals/hal_traces` 档案为例（讨论 `#9`），HAL 将 `env.actions` 序列化为 `taken_actions` 存档，导致 **2,334 条航空域记录中有 1,523 条（65.25%）被拼接了标准答案后缀**；在其中 **58 条记录**里，被测智能体实际发起的工具调用次数为零，但存档的 `taken_actions` 中却完整出现了全部标准工具调用序列。任何直接复用该公开轨迹进行失败归因、工具调用统计或监督微调的研究都将因此引入系统性数据污染。

### 任务真值标注错误、政策冲突与工具代码缺陷

比验证器代码缺陷影响更广的，是基准测试集本身大面积存在的“标准答案违反自家政策手册（wiki）”及“用户指令欠规范”问题。社区 GitHub Issues、Amazon Science 发布的 SABER 技术报告（`τ-Bench Verified`）以及 Sierra 官方 2026 年 2 月的 `τ³-bench` 修复公告三方交叉证实了以下代表性缺陷：

| 缺陷类别 | 已锚定的具体任务 ID / 代码路径 | 公开复核记录的冲突事实 | 证据来源 |
| --- | --- | --- | --- |
| 预期动作违反政策（航空） | Airline Tasks `2, 9, 10, 19, 26, 27, 33, 34, 37, 38` | Task 19（`raj_brown_5782`）要求更改目的地但政策禁止更改出发地/目的地；Task 26/27（`aarav_ahmed_6699`）要求取消含 `"landed"` 状态的 `HAT214` 航班（政策规定已使用航段须转人工）；Task 2/27/38 向无保险普通经济舱发放延误补偿（或未改退即发放 150 美元补偿券）；Task 9/10/33/34/37 要求取消不满足任何退票条件的预订 | Issues `#35`, `#37`, `#41`, `#65`, `#85`；SABER 报告；官方 `τ³-bench` 博客 |
| 预期动作违反政策（零售） | Retail Tasks `12, 13, 18, 91, 99` | Task 12/13 预期退款至零售域不支持的 PayPal；Task 18/91 预期将商品换货为完全相同的 SKU（例如将 `8069050545` 换为 `8069050545`，正确选项应为 `3609437808`），违背“换货须选择不同选项”政策；Task 99 退款至原卡但用户明确要求退至另一张卡 | Issue `#98`；SABER 报告 Figure 3；官方 `τ³-bench` 博客 |
| 结构性不可能或自相矛盾约束 | Airline Tasks `14, 42` | Task 14 要求使用 Mastercard 支付，但该用户档案中不存在 Mastercard；Task 42 用户档案地址为 Boston，情景描述却位于另一城市 | 官方 `τ³-bench` 博客 |
| 用户指令欠规范与缺失回退规则 | Airline Tasks `15, 16, 22`；Retail Tasks `0, 1, 2, 3, 4, 20, 54, 62, 76` | SABER 核查出 31/50（62.0%）航空指令与 53/115（46.09%）零售指令缺失必要消歧信息（如用户拥有多张信用卡却只说“用信用卡”，而评估器只认唯一一张）；缺少搜索无结果或订单不可修改时的用户回退指令 | Issue `#70`；SABER 报告；官方 `τ³-bench` 博客 |
| 政策漏洞与工具实现 Bug | Airline Tasks `13, 29, 45`；`update_reservation_flights` | 存在通过升舱绕过基础经济舱修改限制（Task 45）或退重订绕过拒绝要求（Task 13）的政策漏洞；工具函数 `update_reservation_flights` 在修改航班时未同步更新 `cabin` 字段 | Issue `#77`；官方 `τ³-bench` 博客 |

SABER 技术报告的逻辑回归分析与人工重标进一步揭示了此类噪声的放大机制：由于 τ-bench 采用严苛的终态数据库全等哈希判分，写操作偏差（mutating mismatch）对任务成功几率造成极强惩罚——以 Claude 4 在航空域的表现为例，每增加一次写操作偏差使成功优势比降至 OR = 0.04（成功几率下降 96%），而非写操作偏差的 OR = 0.81（下降 19%）。大量错误标注与欠规范指令直接在数据层面形成虚假性能天花板——**航空域可达上限被人为压制在约 70%，零售域则被压制在约 92%**——不仅压低高能力模型得分，还遮蔽了前沿模型之间的真实能力分化。

### 用户模拟器高错误率与 `###STOP###` 终止门控漏判

τ-bench 依赖 `gpt-4-0613`（温度 1.0）扮演动态用户，并在用户输出特定终止符 `###STOP###`（或达到 30 步上限）时结束回合触发判分。公开审计在用户模拟器层面暴露出两类高影响误差。

一方面，**原班作者在 `τ²-bench`（arXiv:2506.07982v1, Appendix E）中对原模拟器的回溯审计**证实其自身误差极高：人工核查 100 段航空对话与 50 段零售对话后，发现航空域模拟器总错误率高达 **47%（47/100）**，其中直接破坏任务可解性的**致命错误（Critical Errors）占 13%（13/100）**、良性错误占 34%；零售域总错误率达 **40%（20/50）**，其中**致命错误占 12%（6/50）**、良性错误占 28%。这意味着即便被测智能体完全合规，模拟用户自身的致命失误仍会在两域分别制造约 12%–13% 的固有噪声下限。

另一方面，**`###STOP###` 终止门控导致了跨脚手架的系统性漏判**。由于 `tau-bench` 仅在回合被判定为 `done` 时才调用奖励计算，当某些通用型 Agent 脚手架（如 HAL Generalist）以单次收尾回复结束对话而未能诱导模拟用户输出 `###STOP###` 时，该回合便被直接跳过评分并记作失败。经 `YangzeLiu` 于 2026 年 11 月 1 日修订后的逐动作离线复核统计，HAL Generalist 脚手架在航空域**仅有 51.2% 的回合被实际评分**（48.8% 处于未评分状态），而同期 Tool-Calling 与 Few-Shot 脚手架的已评分率分别高达 **98.4% 与 98.7%**。对未评分回合进行离线补评后，Generalist 的汇总准确率从公开发布的 **0.300 跃升至 0.426（+12.6 个百分点）**，其与 Tool-Calling 在 9 个共有模型上原本报告的 **12.7 个百分点**差距几乎完全消失（收敛至 **0.1 个百分点**）。

## 预算公平性、统计口径与跨版本可比性核查（核查项 c）

上述数据、验证器与模拟器漏洞已经在公开排行榜和论文结论中引发了两位数级别的分数扭曲。下图并列呈现航空域假阳性捷径得分与修复缺陷前后的真实得分跃升，以直观展示正反两个方向上的失真量级。

### 试验协议核查与 `tau_bench/run.py:L89-L96` 异常归零对 `pass^k` 的非线性扭曲

就原论文声明的实验预算口径而言，Section 5 统一规定每项任务上限为 30 步智能体行动、智能体采样温度 0.0、用户模拟器温度 1.0，主结果 Table 2 统一运行至少 3 次独立试验（`num_trials >= 3`），Figure 4 则在 `k ∈ {1, 2, 4, 8, 16, 32}` 上对比全部通过概率 `pass^k` 与至少一次通过概率 `pass@k`。在公开文本范围内，**未发现原论文对不同模型在步数上限或采样温度上采用不一致声明的直接证据**。

然而，审阅官方评测入口 `tau_bench/run.py` 源码发现，评测脚手架在异常处理与重试预算上存在隐性不公。并发工作函数 `_run(idx)` 在第 74–96 行采用了无差别宽泛异常捕获 `except Exception as e:`：一旦 `agent.solve()` 抛出任何异常——包括外部 API 限流（429）、网络超时、网关断连或模型供应商偶发 5xx 报错——代码既不执行重试，也不将该崩溃样本从统计分母中剔除，而是直接写入 `reward=0.0` 与空轨迹 `traj=[]` 并纳入最终 `display_metrics(results)` 汇总（该代码级隐患亦在 `arXiv:2605.12131` 中被单列指认）。

在 `tau_bench/run.py` 的 `display_metrics` 函数中，`pass^k` 严格按照论文 Section 3 给出的无偏估计公式计算：

$$
\text{pass}^k = \mathbb{E}_{\text{task}} \left[ \frac{\binom{c}{k}}{\binom{n}{k}} \right]
$$

其中 $n$ 为每项任务运行的独立试验次数（`num_trials`），$c$ 为获得 `r = 1` 的成功次数。这种“异常即归零”机制对 `pass^k` 具有剧烈的**非线性悬崖效应**：假设某模型在某任务上本身具备 100% 稳定解题能力，在 `n = 3` 设定下仅因 API 偶发一次超时而被强制记为 `reward = 0.0`（`c` 由 3 降至 2），则该任务的 `pass^1` 从 1.000 降至 $\binom{2}{1}/\binom{3}{1} = 0.667$（下降 33.3 个百分点），而 `pass^3` 直接从 1.000 跌至 $\binom{2}{3}/\binom{3}{3} = 0.000$（下降 100.0 个百分点）。在 `n = 8` 设定下，若单次超时使 `c` 由 6 降至 5，则 `pass^1` 从 0.750 降至 0.625，`pass^4` 从 $\binom{6}{4}/\binom{8}{4} = 15/70 \approx 0.214$ 骤降三分之二至 $\binom{5}{4}/\binom{8}{4} = 5/70 \approx 0.071$，`pass^6` 则直接归零。因此，在 `--max-concurrency` 并发度相同但不同供应商 API 稳定性差异悬殊的横评中，`run.py` 会将**接口基础设施抖动直接混入模型一致性得分**，构成实质性的重试预算不公。

### 原论文内部统计验算与脚手架底层口径不对称

针对原论文 `arXiv:2406.12045v1` 内部数据一致性，本审计重点复核了 Section 5.2 与 Figure 5 的失败归因明细：论文报告在 `τ-retail` 上对 `gpt-4o` Function Calling 抽取 115 条轨迹（单次试验），其中 40 条失败、75 条成功，单次成功率为 75/115 = 65.22%（论文写作 65.2%）；在剔除 **4 条用户指令拼写/歧义错误（占全部失败的 4/40 = 10.00%）** 后，剩余 36 条智能体失败轨迹划分为四类——Partially resolve 33.3%（12/36 = 33.33%）、Wrong info 25.0%（9/36 = 25.00%）、Wrong decision 22.2%（8/36 = 22.22%）与 Wrong argument 19.4%（7/36 = 19.44%）。经逐项反推，四类精确计数 12 + 9 + 8 + 7 = 36 完全自洽，保留一位小数加总为 99.9% 属正常舍入误差，**此处未发现论文算术自相矛盾**。

但该核查同步暴露出两处方法论与脚手架口径细节。其一，原论文 Table 2 多轮平均（`n >= 3`）的 `gpt-4o` 零售 `pass^1` 为 61.2%，而 Section 5.2 失败分析所采样的单轮运行恰好高达 65.2%（高出 4.0 个百分点），且作者手工复核时自身就已剔除了 10.0% 源自用户指令歧义的失败轨迹。其二，在官方仓库代码实现中，GitHub Issue `#48` 指出 `ChatReActAgent`（`react`/`act` 策略）将工具调用返回值标记为 `"user"` 角色，而 `ToolCallingAgent`（原生 FC 策略）将其标记为 `"tool"` 角色，导致原论文 Figure 3 / Table 2 对比原生函数调用与文本 ReAct 时存在底层消息角色格式不对称。此外，官方仓库仅向零售域提供 `train/dev/test` 切分，航空域仅有 `test` 切分（Issue `#56`），且社区实测零售 `train` 切分难度远低于经人工校验的 `test` 切分，直接基于 `train` 做监督微调（SFT）反而拉低测试集表现（Issue `#63`）。

### 跨版本分母漂移、用户模型漂移与公开榜单透明度缺陷

在跨时间、跨论文的横向对比中，τ-bench 生态还存在三项显著的口径漂移。第一是**零售任务分母悄然变动（115 vs. 114）**：原论文 `arXiv:2406.12045v1`（Table 1、Section 5.2）、官方初代仓库及 SABER 报告均以 **115 项**作为零售测试集分母，而 Sierra 官方 2026 年 2 月发布的 `τ³-bench` 修复公告在统计修复比例时采用的分母为 **114 项**（26/114 = 22.81%），且未在初代仓库文档中提供删减或合并说明。第二是**默认用户模拟器由 `gpt-4-0613` 漂移至 `gpt-4o`**：原论文 Section 3 规定采用 `gpt-4-0613` 作为模拟用户，但官方 GitHub `README.md` 的标准运行示例命令已将参数修改为 `--user-model gpt-4o`；社区在 Issue `#66` 中公开质疑官方排行榜究竟采用何种用户模型与用户策略（`llm`、`react` 或 `verify`），凸显各家论文分数缺乏统一交互基座的现实困境。第三是**官方榜单元信息缺失**：行业评测解析文章（Layer3Labs，2026 年 9 月更新）指出，`taubench.com` 公开榜单未标注各模型的评测运行日期（导致无法区分基准迭代批次），且主榜单突出展示单次 `pass^1` 而弱化论文核心主张的多次一致率 `pass^8`，容易助长选择性报告高分单次结果的现象。

## 作者勘误与 v2/v3 修复状态追踪（核查项 d）

截至 2026 年 12 月，作者团队对上述问题的整体处置策略表现为“冻结初代论文与初代仓库 + 在新一代基准套件中重构修复”，并未向 `arXiv:2406.12045` 提交 v2/v3 勘误，也未在初代仓库合并关键验证器补丁。下表逐项汇总各项已证实缺陷在不同版本中的处置状态：

| 缺陷编号与简述 | 原论文 `arXiv:2406.12045v1` | 初代仓库 `sierra-research/tau-bench` (`59a200c`) | `τ²-bench` (`arXiv:2506.07982v1`) | `τ³-bench` (2026-02/03) | 第三方 `τ-Bench Verified` (SABER) |
| --- | --- | --- | --- | --- | --- |
| `few_shot_data/` 测试集泄漏（Issue `#99`） | 不适用（主表未测 few-shot） | **未修复**（Issue `#99` 仍开放） | 不适用（新框架重构） | 不适用（新套件替代） | 不适用 |
| 空响应 38% 与穷举 40% 捷径（ABC） | 未在 v1 勘误 | **未修复** | 引入分类断言（环境/通信/动作/自然语言断言）部分缓解 | 重构任务与断言体系 | 修复任务标注，未公开变更底层空操作逻辑 |
| `r_output` 裸子串与单边去逗号（Issue `#12`） | 未在 v1 勘误 | **未修复**（PR `#89` 仍开放未合并） | **未修复**（`evaluator_communicate.py:69-71` 保留同款代码） | 未见公开代码行级确认 | 未公开变更该验证函数 |
| 哈希 `250` vs `250.0` 失配（Issue `#97`） | 未在 v1 勘误 | **未修复**（Issue `#97` 仍开放） | 未见公开源码确认 | 未见公开代码行级确认 | 未公开变更哈希函数 |
| `calculate_reward` 污染 `self.actions`（Issue `#92`） | 未在 v1 勘误 | **未修复**（Issue `#92` 仍开放） | 改用新断言架构 | 新套件替代 | 不适用 |
| 航空/零售标注错误与欠规范指令 | 仅在 Section 5.2 提及剔除 4 例零售歧义 | **未修复**（PR `#80` 仅在 README 挂过时警告） | **未修复**（SABER 指出原两域任务未更新） | **官方修复**（航空 27/50，零售 26/114） | **独立全量修复**（50 航空 + 115 零售） |
| `gpt-4-0613` 模拟器高错误率（40%–47%） | 仅提及未来需改进模拟器 | 仓库增加 `react`/`verify` 模拟器策略与 `gpt-4o` 示例 | **量化披露**（Appendix E）并在 Telecom 引入受工具约束用户 | 扩展至语音与银行业务新套件 | 通过扩充用户指令消歧降低模拟器方差 |
| `run.py` 宽泛异常归零扭曲 `pass^k` | 未披露 | **未修复**（`tau_bench/run.py:L89-L96` 仍在） | 未见公开行级确认 | 未见公开行级确认 | 不适用 |

尽管官方在 2026 年 3 月 18 日通过 commit `59a200c`（PR `#80`）在初代仓库顶部添加了醒目的废弃警告并引导研究者转向 `τ³-bench`，但由于学术界仍有大量论文、强化学习训练环境（如直接以 `r_action` 作为奖励函数）及评测聚合框架持续克隆初代仓库或复用历史轨迹，初代仓库中尚未合并修复的代码缺陷仍在持续产生次生学术污染。

## 事实与推测边界、可证伪核心主张与独立复核方案

### 直接观察到的事实与推测性解释之严格区分

为恪守独立科研审计的认识论纪律，下表将本报告所有关键论断严格区分为“直接观察到的公开事实”与“推测性解释或尚待进一步实证的推断”：

| 审计维度 | 直接观察到的公开事实（可直接验证） | 推测性解释与推断边界（尚待更多实证） |
| --- | --- | --- |
| 测试集泄漏 | `few_shot_data/` 在 commit `59a200c` 中包含与测试集高度重合的示范（如 Line 17 与零售测试任务 38 完全同源），Issue `#99` 启发式归因命中零售 57/115 与航空 16/50 任务；HAL 于 2025 年 12 月据此移除该脚手架。 | 泄漏最可能源于后续构建 `few-shot` 策略时直接从早期试跑成功轨迹中采样，未做 `split` 隔离；该泄漏对 HAL 之外其他论文的实际涨分幅度因各论文未披露是否启用 `few-shot` 而无法统一量化。 |
| 评估器漏洞 | `base.py:148-161` 执行无边界裸子串匹配与单边去逗号；`consistent_hash` 对 `250` 与 `250.0` 输出不同 SHA-256；`calculate_reward` 回放标准动作污染 `self.actions`（影响 HAL 65.25% 航空记录）。 | `250` vs `250.0` 漏洞在真实前沿模型横评中触发的实际比例尚未经过全量轨迹重跑测量；裸子串匹配在非只读任务上仅当写操作正确时才掩盖数值回答错误，其跨模型排名翻转程度取决于各模型在短答案任务上的出错分布。 |
| 数据标注与模拟器噪声 | 官方 `τ³-bench` 修复了 54.0% 航空任务与 22.81% 零售任务，使航空 `pass^1` 提升 +14.0 至 +20.0 pp；SABER 检出 62.0% 航空与 46.1% 零售指令欠规范；`τ²-bench` 审计出模拟器总错误率 40%–47%。 | 原论文中 SOTA 模型在航空域得分（约 35%）远低于零售域（约 61%），推测有相当比例并非纯模型能力短板，而是航空域标注错误率与欠规范率双高叠加所致，但精确剥离“真实能力差距”与“基准噪声”需在修复版上对 2024 年旧模型重跑对照。 |
| 脚手架与统计偏差 | `run.py:L89-L96` 捕获所有 `Exception` 赋 `reward=0.0`；HAL Generalist 因缺少 `###STOP###` 仅 51.2% 回合获评分，离线补评后汇总准确率由 0.300 升至 0.426。 | 在 2024–2026 年第三方复现 `pass^8` 报告中，不同供应商接口限流率差异极可能被 `run.py` 误译为模型一致性劣势，但因绝大多数论文未公开包含 `info.error` 字段的原始 JSON 检查点，无法事后精确剥离崩溃占比。 |

### 可证伪的核心审计主张

本报告提出以下四项**可被独立第三方直接证伪**的核心主张：

1. **主张一（测试集示范泄漏）**：在 `sierra-research/tau-bench` commit `59a200c` 的 `few_shot_data/` 中，`MockRetailDomainEnv-few_shot.jsonl` 第 17 行与零售测试任务 38（`tasks_test.py:1256`）存在逐项重合，且按 Issue `#99` 启发式规则可在零售测试集命中 57/115 项（49.57%）、航空测试集命中 16/50 项（32.00%）。**证伪条件**：若在 commit `59a200c` 上核验发现第 17 行与任务 38 无内容重合，或按相同 `user_id` 与 Jaccard 阈值复现后命中数显著低于上述数值，则该主张被推翻。
2. **主张二（验证器双向代码缺陷）**：在 commit `59a200c` 的 `tau_bench/envs/base.py` 中，无需任何真实 LLM 调用即可构造出满足以下三项的确定性反例——(a) 航空任务 44 回答错误行李数（如 `"6 bags ... 2024-05-16"`）获得总分 `1.0`；(b) 航空任务 0 以等价浮点 `250.0` 支付获得总分 `0.0`；(c) 执行一次 `calculate_reward()` 后 `env.actions` 长度增加并包含标准答案动作。**证伪条件**：若在未修改源码的 commit `59a200c` 环境下上述任一反例未按预期触发，则对应子主张即被证伪。
3. **主张三（高比例基准噪声导致系统性低估）**：初代 τ-bench 的航空域测试集存在超过半数（27/50）需修复的任务缺陷，修正这些缺陷后前沿模型在航空域的 `pass^1` 得分将出现两位数（≥10 个百分点）的系统性跃升。**证伪条件**：若对照 `τ³-bench` 修复前后任务 diff 并在相同模型、温度与用户模拟器下重跑，多数模型航空域得分变化幅度小于 5 个百分点，则该主张被推翻。
4. **主张四（异常归零机制破坏 `pass^k` 统计有效性）**：在 `tau_bench/run.py` 的当前实现中，任何单次网络或 API 异常都会直接计入 `display_metrics` 的 `num_trials` 分母并令 `reward=0.0`，在 `n = 3` 设定下可将原本满分任务的 `pass^3` 直接压零。**证伪条件**：若在 `tau_bench/run.py` 中存在对 `info["error"]` 的过滤逻辑或自动重试机制使崩溃样本不计入 `c_per_task_id` 与 `num_trials`，则该主张被证伪。

### 证据边界与未核验盲区说明

独立审计同样必须如实交代未能核验的盲区。首先，在本次公开材料提取中，原论文 `arXiv:2406.12045v1` 与 ICLR 2025 PDF 的 **Table 2 完整数值网格与 Figure 3 全部柱状图精确读数**未能逐格获取，因此本报告**不对原论文 Table 2 所有模型（如 Claude-3、Gemini-1.5、Mistral、Llama-3-70B）的跨行/跨列算术一致性下结论**，仅核实了文本正文中明确提及的 `gpt-4o` 数据与 Section 5.2 / Figure 5 失败分解的算术自洽性。其次，ABC 论文（arXiv:2507.02825v5）中关于“穷举所有答案虚高 40%”的 Appendix E 具体实现细节与精确分母未在公开可提取文本中完整呈现，本报告对该 40% 幅度的采信源自该论文正文与多方综述引述，并明确保留其分母待核查的限定。最后，`τ³-bench` 2026 年 2 月修复博客中的逐模型完整前后对比表系网页交互图表渲染，公开文本仅披露了汇总区间（航空 `pass^1` +14.0 至 +20.0 pp、零售 -0.4 至 +5.5 pp）及 GPT-5.2 (high) 航空 `pass^4` 单点案例（50.0% → 72.0%），未能核验其余单个模型的精确波动。

### 零 API 成本独立复核方案

任何具备基础 Python 环境的科研人员均可在**零大模型 API 费用**条件下，按以下步骤独立复现本报告的全部核心代码级与数据级发现：

1. **锁定官方仓库审计基线**：克隆 `https://github.com/sierra-research/tau-bench` 并检出 commit `59a200c`，核对 `README.md` 顶部的废弃警告以及 `git log` 中 PR `#80` 与 `few_shot_data/` 提交记录。
2. **复核 `few_shot_data/` 测试集泄漏（Issue `#99`）**：直接比对 `few_shot_data/MockRetailDomainEnv-few_shot.jsonl` 第 17 行与 `tau_bench/envs/retail/tasks_test.py` 第 1256 行附近的任务 38 与任务 36；如需全量自动化复核，可运行 Issue `#99` 提供的开源检测工具 `https://github.com/Yuming-Yang/benchlint`（`uv run benchlint scan targets/tau-bench --fail-on never | grep fewshot-leak`）。
3. **复核裸子串误匹配、单边去逗号与 `calculate_reward` 轨迹污染（Issues `#12`, `#92`）**：审阅 `tau_bench/envs/base.py:148-161` 确认裸子串表达式；以 `user_strategy="human"` 桩代码实例化航空任务 44，向环境注入包含 `"6 bags ... 2024-05-16"` 的回复并调用 `env.calculate_reward()`，验证返回 `reward == 1.0`；同时在调用 `calculate_reward()` 前后打印 `len(env.actions)`，验证标准动作被直接追加至 `env.actions` 末尾。
4. **复核数据库哈希 `250` vs `250.0` 假阴性（Issue `#97`）**：在航空任务 0（`mia_li_3668`）上分别以整数 `250` 与浮点 `250.0` 构造支付记录并调用 `consistent_hash(to_hashable(env.data))`，验证两者的 Python 相等性为 `True` 但 SHA-256 哈希不等且导致 `reward` 由 `1.0` 变为 `0.0`。
5. **复核 `run.py` 异常吞噬与任务标注冲突**：审阅 `tau_bench/run.py:L74-L96` 确认宽泛 `except Exception` 赋 `reward=0.0` 且无重试，审阅 `display_metrics` 确认 `comb(c, k) / comb(num_trials, k)` 未剔除 `info` 中包含 `"error"` 键的崩溃记录；随后对照 `https://taubench.com/blog/tau3-task-fixes.html` 与 `https://cdn.amazon.science/74/ec/867848fa44bda73d6237dfd6183d/saber-tau-bench-verified.pdf` 抽检航空任务 19、26、27 及零售任务 12、18 的标准动作与对应领域政策条款。

**给后续研究者的实操底线建议**：在 2026 年及以后的对话式工具智能体评测中，应全面停用初代 `sierra-research/tau-bench` 仓库的默认任务与 `few-shot` 策略，改用已修复标注的 `τ³-bench` 或 `τ-Bench Verified`；同时在任何自建评测脚手架中强制执行四项底线——(1) 上线前运行“空响应代理”与“穷举代理”健全性测试并要求得分趋近于零；(2) 对数值与字符串输出校验统一做双边规范化、JSON 数值类型归一化及整词边界匹配；(3) 彻底隔离验证器与运行轨迹状态，严禁在 `calculate_reward` 中复用 `self.step()`；(4) 将基础设施异常（超时/限流）与智能体能力失败严格分账，并在报告结果时同步披露基准版本、任务分母、用户模拟器精确版本号、运行日期以及 `pass^1` 与 `pass^k` 双指标。

## 参考来源链接（Gemini Deep Research 自动检索）

1. [arxiv.org A Benchmark for Tool-Agent-User Interaction in Real-World Domains Opens in a new window](https://arxiv.org/abs/2406.12045)
2. [github.com sierra-research/tau-bench: Code and Data for Tau-Bench · GitHub Opens in a new window](https://github.com/sierra-research/tau-bench)
3. [github.com Activity · sierra-research/tau-bench - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/activity?ref=main)
4. [openreview.net τ-BENCH: A BENCHMARK FOR TOOL-AGENT-USER Opens in a new window](https://openreview.net/pdf?id=roNSXZpUDN)
5. [arxiv.org Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://arxiv.org/html/2507.02825v5)
6. [cdn.amazon.science SABER: SMALL ACTIONS, BIG ERRORS — SAFE- - Amazon Science Opens in a new window](https://cdn.amazon.science/74/ec/867848fa44bda73d6237dfd6183d/saber-tau-bench-verified.pdf)
7. [taubench.com τ³-Bench: Fixing Airline + Retail Opens in a new window](https://taubench.com/blog/tau3-task-fixes.html)
8. [arxiv.org Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://arxiv.org/pdf/2507.02825)
9. [huggingface.co agent-evals/hal_traces · Three reproducible measurement issues in Opens in a new window](https://huggingface.co/datasets/agent-evals/hal_traces/discussions/9)
10. [github.com few_shot_data contains conversations for test-split tasks #99 - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/99)
11. [arxiv.org Opens in a new window](https://arxiv.org/pdf/2406.12045)
12. [github.com Activity · sierra-research/tau-bench - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/activity)
13. [github.com Concerns about scoring expected outputs #12 - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/12)
14. [layer3labs.io Tau Bench Explained: What the Agent Benchmark Measures Opens in a new window](https://www.layer3labs.io/guides/tau-bench-explained)
15. [github.com tau-bench/README.md at main - sierra-research - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/blob/main/README.md)
16. [blog.csdn.net τ-bench：重塑Agent评估的工具-代理-用户交互基准原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/shizheng_Li/article/details/155633756)
17. [openreview.net {$\tau$}-bench: A Benchmark for... - OpenReview Opens in a new window](https://openreview.net/forum?id=roNSXZpUDN)
18. [github.com Issues · sierra-research/tau-bench - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues)
19. [hub.harborframework.com sierra-research/tau3-bench - Harbor Hub Opens in a new window](https://hub.harborframework.com/orgs/sierra-research/datasets/tau3-bench)
20. [arxiv.org 𝜏^2-Bench: Evaluating Conversational Agents in a Dual-Control Opens in a new window](https://arxiv.org/html/2506.07982v1)
21. [arxiv.org Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://arxiv.org/abs/2507.02825)
22. [arxiv.org The Missing Infrastructure for AI Agent Evaluation - arXiv Opens in a new window](https://arxiv.org/html/2510.11977)
23. [github.com Error in Ground truth Airline task 26, 27 #37 - tau-bench - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/37)
24. [github.com Opens in a new window](https://github.com/sierra-research/tau-bench/blob/main/tau_bench/run.py)
25. [evalevalai.com AI evals are becoming the new compute bottleneck Opens in a new window](https://evalevalai.com/research/2026/04/29/eval-costs-bottleneck/)
26. [dev.to How to Evaluate AI Agents in 2026: Outcomes, pass^k, Broken Opens in a new window](https://dev.to/hussnainoffical/how-to-evaluate-ai-agents-in-2026-outcomes-passk-broken-benchmarks-and-the-traces-that-tell-you-1fh0)
27. [themoonlight.io [Literature Review] Establishing Best Practices for Building Rigorous Opens in a new window](https://www.themoonlight.io/en/review/establishing-best-practices-for-building-rigorous-agentic-benchmarks)
28. [arxiv.org An Empirical Study of Oracle Failures and Configuration-Dependent Opens in a new window](https://arxiv.org/html/2610.16067)
29. [github.com Database hash treats 250 and 250.0 as different, so a correct Opens in a new window](https://github.com/sierra-research/tau-bench/issues/97)
30. [github.com awesome-evals/PATTERNS.md at main - GitHub Opens in a new window](https://github.com/benchflow-ai/awesome-evals/blob/main/PATTERNS.md)
31. [huggingface.co arxiv:2406.12045 — tau-bench: A Benchmark for Tool-Agent-User Opens in a new window](https://huggingface.co/datasets/rl-llm-wiki/knowledge-base/commit/97ddad4b69f003ff813a85aad031107d334b102b)
32. [arxiv.org Silent Instrument Errors Reorder Agent Leaderboards - arXiv Opens in a new window](https://arxiv.org/pdf/2611.04399)
33. [arxiv.org An Empirical Study of Oracle Failures and Configuration-Dependent Opens in a new window](https://arxiv.org/pdf/2610.16067)
34. [github.com Airline Task 19 ground truth conflicts with the policy #35 - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/35)
35. [arxiv.org τ2-Bench: Evaluating Conversational Agents in a Dual-Control Opens in a new window](https://arxiv.org/pdf/2506.07982)
36. [arxiv.org Rollout Cards: A Reproducibility Standard for Agent Research - arXiv Opens in a new window](https://arxiv.org/pdf/2605.12131)
37. [research.rudrite.com τ-bench: Tool-Agent-User Interaction in Real-World Domains Opens in a new window](https://research.rudrite.com/tau-bench)
38. [coarena.ai τ-bench - Coarena Opens in a new window](https://coarena.ai/benchmark/catalog/tau-bench)
39. [github.com tau-bench - RL Experiments & Contribution in Retail Scenario - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/63)
40. [github.com Confusion regarding the leaderboard · Issue #66 - tau-bench - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/66)
41. [aiengineeringinsider.com Agent Evaluation: Benchmarks, pass^k and Trajectory Evals Opens in a new window](https://www.aiengineeringinsider.com/learn/agent-evaluation-and-benchmarks)
42. [rdi.berkeley.edu LLM Agent Evaluations & Project Overview - Berkeley RDI Opens in a new window](https://rdi.berkeley.edu/agentic-ai/slides/LLM%20Agent%20Evaluations%20&%20Project%20Overview.pdf)
43. [github.com GitHub - leijingqiu3-ops/AgentAttest: Deterministic acceptance Opens in a new window](https://github.com/leijingqiu3-ops/AgentAttest)
44. [github.com CatchBench: a benchmark for auditing agent failures across the full Opens in a new window](https://github.com/yzhao062/catchbench)
45. [github.com WhissleAI/tau2-bench-w: τ-Bench: A Benchmark for Tool-Agent-User Opens in a new window](https://github.com/WhissleAI/tau2-bench-w)
46. [arxiv.org An Evaluation of Data Leakage Risks in Tool-Using LLM Agents in Opens in a new window](https://arxiv.org/html/2606.17114v1)
47. [auditcommons.org AI Auditing Resources: Papers, Tools & Benchmarks | Audit Commons Opens in a new window](https://auditcommons.org/resources/)
48. [github.com LLM 评测 - GitHub Opens in a new window](https://github.com/Hello-Word-JAVA/ai-system-design-guide-zh-cn/blob/main/14-evaluation-and-observability/01-llm-evaluation.md)
49. [github.com tau-bench-judge-audit/docs/DECISIONS.md at main - GitHub Opens in a new window](https://github.com/hagverdiyevr/tau-bench-judge-audit/blob/main/docs/DECISIONS.md)
50. [osworld-v1.xlang.ai OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks Opens in a new window](https://osworld-v1.xlang.ai/)
51. [github.com GitHub - xlang-ai/OSWorld: [NeurIPS 2024] OSWorld: Benchmarking Opens in a new window](https://github.com/xlang-ai/osworld)
52. [testmuai.com OSWorld Benchmark: Tasks, Scoring and How to Run It - TestMu AI Opens in a new window](https://www.testmuai.com/blog/osworld/)
53. [arxiv.org Automated Benchmark Auditing for AI Agents and Large Language Opens in a new window](https://arxiv.org/html/2605.26079v1)
54. [tessary.ai OSWorld vs. OSWorld-Verified - Tessary Opens in a new window](https://tessary.ai/answers/osworld/osworld-vs-osworld-verified)
55. [youtube.com What is Osworld Verified? - YouTube Opens in a new window](https://www.youtube.com/watch?v=UeIQXIOVLWI)
56. [huggingface.co Question about OSWorld-Verified evaluation settings for Qwen3.5-9B Opens in a new window](https://huggingface.co/Qwen/Qwen3.5-9B/discussions/54)
57. [researchgate.net Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://www.researchgate.net/publication/393378905_Establishing_Best_Practices_for_Building_Rigorous_Agentic_Benchmarks)
58. [huggingface.co Daily Papers - Hugging Face Opens in a new window](https://huggingface.co/papers?q=testbench%20results)
59. [cs336.stanford.edu Trace - lecture_12 - Stanford CS336 Opens in a new window](https://cs336.stanford.edu/lectures/?trace=lecture_12)
60. [github.com js-lee-AI/awesome-agent-loop-papers - GitHub Opens in a new window](https://github.com/js-lee-AI/awesome-agent-loop-papers)
61. [scite.ai Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://scite.ai/reports/establishing-best-practices-for-building-gZ56XWO9)
62. [github.com Evaluation gaps for confidence calibrated B2B sales agents lessons Opens in a new window](https://github.com/sierra-research/tau-bench/issues/82)
63. [openreview.net ACID-Bench: Measurement Contracts for State-Changing Tool Agents Opens in a new window](https://openreview.net/pdf/ccf7b6321bc0aee8933b2b5b08657a7a90d3dde4.pdf)
64. [openreview.net Automata from Agent Traces: Failure and Next-Step Prediction Opens in a new window](https://openreview.net/pdf?id=1cprFkvFT0)
65. [continuousfunction.ai Evaluation: Testing a Claim — Continuous Function Opens in a new window](https://continuousfunction.ai/ai-lab/transformers/evaluation-falsification/)
66. [rdi.berkeley.edu Agentbeats Competition Info Session - Berkeley RDI Opens in a new window](https://rdi.berkeley.edu/assets/agentbeats-competition-info-session-deck.pdf)
67. [github.com Error for ground truth in airline task 2 · Issue #41 · sierra-research Opens in a new window](https://github.com/sierra-research/tau-bench/issues/41)
68. [github.com Airline gold-action inconsistency: tasks 26 (IFOYYZ) and 33 ... - GitHub Opens in a new window](https://github.com/sierra-research/tau-bench/issues/85)
69. [taubench.com τ-bench — Benchmarking AI Agents on Real-World Tasks Opens in a new window](https://taubench.com/)
70. [medium.com Auditing Your Eval Suite: Null Agents, Master-Key Attacks and Eval Opens in a new window](https://medium.com/@Micheal-Lanham/auditing-your-eval-suite-null-agents-master-key-attacks-and-eval-drift-25b1c16c1d43)
71. [aievals.co How to Evaluate an RL Environment (Checklist) - AI Evals Opens in a new window](https://www.aievals.co/learn/rl-environments/how-to-evaluate-an-rl-environment)
72. [github.com LLM360/tau2-bench: τ-Bench: A Benchmark for Tool-Agent ... - GitHub Opens in a new window](https://github.com/LLM360/tau2-bench)
73. [kdd-eval-workshop.github.io How Many Tasks Are Enough for Agent Benchmark Decisions? A Opens in a new window](https://kdd-eval-workshop.github.io/agenticai-evaluation-kdd2026/assets/papers/92_How_Many_Tasks_Are_Enough_f.pdf)
74. [openreview.net FOR LLM AGENTS - OpenReview Opens in a new window](https://openreview.net/pdf/12fe5bc9b4808038a58b2e3f71a27586ec89d670.pdf)
75. [huggingface.co 1.89 kB - Hugging Face Opens in a new window](https://huggingface.co/datasets/Jarrodbarnes/tau2-sft-v4-dataset/resolve/main/README.md?download=true)
76. [arxiv.org Opens in a new window](https://arxiv.org/html/2406.12045v1)
77. [traversaal.ai Holistic Agent Benchmark Evaluation: How HAL's Multi-Benchmark Opens in a new window](https://traversaal.ai/blog/holistic-agent-benchmark-evaluation-hal-multi-benchmark-harness)
78. [arxiv.org When Partial LLM-Agent Evaluations Support a Decision - arXiv Opens in a new window](https://arxiv.org/pdf/2608.02444)
79. [socalaihub.org The AI Test That Fixed Cheating and Broke Grading - SoCal AI Opens in a new window](https://socalaihub.org/insights/the-ai-test-that-fixed-cheating-and-broke-grading-cmwdq5fx)
80. [openreview.net How Reliable Are Agent Leaderboards? A Variance-Decomposition Opens in a new window](https://openreview.net/attachment?id=GAu4q6OkLI&name=pdf)
81. [ashvin.au Benchmarking the Harness - Ashvin Parameswaran Opens in a new window](https://ashvin.au/blog/2026/09/22/benchmarking-the-harness/)
82. [huggingface.co τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Opens in a new window](https://huggingface.co/papers/2406.12045)
83. [openreview.net Revision History for Addressing W2-part-1 - OpenReview Opens in a new window](https://openreview.net/revisions?id=PZw2NHOYZ2)
84. [juliodosreis.com tau-bench: A Benchmark for Tool-Agent-User Interaction in Real Opens in a new window](https://juliodosreis.com/awesome-agenticsystems/papers/tau-bench-2024/)
85. [openreview.net Revision History for Author Response to Reviewer ce5C Opens in a new window](https://openreview.net/revisions?id=QD4oAMJtZM)
86. [openreview.net Non-Collaborative User Simulators for Tool Agents - OpenReview Opens in a new window](https://openreview.net/forum?id=UAUimofy3W)
87. [github.com GitHub - vaibhav4046/taubench-reliability: Reliability (pass^k) study Opens in a new window](https://github.com/vaibhav4046/taubench-reliability)
88. [arxiv.org Bench: An Environment for End-To-End, Realistic Agent Construction Opens in a new window](https://arxiv.org/html/2609.04611v1)
89. [sage.cs.princeton.edu Emerging Trends in AI Agent Evaluation Opens in a new window](https://sage.cs.princeton.edu/trends/)
90. [prasad.tech Designing a reward verifier for agent RL on tau-bench Opens in a new window](https://prasad.tech/blog/verifier-design-agent-rl/)
91. [causamind.com Benchmark Issues BI-2026-035 — CausaMind Opens in a new window](https://causamind.com/benchmark-issues/BI-2026-035)
92. [arxiv.org Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://arxiv.org/pdf/2507.02825?)
93. [arxiv.org Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://arxiv.org/html/2507.02825v4)
94. [blog.csdn.net τ-bench 实战：用工具-代理-用户交互基准重塑Agent 评估 - CSDN博客 Opens in a new window](https://blog.csdn.net/weixin_35756373/article/details/171750326)
95. [openreview.net Evaluating Test-Time Scaling of General LLM Agents - OpenReview Opens in a new window](https://openreview.net/pdf/0bdaf517bd6b7e7e7a99adf25669aef3dcbdaac4.pdf)
96. [openreview.net Where Knowledge and Authority Sit Changes What an Agent Opens in a new window](https://openreview.net/pdf?id=35OVHaxYZW)
97. [openreview.net TORIES - OpenReview Opens in a new window](https://openreview.net/pdf?id=OF7clvRJAU)
98. [openreview.net Trinity: An Evolved LLM Coordinator - OpenReview Opens in a new window](https://openreview.net/forum?id=5HaRjXai12)
99. [openreview.net LLM-as-AgentCompiler: Towards an extremely easy paradigm for Opens in a new window](https://openreview.net/pdf/0fe9f1ca9b4b6d4665bb2aa01976b3480bbf1cc6.pdf)
100. [openreview.net ATOD: AN EVALUATION FRAMEWORK AND BENCH - OpenReview Opens in a new window](https://openreview.net/pdf/299964fa4d63f1a87c85428fe6a50c1caa9d815e.pdf)
101. [openreview.net POWERBENCH: A BENCHMARK FOR AGENTIC RE - OpenReview Opens in a new window](https://openreview.net/pdf?id=YLdRTwKjb9)
102. [openreview.net Establishing Best Practices for Building Rigorous Agentic Benchmarks Opens in a new window](https://openreview.net/pdf?id=E58HNCqoaA)
