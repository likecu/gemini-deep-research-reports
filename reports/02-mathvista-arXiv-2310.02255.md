<!-- Generated via Gemini Deep Research (https://gemini.google.com/app/4208be5a5b87a1e3) on 2026-12-29 -->
<!-- Audit guidelines: https://github.com/stlin256/paper-broadside/blob/main/AGENTS.md -->

# MathVista（arXiv:2310.02255）独立科研审计报告：官方计分器回退偏置、表 2 分母口径异常与非视觉捷径复核

本次独立科研审计以多模态数学推理基准论文 **MathVista: Evaluating Mathematical Reasoning of Foundation Models in Visual Contexts**（Pan Lu 等，arXiv:2310.02255v3，ICLR 2024 Oral） 为单一审计标的，严格依据公开论文版本、官方代码仓库 `lupantech/MathVista`、HuggingFace 数据集 `AI4Math/MathVista` 以及下游主流评测框架 `lmms-eval`、`VLMEvalKit` 的可验证记录，对计分逻辑、统计口径、非视觉捷径与跨框架一致性进行核查。

审计发现两项可直接复现的核心问题与两项生态级结构风险。第一，官方计分脚本 `evaluation/calculate_score.py` 的默认配置（`ignore_empty_extractions=False`）会将选择题中的空字符串、拒答短语（如 `"N/A"`、`"Cannot be determined"`、`"None"`）以及越界选项字母（如是非题输出 `"C"`）全部送入 `get_most_similar()` 执行 Levenshtein 编辑距离最近邻匹配，从而产生偏向短选项或首选项的确定性猜中偏差。该缺陷已获原作者在 GitHub Issue `#41` 与 PR `#42` 中确认：在官方 `results/` 目录公开的 33 份 `testmini` 结果文件中，共造成 **747 条**（670 条拒答 + 77 条越界字母）本应判错的样本被计为正确；启用修正参数后，多模态模型得分变动为 **0 至 −2.7 个百分点（pp）**，而纯文本 LLM 基线最高骤降 **−11.4 pp**（`GPT-4 2-shot CoT` 从论文报告的 **29.2%** 跌至 **17.8%**，几乎回落至 **17.9%** 的随机猜测水平）。尽管 PR `#42` 扩展了 `--ignore_empty_extractions` 的拦截范围，作者为维持历史榜单可比性仍保留 `False` 为默认行为，且未对已发表的 ICLR 2024 / arXiv `v3` 论文表格发布勘误。

第二，对 ICLR 2024 正式版 Table 2 数值执行精确整数分母反演核查表明：论文中 13 行模型与启发式基线的 `ALL` 指标均与五大任务类型的精确样本划分（`FQA=269, GPS=208, MWP=186, TQA=158, VQA=179`，合计 1,000 题）严格吻合，不存在将任务宏平均冒充微平均的汇总矛盾；但 Table 2 中的 **3 行 Zero-shot LLM**（`Zero-shot ChatGPT`、`Zero-shot GPT-4`、`Zero-shot Claude-2`）在 7 项数学技能分栏中有 **15/21 个单元格** 无法与其余 10 行严格服从的标准技能分母（`ALG=281, ARI=353, GEO=239, LOG=37, NUM=144, SCI=122, STA=301`）兼容，并在邻近区间内一致指向更小的技能分母（如 `SCI=118`、`NUM=141`、`ALG=274`）；同时，Table 2 人类表现行报告的 `ALL = 60.3%` 比其五大任务按标准权重加权的 `59.70%` 高出 **0.60 pp**。需如实说明，由于 `test` 集（5,141 题）标准答案未公开，且公开材料中缺乏针对 `testmini` 全量 1,000 题的独立人工重标注清单，本报告仅就公开可验证的代码、表格与历史日志给出确定性结论，对未证实的成因严格标明为推测性解释。

## 审计标的与公开证据基线

MathVista 整合了 28 个既有公开多模态数据集与 3 个新标注数据集（`IQTest`、`FunctionQA`、`PaperQA`，共 736 题），总计 6,141 个样本，划分为公开答案的 `testmini` 子集（1,000 题，包含 540 道选择题 `multi_choice` 与 460 道开放作答题 `free_form`）和隐藏答案的 `test` 子集（5,141 题）。社区绝大多数论文与评测工具链（包括原论文 Table 2、`VLMEvalKit` 与 `lmms-eval`）均以 `testmini` 1,000 题作为事实上的核心评测集。下表汇总了本次审计追踪的全部公开材料、版本号及验证状态。

| 证据类别 | 公开标识 / URL | 版本 / 关键 Commit SHA | 审计核查范围与证据状态 |
| --- | --- | --- | --- |
| 论文预印本 | `https://arxiv.org/abs/2310.02255` | `v1`（2023-10-03）、`v2`（2023-10-25）、`v3`（2024-01-21，116 页） | 核查版本历史；自 `v3` 后未再发布 arXiv 修订版 |
| 顶会正式版 | `https://proceedings.iclr.cc/paper_files/paper/2024/file/663bce02a0050c4a11f1eb8a7f1429d3-Paper-Conference.pdf` | ICLR 2024 Oral Camera-Ready | 提取 Table 2 原始数值，反演任务/技能分母与 `ALL` 汇总口径 |
| 官方计分脚本 | `https://raw.githubusercontent.com/lupantech/MathVista/main/evaluation/calculate_score.py` | `main` 分支（含 Issue `#19` / `#41` 与 PR `#42` 合并后代码） | 逐行审查 `normalize_extracted_answer`、`get_most_similar`、`is_non_answer`；注：PR `#42` 精确 merge SHA 未能在静态网页快照中直接获取，需本地 `git log` 复核 |
| 官方抽取脚本 | `https://github.com/lupantech/MathVista/blob/f036866d1e4de05a8311e0e9216010555da39ea9/evaluation/extract_answer.py` | 历史快照 `f036866d1e4de05a8311e0e9216010555da39ea9` | 核查早期抽取接口及 Issue `#32` 反映的 Azure API 迁移差异 |
| 官方公开数据集 | `https://huggingface.co/datasets/AI4Math/MathVista` | `9d44aa58a6f60429f41df0aefd4bc4b8a2b6ba69`（2024-01-12）、`f08d1ce515d59771d4fb370b6afcea0287e30d35` | 确认 `default/testmini/0000.parquet` 保持 1,000 行 12 列但 sha256 曾变更（`8913853 → 373f6c0`）；`default/test/0000.parquet` sha256 变更（`d482710 → 4212a3a`）且 `0001.parquet` 被删除 |
| 下游评测框架 | `EvolvingLMMs-Lab/lmms-eval`、`open-compass/VLMEvalKit` | `lmms-eval` Issue `#1546` / PR `#1553`、Issue `#1572`；`VLMEvalKit` `image_vqa.py` / `mathvista.py` | 交叉比对 MCQ/自由作答抽取规则与跨框架得分漂移 |

## 核心缺陷一：官方计分器 Levenshtein 最近邻回退引发的系统性分数虚高

在 MathVista 官方评测流水线中，模型响应先经由 `extract_answer.py` 抽取候选答案，再交由 `evaluation/calculate_score.py` 中的 `normalize_extracted_answer()` 执行标准化，最后由 `safe_equal()` 判定正误。针对占 `testmini` 样本总量 54.0%（540/1,000）的选择题（`question_type == 'multi_choice'`），当前 `main` 分支中 `normalize_extracted_answer()` 按以下四个顺序步骤处理输入：

1. 将 `extraction` 转为去除首尾空白的字符串；仅当调用方显式传入 `ignore_empty_extractions=True` 时，才执行 `is_non_answer(extraction, choices)` 检查空串或匹配 `NON_ANSWER_PATTERN` 的拒答短语并返回 `None。
2. 使用正则 `r'\(([a-zA-Z])\)'` 尝试从形如 `"(A) text"` 的输出中提取圆括号内单字母并转为大写（源码逻辑为 `letter[0].upper()`）。
3. 构造合法选项字母列表 `sequential_characters = [chr(ord('A') + i) for i in range(len(choices))]`；若 `extraction` 精确位于该列表中，则映射为对应索引的选项文本。
4. 若上述精确字母匹配失败，且未在 `ignore_empty_extractions=True` 条件下触发越界单字母拦截分支，则代码**无条件落入 `else` 分支**，调用 `get_most_similar(extraction, choices)`，并紧随其后执行 `assert normalized_extraction in choices。

该缺陷的核心机制源于默认参数 `ignore_empty_extractions=False` 与 `get_most_similar()` 实现方式的叠加效应。函数 `get_most_similar(prediction, choices)` 逐一计算预测串与每个候选选项文本的 Levenshtein 编辑距离，再通过 `distances.index(min(distances))` 返回最小距离首次出现的选项。这一回退逻辑原本旨在容忍模型复述选项文本时的轻微拼写偏差，但在实际评测中却诱发了三重确定性扭曲。首先，当模型因缺乏视觉输入或无法求解而诚实输出 `""`、`"N/A"`、`"None"`、`"Cannot be determined"` 等非答案时，默认路径不会将其判错，而是强行映射至某个合法选项，等同于把拒答转化为“免费猜题”。其次，编辑距离与 Python `list.index()` 破平局规则共同制造了**短选项偏置**与**首选项（Index 0）偏置**：在二元是非题 `["Yes", "No"]` 上，`""`（距离 `[3, 2]`）、`"N/A"`（`[3, 2]`）、`"None"`（`[4, 2]`）及越界字母 `"C"`（`[3, 2]`）因 `"No"` 字符更短而全部确定性落入 `"No"`；而较长拒答 `"Cannot be determined"` 与两选项编辑距离相等（`[19, 19]`），被 `index()` 确定性映射为索引 0（`"Yes"`）；同理，在等长数值选项 `["1", "2", "3", "4"]` 或 `["10", "20", "30", "40"]` 上，等距拒答一律导向首选项。第三，即便开启 `--ignore_empty_extractions`，代码仍存在残余格式边界漏洞：正则 `r'\(([a-zA-Z])\)'` 不匹配无括号小写单字母（如 `"a"`）或带尾随句点的字母（如 `"B."`），且越界字母守卫条件 `extraction.upper() not in sequential_characters` 不会拦截合法选项的小写形式 `"a"`，导致两者双双落入 `get_most_similar()`——实测显示，`"B."` 在 `["12", "15", "18", "21"]` 上因等距 `[2, 2, 2, 2]` 被误判为选项 A（`"12"`），而 `"a"` 在 `["3/11", "8/11", "6/11", "3/5"]` 上因最短距离 `[4, 4, 4, 3]` 被误判为选项 D（`"3/5"`）。

这一代码缺陷在实证层面造成了高度非对称的分数扭曲。根据 GitHub Issue `lupantech/MathVista#41` 中 `@damienen` 提交的复现报告及维护者 `@lupantech` 在 `main` 分支上的官方确认，在官方 `results/` 目录保存的 33 份历史 `testmini` 结果文件中，共有 **670 条** 抽取为 `"N/A"`、`"Cannot be determined"` 或 `"None"` 的样本以及 **77 条** 越界单字母样本被默认计分器判为正确（例如 `pid 39` 在三份独立运行记录中均借此得分）。启用 PR `#42` 扩展后的 `--ignore_empty_extractions` 重新计分时，两类模型的变动幅度形成悬殊对比：多模态模型因能够读取图像且较少拒答，得分变动仅为 **0 至 −2.7 pp**；而纯文本 LLM 基线因缺少图像信息频繁回复 `"N/A"`，一旦取消回退红利，得分最高暴跌 **−11.4 pp**，其中 `GPT-4 2-shot CoT` 从论文 Table 2 广泛引用的 **29.2%** 直降至 **17.8%**。

官方的修复路径同样留下持续性风险。仓库早在 Issue `#19` 时曾引入 `--ignore_empty_extractions`，但旧实现仅过滤空字符串 `""`，漏掉了 `"N/A"` 等非答案短语及越界选项字母。PR `#42` 虽通过引入 `is_non_answer()`、`NON_ANSWER_PATTERN` 正则与越界字母守卫分支修补了上述两类主要问题，但维护者出于“保持与既有结果可比”的考虑，刻意维持默认参数为 `ignore_empty_extractions=False`，仅在 Issue 评论中建议新评测显式开启该标志。其直接后果是：任何沿用默认命令运行的复现脚本仍会静默复现虚高偏置，且 ICLR 2024 正式论文与 arXiv `v3` 中的历史基准表并未同步修订。

## 核心缺陷二：论文 Table 2 统计口径审计——Zero-Shot 行技能分母漂移与人类基线加权差

为核查论文主结果表（ICLR 2024 正式版 Table 2，对应 `arXiv:2310.02255v3` Table 2） 是否存在汇总口径矛盾或隐藏的统计不一致，本审计提取了 Table 2 中已完整获取全部 13 列数值的 14 行记录（2 行启发式基线、8 行纯文本 LLM、3 行增强型 LLM 以及 1 行人类基线），对 `ALL`、5 个互斥任务分栏（`FQA, GPS, MWP, TQA, VQA`）和 7 个多标签数学技能分栏（`ALG, ARI, GEO, LOG, NUM, SCI, STA`）执行精确整数分母反演检验。检验规则为：若某列样本量为整数 N，则该列每一行以一位小数报告的百分比 v，均应存在整数 k 满足 `round(100.0 * k / N, 1) == v。

### 任务分栏与 ALL 汇总口径：机器模型完全自洽，无宏/微平均矛盾

首先应当如实报告通过检验的部分。在 50 至 400 的合理样本量范围内，对全部 13 行模型与启发式基线执行精确分母反演，唯一满足五项之和等于 1,000 的任务样本划分为：`FQA = 269`、`GPS = 208`、`MWP = 186`、`TQA = 158`、`VQA = 179`（269 + 208 + 186 + 158 + 179 = 1,000）。其中 `TQA = 158` 与 `VLMEvalKit` 运行日志公开的 `textbook question answering: tot = 158` 精确一致。据此反推每行各任务的整数答对数 k 并求和，全部 13 行机器模型与启发式基线的 `∑k / 10` 与表格报告的 `ALL` 值误差严格为 **0.0 pp**（由一位小数加权还原的误差均在 ±0.02 pp 的四舍五入容差内）。对比之下，11 行 LLM 与增强型 LLM 的五大任务等权宏平均系统性高于 `ALL` 值 +0.48 至 +1.10 pp（`Frequent guess` 高 +0.26 pp，`Random chance` 差 0.00 pp），主要源于样本量最大的 `FQA` 子集普遍得分较低。因此可以确认：**MathVista Table 2 对机器模型采用的 `ALL` 指标是严格规范的 1,000 题微平均，不存在加权口径矛盾。**

### 异常一：3 行 Zero-shot LLM 在 7 项技能分栏上系统性偏离标准分母

然而，将同一精确分母反演方法应用于 7 个数学技能分栏时，Table 2 暴露出高度结构化的内部口径断裂。对其余 10 行（`Random chance`、`Frequent guess`、5 行 2-shot CoT/PoT 以及 3 行 Augmented CoT）联合检验，能够精确锁定一组标准技能样本量：`ALG = 281`、`ARI = 353`、`GEO = 239`、`LOG = 37`、`NUM = 144`、`SCI = 122`（亦与 `VLMEvalKit` 日志中的 `scientific reasoning: tot = 122` 精确吻合）、`STA = 301`（七项合计 1,477，因单题允许多技能标签）。在这 10 行 × 7 列共 70 个单元格中，除 `Aug CoT Claude-2` 的 `GEO` 出现 1 处 0.1 pp 尾差（报告 `33.0`，最近合法分数 `79/239 = 33.1`）外，其余 **69/70 个单元格全部精确匹配**。

与之形成鲜明反差的是，Table 2 中的 **3 行 Zero-shot LLM**（`Zero-shot ChatGPT`、`Zero-shot GPT-4`、`Zero-shot Claude-2`）在同一标准技能分母下大面积失配：在 3 行 × 7 列共 21 个单元格中，多达 **15 个单元格无法写成标准分母下的任何整数分数**，覆盖 `ALG`、`NUM`、`SCI`、`STA`（3/3 行全失配）以及 `GEO`（2/3 行失配）、`ARI`（1/3 行失配）。进一步反演显示，这 3 行并非孤立的排版笔误，而是在略低于标准样本量的邻近整数区间内**同步匹配同一组更小的候选分母**（因仅 3 行观测值，数论上存在多个倍数或远端整数解，但在紧邻标准 N 的合理缩减区间内指向明确）：例如在 `SCI`（标准 `N = 122`）上，3 行报告值 `41.5 / 45.8 / 36.4` 在 `N = 122` 下均无精确整数解（最近为 `41.8 / 45.9 / 36.1`），但在 `N = 118`（少 4 题）下三行同时精确命中（`49/118 = 41.5%`、`54/118 = 45.8%`、`43/118 = 36.4%`）；在 `NUM`（标准 `N = 144`）上，3 行 `9.9 / 9.2 / 12.1` 在 `N = 141`（少 3 题）下精确命中（`14/141`、`13/141`、`17/141`）；在 `ALG`（标准 `N = 281`）上，3 行 `27.7 / 33.6 / 32.8` 在 `N = 274`（少 7 题）下精确命中（`76/274`、`92/274`、`90/274`）；`GEO`（标准 239）与 `STA`（标准 301）的邻近可行分母同样向下偏移（如 `GEO = 222`、`STA = 297` 或 `298`）。

此处必须严格区分**直接观察到的事实**与**推测性解释**。直接事实是：3 行 Zero-shot LLM 在 5 项任务列上完全满足 1,000 题标准划分，却在 7 项技能列上出现 15/21 单元格失配，且在多个技能列上同步兼容略小的整数分母。至于成因，一种合理的**推测性解释**是：这 3 组 Zero-shot 实验是在较早期的 `testmini` 元数据快照上生成并保存评分 JSON 的，彼时所有 1,000 题的 `task` 单标签已完备，但少量题目的 `skills` 多标签尚未补充完整；后续作者补全了 `skills` 标签并运行了其余实验，但未用更新后的元数据重算这 3 组 Zero-shot 的技能分栏。该推测可直接通过核查官方仓库 `results/` 中的 Zero-shot JSON 元数据加以证伪或证实。

### 异常二：人类基线行 `ALL = 60.3%` 与任务加权均值存在 −0.60 pp 偏差

Table 2 中人类表现行（`Human performance`）报告的总分 `ALL = 60.3%`，而其五大任务分项分别为 `FQA = 59.7%`、`GPS = 48.4%`、`MWP = 73.0%`、`TQA = 63.2%`、`VQA = 55.9%[cite: 1, 6, 8]。若按全量 `testmini` 精确任务样本数（`269, 208, 186, 158, 179`）加权计算，得到的加权均值仅为 **59.70%**（按反推整数答对数求和为 59.8%），比表格报告的 `60.3%`低 **0.60 pp**；即便按五大任务等权宏平均计算亦仅为 **60.04%**，仍低于`60.3%。直接事实是：人类行是 Table 2 中唯一不满足 1,000 题标准任务加权恒等式的行。推测性解释包括：AMT 人类受试者在各任务上的有效抽样比例偏离 1,000 题原始分布（例如高分任务 `MWP` 的实测占比略高），或 `60.3%` 来自跨标注员均值而非固定单次全集汇总。由于原表未在表注中说明人类总分与分项的分母差异，该偏差构成一处待查阅原始 AMT 评测日志方可澄清的统计口径不一致。

## 核心核查三：非视觉捷径、选项分布偏斜、数据污染与标注质量边界

针对基准数据本身是否存在非视觉捷径与选项分布偏斜，原论文 Table 2 的启发式基线已给出明确信号。首先，仅按各任务/题型预测最高频答案的 `Frequent guess` 基线在 `testmini` 全集上即可获得 **26.3%** 的准确率，高于 `Random chance`（17.9%）达 +8.4 pp，甚至直接超过了 Table 2 中 **5 个纯文本 LLM 配置**（`Zero-shot ChatGPT` 23.5%、`Zero-shot GPT-4` 26.1%、`2-shot CoT Claude-2` 24.4%、`2-shot PoT ChatGPT` 25.1%、`2-shot PoT GPT-4` 26.0%）。其次，MathVista 五大任务的视觉依赖度高度割裂：在 `GPS`（几何题）与 `TQA`（教科书问答）上，`Frequent guess` 分别高达 **34.1%** 与 **31.0%**，且原表未修正的纯文本 `2-shot CoT GPT-4` 在 `GPS`、`TQA`、`SCI` 上分别报出 **44.7%**、**46.2%** 与 **47.5%**。尤为反常的是，在 `GPS` 任务中，为 `2-shot CoT GPT-4` 额外注入图像描述与 OCR 文本（`Aug CoT GPT-4`）后，其准确率反而从 **44.7%** 跌至 **31.7%**（−13.0 pp）——一种值得本地复核验证的机制推测是，纯文本模型无图时在几何题上高频拒答触发了默认计分器的 Levenshtein 猜中红利，而注入含噪视觉描述/OCR 后模型转而尝试推理并输出具体错误选项，反而失去了拒答回退的隐性加分。相比之下，以开放数值作答为主的 `MWP`（数学应用题）随机基线仅 **3.8%**，纯文本 `GPT-4` 仅 **8.6%**，注入图像描述与 OCR 后跃升至 **31.2%**（+22.6 pp），人类达 **73.0%**，展现出显著更高的视觉必要性。

将前述计分缺陷与社区既有审计研究交叉对照，可得出一个重要的方法论修正。多项独立研究——包括 MMStar（arXiv:2403.20330，NeurIPS 2024）、MMEvalPro（NAACL 2025，arXiv:2407.00468） 以及 MathVerse——均指出 MathVista 存在无需看图即可作答的样本与训练数据泄漏风险。在数据污染层面，MathVista 6,141 题中有 5,405 题（88.0%）直接汇集自 28 个既有公开数据集（涵盖 `GEOS`、`Geometry3K`、`IconQA`、`AI2D`、`DVQA`、`FigureQA`、`ChartQA` 等），近年多模态大模型的训练语料广泛包含这些源数据，正如 OpenReview 审稿意见所警示的，这给新模型在 MathVista 上的刷榜成绩带来实质性的源数据重叠风险。**但另一方面**，Issue `#41` 的实证表明，过去若直接援引原论文中纯文本 `GPT-4 2-shot CoT` 的 `29.2%` 作为“MathVista 有近三成题目可被纯文本模型直接盲解”的论据，实际上会将 **11.4 pp 的计分器拒答回退噪声** 混同为模型的真实文本捷径能力。因此，评估 MathVista 的真实无图捷径率，必须在关闭回退猜题（开启 `--ignore_empty_extractions` 并排除拒答得分）的纯净口径下重新标定。

在**样本重复与标注错误**维度，本次审计如实界定公开证据的覆盖边界。其一，`EvolvingLMMs-Lab/lmms-eval#1572` 在排查 `tasks/mathvista/utils.py` 时点名 `MathVista test` 分割中存在 5 条受影响的异常样本（`pids 1127, 1566, 2497, 3988, 4148`），但明确注明在 `MathVista testmini` 中未检出同类情况；其二，ICLR 2026 相关工作核查指出 MathVista 中不存在重复样本；其三，虽有后续视觉数学研究指出 MathVista 存在个别标注错误或允许多种合法构造的歧义题，但在本次检索的公开代码仓库与论文材料中，尚未找到针对 `testmini` 全量 1,000 题、带具体 `pid` 编号的独立人工重标注错误率统计，故本报告不对其错标比例作无根据推断。

## 核心核查四：主流开源评测框架实现分歧（`lmms-eval` 与 `VLMEvalKit`）

由于 MathVista 官方流水线依赖外部 GPT-4/Azure API 抽取答案且默认存在回退缺陷，社区大量技术报告转而采用 `VLMEvalKit` 或 `lmms-eval` 跑分。公开代码与运行日志显示，三大主流评测实现在匹配策略、裁判模型和边界处理上存在实质性口径分歧。

| 评测实现 | 核心文件 / 函数 | 选择题与自由作答评分机制 | 已暴露的公开缺陷或漂移实证 |
| --- | --- | --- | --- |
| 官方 `lupantech/MathVista` | `evaluation/extract_answer.py`、`evaluation/calculate_score.py`（`normalize_extracted_answer`、`get_most_similar`） | LLM 抽取 + 正则/Levenshtein 最近邻回退；开放题按 `integer` / `float` / `list` 强制类型转换 | 默认 `ignore_empty_extractions=False` 导致 33 份历史文件误判 747 题；浮点/格式严格比对在部分模型上易出现极低命中（如 InternVL-1.5 官方文档日志中 `float: 0.00% (0/40)`） |
| `EvolvingLMMs-Lab/lmms-eval` | `tasks/mathvista/utils.py`、`mathvista/reasoning/utils.py`（`relax_exact_match`） | 标准任务沿用抽取与计分；推理子任务曾使用宽松正则抽取与 LLM judge | Issue `#1546`（后由 PR `#1553` 修复）：`mathvista/reasoning/utils.py:78-82` 中 `relax_exact_match` 曾将非纯选项字母的自由文本标准答案当作 MCQ 评分，并回退接受文本任意位置的大写 `A–H[cite: 34]；另 `docs/guides/llm_judge.md`明确提示其自由文本抽取与二元 judge 后端`Jev` 不兼容 |
| `open-compass/VLMEvalKit` | `vlmeval/dataset/image_vqa.py`、`vlmeval/dataset/utils/mathvista.py`（`MathVista_auxeval`、`MathVista_acc`） | 选择题先调用 `can_infer(response, choices)` 规则预抽取，未命中再交由 LLM judge（`DEFAULT_JUDGE_MODEL` 为 `gpt-4o-mini`，而早期独立评估脚本如 InternVL 常用 `GPT-4-0613`） | PR `#1175` 调整 `can_infer_option` 路由策略并提升 MCQ 实证得分；同一模型检查点 `InternVL-Chat-V1-5` 在官方文档所录标准评测输出 `53.5%`（535/1,000），而在 `VLMEvalKit` `MathVista_MINI` 输出 `54.4%`（544/1,000），相差 **+0.9 pp** |

这一跨框架偏移在 2025–2026 年的榜单竞争中具有放大效应。根据 OpenReview 公开投稿与第三方基准聚合平台 CoArena 的收录记录，前沿模型在 `MathVista testmini` 上已逼近 80%–85% 的饱和区间（如头部 4 个系统集中在 80.3%–85.2% 之间）。在此窄幅竞争区间内，仅由回退标志开关（多模态 0 至 2.7 pp）、裁判模型版本差异或 `VLMEvalKit` 与官方脚本间的约 0.9 pp 偏移，就足以超过模型间的真实能力差距。

## 事实与推测严格划分、可证伪核心主张与影响范围评估

为便于独立审稿人与复现者核查，下表将本次审计的全部核心判断严格切分为“直接观察到的事实”、“推测性解释”与“可证伪核心主张及证伪条件”。

| 审计维度 | 直接观察到的事实（已验证） | 推测性解释（待进一步验证） | 可证伪核心主张与证伪条件 |
| --- | --- | --- | --- |
| 官方计分回退缺陷 | `calculate_score.py` 默认 `ignore_empty_extractions=False`；未匹配精确选项字母时落入 `get_most_similar()`；官方 33 份 `results/` 文件含 670 条非答案 + 77 条越界字母被判对；开启标志后多模态变动 `0 至 −2.7 pp`，`GPT-4 2-shot CoT` 从 `29.2%` 跌至 `17.8%。 | 论文初版引入 Levenshtein 最近邻匹配旨在提升对非规范复述选项的召回率，作者未预见到纯文本基线高频输出 `"N/A"` 会触发系统性套利。 | **主张 1**：使用官方默认命令评测高拒答模型时，其 MCQ 准确率将系统性高于真实答对率且向短选项/首选项偏斜。 **证伪条件**：若在 `main` 分支默认参数下传入 `"N/A"` 对应 `["Yes","No"]` 返回 `None` 或判错，则该主张被证伪。 |
| Table 2 技能分母异常 | 全部 13 行模型/基线在 5 项任务列上精确符合 `269/208/186/158/179` 且微平均误差 `0.0 pp`；前 10 行在 7 项技能列 69/70 单元格精确匹配标准分母，但 3 行 Zero-shot LLM 有 15/21 单元格失配，且在邻近标准 N 区间内同步兼容更小分母（如 `SCI=118`、`NUM=141`、`ALG=274`）。 | 3 组 Zero-shot 实验可能在早期 `skills` 多标签尚未补全的元数据快照上生成了结果文件，后续补充技能标签后未重算这 3 行的技能分栏。 | **主张 2**：Table 2 中 3 行 Zero-shot LLM 的技能列并非基于当前 1,000 题标准 `skills` 分母（`ALG=281, SCI=122, NUM=144` 等）计算。 **证伪条件**：若用官方仓库 Zero-shot 结果 JSON 按现行 `testmini` 标准 `skills` 标签重新统计，能精确复现 Table 2 全部小数位（如 `SCI` 的 `41.5 / 45.8 / 36.4`），则该主张被证伪。 |
| Table 2 人类基线差值 | 人类行报告 `ALL = 60.3%`，而按 1,000 题标准任务权重加权其 5 项分任务得分为 `59.70%`（差值 `−0.60 pp`）。 | AMT 人类评测可能按不等权子集或跨标注员均值汇总，导致各任务实测权重偏离 `269/208/186/158/179`。 | **主张 3**：人类行总分 `60.3%` 并非其 5 个任务分项得分在标准 `testmini` 权重下的加权平均。 **证伪条件**：该主张为确定性算术检验，除非表格所印任务分项本身为排版错误，否则不可推翻。 |
| 盲测捷径与 GPS 倒挂 | `Frequent guess` 达 `26.3%`（`GPS` 34.1%、`TQA` 31.0%）；88.0% 样本源自 28 个既有公开数据集；`GPT-4 2-shot CoT` 修正回退后仅 `17.8%；原表 `GPS`上`Q-only GPT-4`（44.7%）反超 `Aug CoT GPT-4`（31.7%）13.0 pp。 | `GPS` 任务中 `Q-only` 反超 `Aug CoT`，可能源于无图时高频拒答触发 Levenshtein 猜中红利，而注入含噪描述/OCR 后模型转为输出错误具体选项。 | **主张 4**：启用 `--ignore_empty_extractions` 后，`GPS` 任务上 `Q-only GPT-4` 对 `Aug CoT GPT-4` 的反常领先幅度将显著收窄或逆转。 **证伪条件**：若在官方 `results/` 的 `GPT-4` 输出文件上开启该标志重算后，`GPS` 的 `Q-only` 仍维持 44.7% 且领先 `Aug CoT` 约 13 pp，则该推测被证伪。 |

### 影响范围评估：哪些结论改变，哪些结论不变

综合全部审计证据，本次发现对 MathVista 相关学术结论的影响呈现清晰的分界。**发生实质改变的结论**主要有四点：第一，原论文中“纯文本 `2-shot CoT GPT-4` 无需图像即可达到 29.2%、大幅超越随机猜测（17.9%）达 +11.3 pp”的定量表述不再成立，剔除拒答回退红利后其真实准确率为 **17.8%**，已与随机猜测持平。第二，由此派生的“纯文本基线与多模态模型之间的视觉净增益”在原表口径下被系统性低估了最高约 8–11 pp。第三，Table 2 中 3 行 Zero-shot LLM 的细分技能分数与其余 10 行存在 0.1–0.3 pp 量级的分母口径错位，不适宜做精确至小数点后一位的跨行比较。第四，在当前 `MathVista testmini` 80%+ 的高分饱和区间内，不同研究混用默认官方脚本、`--ignore_empty_extractions`、旧版 `lmms-eval`（PR `#1553` 合并前）或不同裁判模型的 `VLMEvalKit`，所引入的 **0.9–2.7 pp** 评测工具链噪声足以颠倒榜单前列的相对排位。

**保持稳健不变的结论**同样明确：第一，2023–2024 年早期旗舰多模态模型（如 GPT-4V 49.9%、Multimodal Bard 34.8%）大幅领先于随机基线与纯文本模型、但整体仍低于人类基线（约 60%）的宏观定性判断完全成立。第二，MathVista 的 `ALL` 总分对机器模型采用全样本微平均，不存在将小样本任务等权放大的汇总统计错误。第三，多模态模型之间跨代际、超过 5 pp 的能力跃升（如从 30% 梯队升至 50% 梯队，再到 70%+ 推理模型梯队） 不会被最高 2.7 pp 的多模态回退偏差推翻。

## 无需 GPU 的本地复核步骤

任何具备普通 CPU 环境与 Python 3 的研究者，均可在 5 分钟内独立复核本报告的全部核心结论，全程无需 GPU、模型权重或外部 API 密钥。

1. **拉取官方仓库并核查 `calculate_score.py` 的精确提交历史**
克隆 `lupantech/MathVista` 仓库并查看 PR `#42` 合并后的提交日志，补齐本地复核所需的精确 commit SHA：Bash

```
git clone https://github.com/lupantech/MathVista.git
cd MathVista
git log -n 5 --stat -- evaluation/calculate_score.py
pip install python-Levenshtein pandas datasets pyarrow

```

2. **在 CPU 上复核 `get_most_similar()` 的确定性偏置与残余格式边界漏洞**
直接导入官方 `evaluation/calculate_score.py` 中的 `normalize_extracted_answer`，对拒答短语、越界字母及残余格式边界（`"a"`、`"B."`）分别在 `ignore_empty_extractions=False`（默认）与 `True` 下执行对照验证：Python

```
from evaluation.calculate_score import normalize_extracted_answer

cases = [
    ("", ["Yes", "No"]),
    ("N/A", ["Yes", "No"]),
    ("None", ["Yes", "No"]),
    ("C", ["Yes", "No"]),
    ("Cannot be determined", ["Yes", "No"]),
    ("N/A", ["1", "2", "3", "4"]),
    ("B.", ["12", "15", "18", "21"]),
    ("a", ["3/11", "8/11", "6/11", "3/5"]),
]
for ext, choices in cases:
    default_res = normalize_extracted_answer(ext, choices, "multi_choice", "text", 0, False)
    strict_res = normalize_extracted_answer(ext, choices, "multi_choice", "text", 0, True)
    print(f"ext={ext!r:22s} | default={default_res!r:6s} | ignore_empty={strict_res!r}")

```

预期输出：默认模式下 8 组非答案与畸形输入全部被映射为合法选项（前 4 组全偏向 `"No"`，第 5–7 组全偏向首选项，第 8 组偏向最短选项 `"3/5"`）；开启 `--ignore_empty_extractions` 后前 6 组返回 `None`，但 `"B."` 与 `"a"` 仍会绕过拦截并被错误映射。
3. **在官方 `results/` 目录的 33 份历史结果文件上复核 747 条误判与 −11.4 pp 跌幅**
遍历仓库 `results/` 目录下包含 `testmini` 预测与 `extraction` 字段的公开 JSON 文件，分别在不带标志与附加 `--ignore_empty_extractions` 两种模式下运行 `python evaluation/calculate_score.py`，对比每份文件的 `average.accuracy`、各任务分栏及逐题 `true_false` 翻转清单，即可直接复现 `GPT-4 2-shot CoT` 从 `29.2%` 跌至 `17.8%`、多模态模型变动 `0 至 −2.7 pp`、`pid 39` 误判记录，并同步检验“主张 4”（`GPS` 子集 `Q-only` 与 `Aug CoT` 倒挂现象的真实成因）。
4. **核对 `AI4Math/MathVista` 与 Zero-shot 结果 JSON 的 `skills` 元数据（检验主张 2）**
加载 HuggingFace 数据集 `AI4Math/MathVista` 的 `testmini` 分片，统计 5 项任务样本数（核对是否精确等于 `269, 208, 186, 158, 179`）与 7 项技能样本数（核对是否精确等于 `281, 353, 239, 37, 144, 122, 301`），随后读取 `results/` 目录中 3 份 Zero-shot 结果 JSON 内嵌的 `metadata["skills"]` 分布计数，核对是否恰好为 `SCI=118`、`NUM=141`、`ALG=274` 等缩减分母，从而对 Table 2 技能分母漂移的成因做出最终闭环裁定。
5. **面向论文作者与榜单维护者的规范化建议**
所有新建 MathVista 评测均应强制显式启用 `--ignore_empty_extractions`（并在外层封装中补充对无括号小写单字母与尾随句点的预处理规范化），同时在论文附录或实验设置中完整披露三项元数据：评测框架名称与 commit SHA、答案抽取/裁判模型精确版本号，以及开启与关闭非答案拦截的敏感性对照结果。

## 参考来源链接（Gemini Deep Research 自动检索）

1. [arxiv.org Evaluating Mathematical Reasoning of Foundation Models in Visual Opens in a new window](https://arxiv.org/html/2310.02255v3)
2. [arxiv.org MathVista: Evaluating Mathematical Reasoning of Foundation Opens in a new window](https://arxiv.org/abs/2310.02255)
3. [github.com MathVista: data, code, and evaluation for Mathematical Reasoning Opens in a new window](https://github.com/lupantech/MathVista)
4. [github.com calculate_score.py maps non-answers such as "N/A" to the nearest Opens in a new window](https://github.com/lupantech/MathVista/issues/41)
5. [raw.githubusercontent.com Opens in a new window](https://raw.githubusercontent.com/lupantech/MathVista/main/evaluation/calculate_score.py)
6. [arxiv.org MathVista: Evaluating Mathematical Reasoning of Foundation Opens in a new window](https://arxiv.org/html/2310.02255v1)
7. [proceedings.iclr.cc MATHVISTA: EVALUATING MATHEMATICAL REASON Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2024/file/663bce02a0050c4a11f1eb8a7f1429d3-Paper-Conference.pdf)
8. [huggingface.co Improve MathVista card: add image-text-to-text task, library name Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/discussions/5/files)
9. [coarena.ai MathVista - Coarena Opens in a new window](https://coarena.ai/benchmark/catalog/mathvista?model=LLaVA+%28LLaMA-2-13B%29&open=scores)
10. [aclanthology.org Math-LLaVA: Bootstrapping Mathematical Reasoning for Multimodal Opens in a new window](https://aclanthology.org/2024.findings-emnlp.268.pdf)
11. [internvl.readthedocs.io Evaluation of InternVL 1.5 Series Opens in a new window](https://internvl.readthedocs.io/en/latest/internvl1.5/evaluation.html)
12. [github.com lmms-eval/docs/README.md at main - EvolvingLMMs-Lab - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/blob/main/docs/README.md)
13. [github.com Could anyone update on how to use extract answer #32 - GitHub Opens in a new window](https://github.com/lupantech/MathVista/issues/32)
14. [huggingface.co Upload data/testmini-00000-of-00001-725687bf7a18d64b.parquet Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/commit/9d44aa58a6f60429f41df0aefd4bc4b8a2b6ba69)
15. [huggingface.co Update parquet files · AI4Math/MathVista at f08d1ce - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/commit/f08d1ce515d59771d4fb370b6afcea0287e30d35?diff=unified)
16. [huggingface.co Commits · AI4Math/MathVista - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/commits/main/data/testmini-00000-of-00001-725687bf7a18d64b.parquet)
17. [github.com Releases · EvolvingLMMs-Lab/lmms-eval - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/releases)
18. [github.com VLMEvalKit/vlmeval/dataset/image_vqa.py at main - GitHub Opens in a new window](https://github.com/open-compass/VLMEvalKit/blob/main/vlmeval/dataset/image_vqa.py)
19. [github.com convert("RGB") drops alpha, turning some MathVista / MMMU test Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/1572)
20. [git.citory.tech deepgeek/MiniCPM-o - 城室科技 Opens in a new window](https://git.citory.tech/deepgeek/MiniCPM-o/blame/commit/b2d728908ba7ea722b5ffd8fba686919bb0f9de2/eval_mm/vlmevalkit/vlmeval/dataset/utils/mathvista.py)
21. [github.com lmms-eval/docs/guides/llm_judge.md at main - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/blob/main/docs/guides/llm_judge.md)
22. [git.citory.tech MiniCPM-o/eval_mm/vlmevalkit/vlmeval/dataset/utils/mathvista.py at Opens in a new window](https://git.citory.tech/deepgeek/MiniCPM-o/src/commit/b2d728908ba7ea722b5ffd8fba686919bb0f9de2/eval_mm/vlmevalkit/vlmeval/dataset/utils/mathvista.py)
23. [ai.miraheze.org MathVista - Learn AI - Miraheze Opens in a new window](https://ai.miraheze.org/wiki/MathVista)
24. [arxiv.org arXiv:2403.20330v2 [cs.CV] 9 Apr 2024 Opens in a new window](https://arxiv.org/pdf/2403.20330)
25. [aclanthology.org MMEVALPRO: Calibrating Multimodal Benchmarks Towards Opens in a new window](https://aclanthology.org/2025.naacl-long.247.pdf)
26. [arxiv.org MMEvalPro: Calibrating Multimodal Benchmarks Towards ... - arXiv Opens in a new window](https://arxiv.org/html/2407.00468)
27. [proceedings.neurips.cc CharXiv: Charting Gaps in Realistic Chart Understanding in Opens in a new window](https://proceedings.neurips.cc/paper_files/paper/2024/file/cdf6f8e9fd9aeaf79b6024caec24f15b-Paper-Datasets_and_Benchmarks_Track.pdf)
28. [openreview.net Domain-reweighted Process Reward Model for Multimodal Reasoning Opens in a new window](https://openreview.net/forum?id=ZyiBk1ZinG)
29. [proceedings.iclr.cc MORE THOUGHT, LESS ACCURACY? ON THE DUAL NA Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/d8a19c815a8bef25e6094e87f963d28e-Paper-Conference.pdf)
30. [arxiv.org SketchJudge: A Diagnostic Benchmark for Grading Hand-drawn Opens in a new window](https://arxiv.org/html/2601.06944v1)
31. [huggingface.co Daily Papers - Hugging Face Opens in a new window](https://huggingface.co/papers?q=process%20labels)
32. [git.opendfki.de mathvista - main · Faris Abu-Ali / Spotty InternVL - GitLab Opens in a new window](https://git.opendfki.de/faris.abuali/Spotty-InternVL/-/tree/main/internvl_chat/eval/mathvista)
33. [github.com relax_exact_match treats free-text ground truths beginning ... - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/1546)
34. [github.com open-compass/VLMEvalKit: Open-source evaluation toolkit of large Opens in a new window](https://github.com/open-compass/vlmevalkit)
35. [github.com vllm-omni/docs/cli/bench/serve.md at main - GitHub Opens in a new window](https://github.com/vllm-project/vllm-omni/blob/main/docs/cli/bench/serve.md)
36. [arxiv.org An Open-Source Toolkit for Evaluating Large Multi-Modality Models Opens in a new window](https://arxiv.org/html/2407.11691v4)
37. [github.com QA 与测试分析师的AI - GitHub Opens in a new window](https://github.com/arthurspk/guiadoconhecimento/blob/main/i18n/zh/ia/profissoes/qa.md)
38. [researchgate.net LMMs-Eval: Reality Check on the Evaluation of Large Multimodal Opens in a new window](https://www.researchgate.net/publication/392498303_LMMs-Eval_Reality_Check_on_the_Evaluation_of_Large_Multimodal_Models)
39. [huggingface.co Benchmarks, Evaluation & Interpretability - a Ujjwal-Tyagi Collection Opens in a new window](https://huggingface.co/collections/Ujjwal-Tyagi/benchmarks-evaluation-and-interpretability)
40. [openreview.net Benchmarking Visual State Tracking in Multimodal Video Opens in a new window](https://openreview.net/pdf/988c1580952b81a5fce69bae01955c44061e20e4.pdf)
41. [github.com Issues · EvolvingLMMs-Lab/lmms-eval - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues)
42. [github.com MMStar category and average scores weight L2 categories equally Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/1601)
43. [github.com A bug in qwen3vl · Issue #1275 · open-compass/VLMEvalKit - GitHub Opens in a new window](https://github.com/open-compass/VLMEvalKit/issues/1275)
44. [github.com KeyError: 'answer' · Issue #378 · open-compass/VLMEvalKit - GitHub Opens in a new window](https://github.com/open-compass/VLMEvalKit/issues/378)
45. [github.com mcq_extract: bold answer labels (**Answer:** C) return no answer Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/1669)
46. [huggingface.co OpenGVLab/InternVL3_5-241B-A28B at fab0633 - Hugging Face Opens in a new window](https://huggingface.co/OpenGVLab/InternVL3_5-241B-A28B/commit/fab06331401df6ac51faf18455b66485c917ae88)
47. [evalscope.readthedocs.io SWE-bench_Verified_mini | EvalScope - Read the Docs Opens in a new window](https://evalscope.readthedocs.io/zh-cn/v1.15.1/benchmarks/swe_bench_verified_mini.html)
48. [arxiv.org Towards General Vision Language Reasoning with Multi-Domain Opens in a new window](https://arxiv.org/html/2508.12680v1)
49. [aclanthology.org Eliciting Multimodal Reasoning with Instruction Tuning at Scale Opens in a new window](https://aclanthology.org/2025.acl-long.680.pdf)
50. [github.com llava-onevision multi-image · Issue #607 - VLMEvalKit - GitHub Opens in a new window](https://github.com/open-compass/VLMEvalKit/issues/607)
51. [github.com [Bug] Shared MCQ parser scores a lower-case answer label Opens in a new window](https://github.com/modelscope/evalscope/issues/2360)
52. [github.com SenseNova-U1/evaluation/easi/README.md at main - GitHub Opens in a new window](https://github.com/opensensenova/sensenova-u1/blob/main/evaluation/easi/README.md)
53. [github.com CS-Notes/Notes/AI-Algorithms.md at master - GitHub Opens in a new window](https://github.com/huangruiteng/CS-Notes/blob/master/Notes/AI-Algorithms.md)
54. [huggingface.co Lin-Chen/MMStar · Datasets at Hugging Face Opens in a new window](https://huggingface.co/datasets/Lin-Chen/MMStar)
55. [icml.cc MM-RLHF: The Next Step Forward in Multimodal LLM Alignment Opens in a new window](https://icml.cc/virtual/2025/poster/45124)
56. [aclanthology.org Improve Vision Language Model Chain-of-thought Reasoning Opens in a new window](https://aclanthology.org/2025.acl-long.82.pdf)
57. [arxiv.org Improve Vision Language Model Chain-of-thought Reasoning - arXiv Opens in a new window](https://arxiv.org/html/2410.16198)
58. [papers.nips.cc Show-o2: Improved Native Unified Multimodal Models - NIPS Opens in a new window](https://papers.nips.cc/paper_files/paper/2025/file/43e8fd8b9581faa71a6a61602bc28435-Paper-Conference.pdf)
59. [github.com Issues · MME-Benchmarks/Video-MME - GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME/issues)
60. [github.com Video-MME-v2: Towards the Next Stage in Benchmarks for ... - GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME-v2)
61. [github.com Inconsistency in Gemma4-31B Evaluation Number · Issue #8 - GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME-v2/issues/8)
62. [github.com MME Benchmarks - GitHub Opens in a new window](https://github.com/MME-Benchmarks)
63. [github.com Activity · MME-Benchmarks/Video-MME-v2 - GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME-v2/activity)
64. [github.com About the question template · Issue #29 · MME-Benchmarks/Video Opens in a new window](https://github.com/MME-Benchmarks/Video-MME/issues/29)
65. [github.com can you update the leaderboard · Issue #40 - GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME/issues/40)
66. [github.com Question about cal_logic scoring for parallel group structures · Issue Opens in a new window](https://github.com/MME-Benchmarks/Video-MME-v2/issues/2)
67. [github.com Pull requests · MME-Benchmarks/Video-MME-v2 · GitHub Opens in a new window](https://github.com/MME-Benchmarks/Video-MME-v2/pulls)
68. [huggingface.co BLINK-Benchmark/BLINK · Discussions - Hugging Face Opens in a new window](https://huggingface.co/datasets/BLINK-Benchmark/BLINK/discussions)
69. [arxiv.org Cambrian-1: A Fully Open, Vision-Centric Exploration of Multimodal Opens in a new window](https://arxiv.org/html/2406.16860v2)
70. [github.com Robotics_Notebooks/wiki/entities/embspatial.md at main - GitHub Opens in a new window](https://github.com/ImChong/Robotics_Notebooks/blob/main/wiki/entities/embspatial.md)
71. [github.com MMStar-Benchmark - GitHub Opens in a new window](https://github.com/MMStar-Benchmark/MMStar)
72. [github.com Actions · MMStar-Benchmark/MMStar - GitHub Opens in a new window](https://github.com/MMStar-Benchmark/MMStar/actions)
73. [github.com Repo insights · MMStar-Benchmark/MMStar - GitHub Opens in a new window](https://github.com/MMStar-Benchmark/MMStar/insights)
74. [github.com Settings · Custom properties · MMStar-Benchmark/MMStar · GitHub Opens in a new window](https://github.com/MMStar-Benchmark/MMStar/custom-properties)
75. [arxiv.org Auditing VLM Benchmarks from Existing Evaluation Runs - arXiv Opens in a new window](https://arxiv.org/html/2610.13548v1)
76. [neurips.cc NeurIPS Auditing VLM Benchmarks from Existing Evaluation Runs Opens in a new window](https://neurips.cc/virtual/2026/178389)
77. [github.com Awesome-Refusal-Suppression - ant-research - GitHub Opens in a new window](https://github.com/ant-research/Awesome-Refusal-Suppression)
78. [openreview.net VIGOR: VISUAL INTERVENTION-GROUNDED EVALUATION FOR Opens in a new window](https://openreview.net/pdf/4366915d5fb58502c0c0d6a5217bc59ff67c72f0.pdf)
79. [skillsdirectory.com Mmstar Eval (Grade A) - Claude Skill | Skills Directory Opens in a new window](https://www.skillsdirectory.com/skills/qhjqhj00-mmstar-eval)
80. [qeios.com Review of: "Benchmark Evaluations, Applications, and Challenges Opens in a new window](https://www.qeios.com/read/ILZIVN)
81. [lifeofresearch.com A Blind Score Is Not a Reliance Measure: What ... - Life of Research Opens in a new window](https://lifeofresearch.com/articles/107/files/109/a-blind-score-is-not-a-reliance-measure.pdf)
82. [github.com Video-MME: The First-Ever Comprehensive Evaluation Benchmark Opens in a new window](https://github.com/MME-Benchmarks/Video-MME)
83. [github.com Issues · open-compass/VLMEvalKit - GitHub Opens in a new window](https://github.com/open-compass/VLMEvalKit/issues)
84. [github.com sparse_auto_encoder/README.md at main · payamsiabd ... - GitHub Opens in a new window](https://github.com/payamsiabd/sparse_auto_encoder/blob/main/README.md)
85. [github.com calling-without-looking/lab_b_report.md at main · jia-gao ... - GitHub Opens in a new window](https://github.com/jia-gao/calling-without-looking/blob/main/lab_b_report.md)
86. [github.com test-set-training - vision-x-nyu - GitHub Opens in a new window](https://github.com/vision-x-nyu/test-set-training)
87. [github.com SIFThinker/README.md at main · bytedance/SIFThinker · GitHub Opens in a new window](https://github.com/bytedance/SIFThinker/blob/main/README.md)
88. [github.com jinsong8/RVGR · GitHub - GitHub Opens in a new window](https://github.com/jinsong8/RVGR)
89. [openreview.net Elevating Visual Perception in Multimodal LLMs with ... - OpenReview Opens in a new window](https://openreview.net/forum?id=AZ1iyo58F8)
90. [studocu.vn AutoCV-Bench: Evaluating Autonomous Solutions in Computer Vision Opens in a new window](https://www.studocu.vn/vn/document/truong-dai-hoc-lao-dong-xa-hoi/tieng-anh-co-ban/autocv-bench-evaluating-autonomous-solutions-in-computer-vision/182358551)
91. [ellisbrown.github.io Ellis Brown Opens in a new window](https://ellisbrown.github.io/)
92. [cvpr.thecvf.com Spatial457: A Diagnostic Benchmark for 6D Spatial Reasoning of Opens in a new window](https://cvpr.thecvf.com/virtual/2025/poster/33612)
93. [papers.neurips.cc Vision Function Layer in Multimodal LLMs - NIPS Opens in a new window](https://papers.neurips.cc/paper_files/paper/2025/file/27c4e15d9af120d7fef04432c7db577f-Paper-Conference.pdf)
94. [huggingface.co Update README.md · BLINK-Benchmark/BLINK at 8b7a483 Opens in a new window](https://huggingface.co/datasets/BLINK-Benchmark/BLINK/commit/8b7a4835b37397d7cec3aaab2ccff63812bcd06e)
95. [arxiv.org An Open-Source Toolkit for Evaluating Large Multi-Modality Models Opens in a new window](https://arxiv.org/html/2407.11691v5)
96. [arxiv.org Understanding Task Transfer in Vision-Language Models - arXiv Opens in a new window](https://arxiv.org/html/2511.18787v2)
97. [arxiv.org BLINK: Multimodal Large Language Models Can See but Not Perceive Opens in a new window](https://arxiv.org/html/2404.12390v4)
98. [arxiv.org 1Introduction - arXiv Opens in a new window](https://arxiv.org/html/2502.02339v1)
99. [openreview.net LATENTWEAVE: TEST-TIME LATENT ... - OpenReview Opens in a new window](https://openreview.net/pdf/9540e1e61a4fedd37a9ecd2f8e2d551a61df5d3a.pdf)
100. [arxiv.org VisAidMath: Benchmarking Visual-Aided Mathematical Reasoning Opens in a new window](https://arxiv.org/html/2410.22995v2)
101. [arxiv.org MathGen: Revealing the Illusion of Mathematical Competence Opens in a new window](https://arxiv.org/html/2603.27959v3)
102. [aclanthology.org Unveiling the Lack of LVLM Robustness to Fundamental Visual Opens in a new window](https://aclanthology.org/2025.findings-acl.1037.pdf)
103. [openaccess.thecvf.com VisRef: Visual Refocusing while Thinking Improves Test-Time Opens in a new window](https://openaccess.thecvf.com/content/CVPR2026/papers/Ghosal_VisRef_Visual_Refocusing_while_Thinking_Improves_Test-Time_Scaling_in_Multi-Modal_CVPR_2026_paper.pdf)
104. [arxiv.org A Benchmark for Evaluating LLM Mathematical Diagram Generation Opens in a new window](https://arxiv.org/html/2608.08964v1)
105. [huggingface.co AI4Math/MathVista · Discussions - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/discussions)
106. [huggingface.co AI4Math/MathVista · Datasets at Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista)
107. [huggingface.co data/ · AI4Math/MathVista at main - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/tree/main/data)
108. [huggingface.co README.md · AI4Math/MathVista at 6b90d35 - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/blob/6b90d35fdbb9c7ab4bc71599dd03e1b57caddaf6/README.md)
109. [huggingface.co default/testmini/0000.parquet · AI4Math/MathVista at ... - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/blob/6b4c312516368c6ed433e2af9a80b5d408d22ce8/default/testmini/0000.parquet)
110. [huggingface.co Commit history · AI4Math/MathVista at 9d44aa5 - Hugging Face Opens in a new window](https://huggingface.co/datasets/AI4Math/MathVista/commits/9d44aa58a6f60429f41df0aefd4bc4b8a2b6ba69)
111. [evalscope.readthedocs.io VLM评测集 Opens in a new window](https://evalscope.readthedocs.io/zh-cn/v1.3.0/get_started/supported_dataset/vlm.html)
112. [github.com The results cannot be reproduced · Issue #2 · zli12321/MM-Zero Opens in a new window](https://github.com/zli12321/MM-Zero/issues/2)
113. [arxiv.org Learning to Point Visual Tokens for Multimodal Grounded Reasoning Opens in a new window](https://arxiv.org/html/2505.18842v3)
114. [papers.nips.cc Sherlock: Self-Correcting Reasoning in Vision-Language Models Opens in a new window](https://papers.nips.cc/paper_files/paper/2025/file/93397b489222f1e66a862f795fc32b96-Paper-Conference.pdf)
115. [jhc.sjtu.edu.cn Large multimodal models evaluation: a survey Opens in a new window](https://jhc.sjtu.edu.cn/~xiaohongliu/papers/2026LLM-eval-survey.pdf)
116. [openreview.net Measuring Encoder Roles in Multi-Encoder VLMs - OpenReview Opens in a new window](https://openreview.net/forum?id=ULmvjjKzd3)
117. [openaccess.thecvf.com Improving Large Vision and Language Models by Learning from a Opens in a new window](https://openaccess.thecvf.com/content/ICCV2025/papers/Hernandez_Improving_Large_Vision_and_Language_Models_by_Learning_from_a_ICCV_2025_paper.pdf)
118. [aclanthology.org MathCanvas: Intrinsic Visual Chain-of-Thought for Multimodal Opens in a new window](https://aclanthology.org/2026.acl-long.1287.pdf)
119. [github.com GitHub - Mahyar-GH79/looking-without-seeing: Code for the AAAI Opens in a new window](https://github.com/Mahyar-GH79/looking-without-seeing)
120. [qbitai.com 精准锁定「硬骨头」：难样本筛选破局SFT依赖，GRPO-only斩获 Opens in a new window](https://www.qbitai.com/2025/11/357048.html)
121. [openreview.net Don't Blink: Evidence Collapse during Multimodal Reasoning Opens in a new window](https://openreview.net/forum?id=HxxfDaZun8)
122. [evalscope.readthedocs.io MathVista - EvalScope - Read the Docs Opens in a new window](https://evalscope.readthedocs.io/zh-cn/v1.9.0/benchmarks/math_vista.html)
123. [proceedings.mlr.press TVI-CoT: Text-Visual Interleaved Chain-of-Thought Reasoning for Opens in a new window](https://proceedings.mlr.press/v306/hu26ba.html)
124. [alphaxiv.org Multi-Agent Relay Thinking | alphaXiv Opens in a new window](https://www.alphaxiv.org/abs/2610.35219)
125. [cvpr.thecvf.com Do Vision-Language Models Have Blind Faith in Text? - CVPR 2027 Opens in a new window](https://cvpr.thecvf.com/virtual/2025/poster/33847)
126. [blog.csdn.net Qwen3.5-9B在MMBench、MMStar、MathVista上的实测分数原创 Opens in a new window](https://blog.csdn.net/weixin_42604188/article/details/159261946)
127. [arxiv.org EviScale: Dynamic Visual Refocusing for Test-Time Scaling ... - arXiv Opens in a new window](https://arxiv.org/html/2612.30102v1)
128. [github.com KeyError: 'Missing task mathvista_testmini' on phi3v #202 - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/202)
129. [github.com Test Suite - EvolvingLMMs-Lab/lmms-eval - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/blob/main/test/README.md)
130. [github.com lmms-eval/docs/releases/lmms-eval-0.4.md at main - GitHub Opens in a new window](https://github.com/EvolvingLMMs-Lab/lmms-eval/blob/main/docs/releases/lmms-eval-0.4.md)
131. [ojs.aaai.org Math-PUMA: Progressive Upward Multimodal Alignment to Enhance Opens in a new window](https://ojs.aaai.org/index.php/AAAI/article/view/34815/36970)
132. [github.com re organize model and utilties.py and evaluation · Issue #33 - GitHub Opens in a new window](https://github.com/lupantech/MathVista/issues/33)
133. [openreview.net A MATCHED-PROMPT MATHVISTA STUDY - OpenReview Opens in a new window](https://openreview.net/pdf?id=tMOBz2I44V)
134. [mathvista.github.io MathVista: Evaluating Math Reasoning in Visual Contexts Opens in a new window](https://mathvista.github.io/)
135. [d2j16w31g89z0j.cloudfront.net What Is the True Performance of Large Multimodal Models in Visual Opens in a new window](https://d2j16w31g89z0j.cloudfront.net/site/ictc2024/abs/A4-4.pdf)
136. [blog.csdn.net 多模态大模型视觉数学推理能力评估与TaoToken 接入 - CSDN博客 Opens in a new window](https://blog.csdn.net/weixin_33205138/article/details/167077066)
137. [par.nsf.gov VISUALSPHINX: Large-Scale Synthetic Vision Logic Puzzles for RL Opens in a new window](https://par.nsf.gov/servlets/purl/10715216)
138. [arxiv.org Math-LLaVA: Bootstrapping Mathematical Reasoning for Multimodal Opens in a new window](https://arxiv.org/html/2406.17294v3)
139. [arxiv.org An Open-Source Toolkit for Evaluating Large Multi-Modality Models Opens in a new window](https://arxiv.org/html/2407.11691v1)
140. [arxiv.org Unsilencing Latent Reasoning in MLLMs - arXiv Opens in a new window](https://arxiv.org/html/2605.02735v2)
141. [arxiv.org MMGenBench: Fully Automatically Evaluating LMMs from the Text-to Opens in a new window](https://arxiv.org/html/2411.14062v2)
142. [openreview.net A Survey on Knowledge Distillation of Vision-Language Models Opens in a new window](https://openreview.net/pdf?id=X1loiJ6vqc)
143. [arxiv.org MMDU: A Multi-Turn Multi-Image Dialog Understanding Benchmark Opens in a new window](https://arxiv.org/html/2406.11833v2)
144. [openreview.net More Thought, Less Accuracy? On the Dual Nature of Reasoning in Opens in a new window](https://openreview.net/forum?id=XpL5eqjCjF)
145. [files.eric.ed.gov Seeing Is Solving: MLLMs, Reasoning, and Refusal in Visual Math Opens in a new window](https://files.eric.ed.gov/fulltext/EJ1506390.pdf)
146. [comp.nus.edu.sg exploring multi-grained concept annotations - NUS Computing Opens in a new window](https://www.comp.nus.edu.sg/~kanmy/papers/2412.05939v1.pdf)
147. [aclanthology.org Inconsistency-Aware Visual Self-Correction in MLLMs - ACL Anthology Opens in a new window](https://aclanthology.org/2026.emnlp-main.106.pdf)
148. [superbuilt.ai Opens in a new window](https://www.superbuilt.ai/evidence/replay-v1/sources.csv)
149. [media.eventhosts.cc VisWordBench: Bridging the Gap in Cross-modal Reasoning for Opens in a new window](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6258.pdf)
150. [openreview.net Unlocking Multimodal Mathematical Reasoning via Process Reward Opens in a new window](https://openreview.net/pdf?id=96I8PGPALv)
151. [arxiv.org arXiv:2408.08640v2 [cs.CL] 25 Sep 2024 Opens in a new window](https://arxiv.org/pdf/2408.08640?)
152. [arxiv.org URSA: Understanding and Verifying Chain-of-thought Reasoning in Opens in a new window](https://arxiv.org/html/2501.04686v1)
153. [openreview.net UnAC: Evoking Complicated Multimodal Reasoning ... - OpenReview Opens in a new window](https://openreview.net/attachment?id=zet8kGOi0q&name=pdf)
154. [arxiv.org VReST: Enhancing Reasoning in Large Vision-Language Models Opens in a new window](https://arxiv.org/html/2506.08691v1)
155. [openaccess.thecvf.com Chimera: Improving Generalist Model with Domain-Specific Experts Opens in a new window](https://openaccess.thecvf.com/content/ICCV2025/papers/Peng_Chimera_Improving_Generalist_Model_with_Domain-Specific_Experts_ICCV_2025_paper.pdf)
156. [escholarship.org UCLA Electronic Theses and Dissertations - eScholarship Opens in a new window](https://escholarship.org/content/qt678864d8/qt678864d8.pdf?v=lg)
157. [arxiv.org Unlocking Multimodal Mathematical Reasoning via Process Reward Opens in a new window](https://arxiv.org/html/2501.04686v6)
158. [bytez.com MIRL: Mutual Information-Guided Reinforcement Learning for Vision Opens in a new window](https://bytez.com/docs/arxiv/2605.01520/paper)
159. [researchgate.net MathGLM-Vision: Solving Mathematical Problems with Multi-Modal Opens in a new window](https://www.researchgate.net/publication/384266853_MathGLM-Vision_Solving_Mathematical_Problems_with_Multi-Modal_Large_Language_Model)
160. [commits.ecosyste.ms lupantech/mathvista commits | GitHub | Ecosyste.ms: Commits Opens in a new window](https://commits.ecosyste.ms/hosts/GitHub/repositories/lupantech%2Fmathvista/commits)
161. [chapterpal.com Are We on the Right Way for Evaluating Large Vision-Language Opens in a new window](https://www.chapterpal.com/s/jv6fw5kq/are-we-on-the-right-way-for-evaluating-large-vision-language-models)
162. [arxiv.org Multimodal Mathematical Reasoning with Diverse Solving Perspective Opens in a new window](https://arxiv.org/pdf/2507.02804)
163. [openreview.net Multimodal Mathematical Reasoning with Diverse Solving Perspective Opens in a new window](https://openreview.net/attachment?id=5rXv2q4lUo&name=pdf)
164. [github.com GitHub - ivanfioravanti/vlm-bakeoff: VLM bake-off — MLX vs GGUF Opens in a new window](https://github.com/ivanfioravanti/vlm-bakeoff)
165. [openreview.net SEMANTIC-PRESERVING EARLY EXIT FOR REASONING MODELS Opens in a new window](https://openreview.net/pdf?id=JNgPhwB5l0)
166. [linhh29.github.io Unified-MAS: Domain-Specific Nodes for Automatic Multi-Agent Opens in a new window](https://linhh29.github.io/blog/Unified-MAS/index.html)
167. [arxiv.org Can Linguistic Reasoning Vectors Enhance Multimodal ... - arXiv Opens in a new window](https://arxiv.org/pdf/2609.31140)
168. [huggingface.co Added model files · microsoft/Phi-4-multimodal-instruct at d93d2f6 Opens in a new window](https://huggingface.co/microsoft/Phi-4-multimodal-instruct/commit/d93d2f65203bb711dbf5342abfe840ec73b34ba6)
169. [github.com MathVista/evaluation/generate_response.py at main - GitHub Opens in a new window](https://github.com/lupantech/MathVista/blob/main/evaluation/generate_response.py)
170. [github.com MTRE/README.md at main - lanl - GitHub Opens in a new window](https://github.com/lanl/MTRE/blob/main/README.md)
171. [openreview.net COT-MT - OpenReview Opens in a new window](https://openreview.net/pdf/076c67dc9f9d4f0f19c7c7f2a59c978d09d49cca.pdf)
172. [arxiv.org ESC : Emotional Self-Correction for Reliable Vision Language Models Opens in a new window](https://arxiv.org/html/2607.02089v1)
173. [arxiv.org MMEvalPro: Calibrating Multimodal Benchmarks Towards ... - arXiv Opens in a new window](https://arxiv.org/html/2407.00468v1)
174. [arxiv.org Are We on the Right Way for Evaluating Large Vision-Language Opens in a new window](https://arxiv.org/html/2403.20330v1)
175. [mmstar-benchmark.github.io MMStar Opens in a new window](https://mmstar-benchmark.github.io/)
176. [alphaxiv.org 我们评估大型视觉-语言模型的方法是否正确？ - alphaXiv Opens in a new window](https://www.alphaxiv.org/zh/abs/2403.20330)
177. [aclanthology.org What Multimodal Chain-of-Thought Reasoning Can and Cannot Do Opens in a new window](https://aclanthology.org/2026.acl-long.387.pdf)
178. [proceedings.iclr.cc TRACEABLE EVIDENCE ENHANCED VISUAL GROUNDED Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/f09ab24aa37ae2664b3d923cdb0319b5-Paper-Conference.pdf)
179. [blog.csdn.net MMStar_mmstar benchmark-CSDN博客 Opens in a new window](https://blog.csdn.net/qq_29788741/article/details/137369239)
180. [github.com GLM-4.5V.md - GitHub Opens in a new window](https://github.com/zai-org/GLM-OCR/blob/main/examples/result/GLM-4.5V/GLM-4.5V.md)
181. [neurips.cc R1-ShareVL: Incentivizing Reasoning Capabilities of Multimodal Opens in a new window](https://neurips.cc/virtual/2025/poster/116391)
182. [huggingface.co Upload folder using huggingface_hub · JOSESMOKE/tear_445 at Opens in a new window](https://huggingface.co/JOSESMOKE/tear_445/commit/3b2e98004553f52adecaf494441529dcb0209949?diff=split)
