<!-- Generated via Gemini Deep Research (https://gemini.google.com/app/81c7ec8ee8ad994f) on 2026-12-29 -->
<!-- Audit guidelines: https://github.com/stlin256/paper-broadside/blob/main/AGENTS.md -->

# OpenVLA（arXiv:2406.09246）评测协议、指标算术与可复现性独立科研审计报告

本审计严格遵循公开可验证原则，在对 **OpenVLA**（`arXiv:2406.09246v2/v3`）与 **SimplerEnv**（`arXiv:2405.05941`）等主流具身操作工作进行初步筛查后，聚焦于公开证据链最完整、社区复现争议最集中的 **OpenVLA** 官方论文与开源仓库（`https://github.com/openvla/openvla`），并以 SimplerEnv 中的跨基准评测结果作为对照核查。核心审计结论如下：**在已核查的主表与附录表格（Table 1、Table 2、Table 6 与 Table 12）中，未发现各任务套件均值加总错误、重试预算隐匿或蓄意数据造假的直接证据**；但审计识别出四类具有公开证据支撑的评测脆弱性、统计口径异常与工程实现偏差。

第一，官方 LIBERO 依赖文件（`experiments/robot/libero/libero_requirements.txt`）未锁定 `mujoco` 版本，而 `mujoco >= 3.3.3` 引入的渲染光照变暗与 `mujoco >= 3.4.0` 引入的物理沉降变化，会导致官方开源权重 `openvla/openvla-7b-finetuned-libero-object` 在 `LIBERO-Object` 上的成功率静默下跌 16.0–20.4 个百分点（由论文报告的 88.4% 降至 68.0%–72.4%）。在 68.0%–71.0% 的多数社区复现案例及 Issue `#282` 的全套四套件实测中，OpenVLA 的四套件均值会由 76.5% 跌至 71.15%–72.15%，在数值上低于 Octo（75.1%）与从头训练的 Diffusion Policy（72.4%）；即便按未降级复现中的最高值 72.4% 测算，四套件均值也降至 72.50%，仍落后于 Octo 2.60 个百分点。第二，附录 Table 12 声称结果取自 3 个随机种子，但 12 个单套件标准误（StdErr）均紧密贴合将 1,500 次 rollout 视为独立同分布样本的伯努利标准误，掩盖了跨种子方差，且 Diffusion Policy 与 OpenVLA 的四套件均值标准误（0.7% 与 0.6%）均与 N = 6,000 合并伯努利公式及分层误差传播公式存在可验证的算术不一致。第三，OpenVLA 在 LIBERO 上并未采用原始基准数据，而是通过 `regenerate_libero_dataset.py` 执行了 256×256 升分辨率重渲染、无动作帧过滤（`is_noop`）、失败轨迹剔除及 180° 旋转（`[::-1, ::-1]`），该清洗流程直接缓解了单步自回归 VLA 容易卡死的架构短板，却在 Table 12 中混入了作者事后在 Issue `#218` 承认“较为不受控（more uncontrolled）”的外部对比行，且作者在 Issue `#162` 明确表示不计划开源受控基线的训练与评测代码。第四，官方微调脚本 `vla-scripts/finetune.py` 缺失梯度裁剪，导致社区在默认配置下复现出 0% 成功率的模式崩塌，且 OpenVLA 预训练权重在 SimplerEnv WidowX 仿真任务上呈现出与真实机器人评测（BridgeData V2）截然相反的性能断层。

## 1. 审计范围、文献初筛与公开证据锚点

为在单篇深度审计中确保证据扎实与可证伪性，前期对建议考察方向中的四项代表性基准与模型进行了公开 Issue 与源码初筛。Octo（`arXiv:2405.12213`，`github.com/octo-models/octo`）在 Issue `#138`（关联提交 `cf170b6`）与 `#116` 中暴露出论文所述图像 `[-1, 1]` 归一化方式与动作坐标系在代码或正文中表述不够清晰的问题；CALVIN（`arXiv:2112.03227`，`github.com/mees/calvin`）在 Issue `#41` 中被报告存在 `scene_A`（红-粉）与 `scene_C`（红-蓝）的 `scene_obs` 物体坐标错配；SimplerEnv（`arXiv:2405.05941`，`github.com/simpler-env/SimplerEnv`）则在 Issue `#78` 与 `#92` 中记录了 OpenVLA 在 WidowX 仿真与真机之间高达数十个百分点的评测落差。综合评估后，OpenVLA（`arXiv:2406.09246`）同时具备高影响力的基准范式地位（其 LIBERO 重构脚本成为 2024–2026 年大量后续 VLA 论文的事实标准）、完整的表格统计数据、公开微调与评测源码、官方 HuggingFace 权重以及多方独立复现记录，故确定为主审对象，并将 SimplerEnv 的跨基准 WidowX 表现纳入对照核查。

论文版本演进方面，`arXiv:2406.09246v1` 提交于 2024 年 6 月 13 日；`v2` 更新于 2024 年 9 月 4 日，首次在附录 Appendix E 与 Table 12 中补充 LIBERO 仿真微调实验并在 GitHub 仓库发布评测说明；`v3` 修订于 2024 年 9 月 5 日（当前最新版本）。论文正文第 5 节报告真机评测以及参数高效微调（Table 1）和量化推理（Table 2）消融，附录 E.1 与 E.2 承载 LIBERO 仿真实验设置与 Table 12 结果（第三方基准索引站 `roboticinference.com` 标注其位于 `v3` PDF 第 37 页）。下表汇总本次审计追踪到的全部公开材料锚点。

| 证据类别 | 公开来源与版本或路径 | 关键定位标识符（章节、表格、函数或 Issue） | 审计核查用途 |
| --- | --- | --- | --- |
| 论文主文与附录 | `https://arxiv.org/abs/2406.09246`（`v2`: 2024-09-04；`v3`: 2024-09-05） | Sec 3.4、Sec 5.3（Table 1）、Sec 5.4（Table 2）、Fig 3 & Table 4、Fig 4 & Table 6、Appendix E.1/E.2 & Table 12 | 核查指标定义、样本量、均值与标准误算术一致性及实验协议描述 |
| 官方数据集重构脚本 | `github.com/openvla/openvla`（`main`）：`experiments/robot/libero/regenerate_libero_dataset.py` | `is_noop(action, prev_action=None, threshold=1e-4)`、`if done:`、256×256 渲染与 180° 旋转注释 | 核查 LIBERO 训练数据相对原始基准的隐性清洗与变换 |
| 官方 LIBERO 评测脚本 | `github.com/openvla/openvla`（`main`）：`experiments/robot/libero/run_libero_eval.py` | `GenerateConfig`、`eval_libero`、`unnorm_key`、`max_steps`、`num_steps_wait=10`、`center_crop`、`invert_gripper_action`、`except Exception as e:` | 核查评测预算、反归一化键值、断言保护与异常处理 |
| 图像预处理与模型工具 | `experiments/robot/libero/libero_utils.py`；`experiments/robot/openvla_utils.py` | `get_libero_image`（`[::-1, ::-1]`）、`get_vla`、`get_processor`、`get_vla_action` | 核查推理侧图像旋转、中心裁剪与前向接口 |
| 依赖与训练配置 | `experiments/robot/libero/libero_requirements.txt`；`vla-scripts/finetune.py`；`README.md` | `robosuite==1.4.1`（未锁定 `mujoco`）、未调用 `clip_grad_norm_`、A100 与包版本声明 | 核查物理引擎与渲染器漂移、训练稳定性与软硬件依赖 |
| 官方开源权重与数据 | HuggingFace：`openvla/openvla-7b-finetuned-libero-{spatial,object,goal,10}`；`openvla/modified_libero_rlds` | 4 个独立微调检查点与 RLDS 转换数据集 | 核查零改动复现官方检查点时的指标漂移 |
| 社区与上游追踪 Issue | `openvla/openvla` `#84,#162,#199,#215,#218,#281,#282,#287,#295,#299,#316,#333,#335,#346`；`Lifelong-Robot-Learning/LIBERO` `#88,#140,#141`；`huggingface/lerobot` `#4390`；`simpler-env/SimplerEnv` `#78,#92` | 独立复现日志、作者回复、MuJoCo 3.3.2/3.3.3/3.4.0 对照实验 | 核查作者承认状态、跨环境复现数据与真机/仿真断层 |

需如实说明两项检索局限：第一，在数据检索阶段，直接抓取 `arXiv:2406.09246v3` HTML 全文中的附录 Appendix E 正文与 Table 4 逐任务明细时返回页面不可访问错误，因此 Table 12 的具体数值以官方 GitHub `README.md`、同团队后续论文 OpenVLA-OFT（`arXiv:2502.19645v1`）为主证，辅以第三方论文索引站（`wikillm.com`、`roboticinference.com`）补齐 Diffusion Policy Spatial 标准误（`±1.1`）、BridgeData V2 均值（`70.6%`）以及“附录 E 未列出 3 个随机种子值”的核查记录；第二，受公开索引粒度限制，本审计未锁定 `openvla/openvla` 主分支的单次历史 commit SHA（文末第三方复核规程已要求显式记录 `git rev-parse HEAD`），而外部对照仓库中已核验的 commit SHA（如 `octo-models/octo` 提交 `cf170b6` 与 `openpi` 依赖锁定提交 `2692235c93ae7a68101b320f8d1cdecee3fe78ab`）均按原样保留。

## 2. 核心发现一：未锁定的物理与渲染依赖引发 LIBERO-Object 静默崩塌与榜单反转

在具身智能基准评测中，隐蔽性最高的复现偏差往往并非运行报错，而是评测脚本无警告跑完 500 个回合，却因底层仿真器版本漂移产出显著失真的分数。OpenVLA 的 LIBERO 评测链条正存在此类依赖锁缺失引发的静默退化，且其幅度足以改变方法间排名。

**直接观察到的事实（Directly Observed Facts）**：

在环境依赖层面，OpenVLA 官方 `experiments/robot/libero/libero_requirements.txt` 仅在 `robosuite 1.5` 移除 `single_arm_env.py` 引发破坏性导入错误后锁定了 `robosuite==1.4.1`，而其余依赖（`bddl`、`easydict`、`cloudpickle`、`gym`、`imageio[ffmpeg]`、`matplotlib`）均未锁定版本，文件中亦未声明 `mujoco` 版本约束。官方 `README.md` 虽给出了论文结果对应的部分软件栈（Python 3.10.13、PyTorch 2.2.0、`transformers 4.40.1`、`flash-attn 2.5.5` 与 NVIDIA A100 GPU），但未列出 `mujoco` 与 `robosuite` 的精确版本号。同时，上游 `LIBERO` 仓库自身锁定 `robosuite==1.4.0`，与 OpenVLA 锁定的 `robosuite==1.4.1` 存在小版本差异（第三方评测工具 `MINT-SJTU/RoboScope-Kit#155` 亦将 `robosuite 1.4.0` 与 `1.4.1` 列为 OpenVLA 轨迹分歧的已知排查因子之一）。

在实证复现层面，至少三组独立社区用户在严格执行官方评测命令（`python experiments/robot/libero/run_libero_eval.py --model_family openvla --pretrained_checkpoint openvla/openvla-7b-finetuned-libero-object --task_suite_name libero_object --center_crop True`）并直接加载作者发布的 HuggingFace 检查点时，均在 `LIBERO-Object` 上遭遇 16.0–20.4 个百分点的骤降。具体而言，Issue `#282` 报告者在其余三个套件分别取得 85.0%（Spatial，论文 84.7%）、75.8%（Goal，论文 79.2%）与 55.8%（Long，论文 53.7%），但 `LIBERO-Object` 仅为 68.0%（论文 88.4% ± 0.8%），四套件实测均值仅 71.15%；该用户排查了更换随机种子（3、15）、重下数据集、将 `max_steps` 增至 300（68.6%）及关闭 Flash-Attention（69%）均未解决问题。同一 Issue 下另一名复现者在 `LIBERO-Object` 上两次独立运行仅得 72.4% 与 71.0%；Issue `#335` 报告者在种子 7 与 21 上仅得 69.4%（低 19.0 个百分点），而其余三套件与论文偏差均小于 3%。当两名复现者参照 `Lifelong-Robot-Learning/LIBERO#88` 仅执行 `pip install mujoco==3.3.2` 后，`LIBERO-Object` 成功率即回升至 84.8% 与 85.2%。

上游与跨仓库排查进一步揭示了两条独立的 MuJoCo 版本漂移通道：其一是**视觉渲染通道**（`Lifelong-Robot-Learning/LIBERO#88`、`PR#140` 与 `BadLIBERO` 数据集文档记载），自 `mujoco 3.3.3` 起渲染光照条件发生变化并伴随地板变暗；其二是**物理初始化通道**（`huggingface/lerobot#4390`、`Lifelong-Robot-Learning/LIBERO#141` 与 `LUOyk1999/SimVLA#14` 记载），`libero_spatial` 第 5 号任务（将小碗上的黑碗放到盘子上）的初始状态文件将黑碗置于小碗上方约 11 cm 处并依赖 `env.reset()` 物理沉降，但在 `mujoco >= 3.4.0` 下黑碗不再正常落座，而是斜卡在碗沿且约半数悬空，在策略接收到第一帧图像前即破坏了任务前提。作为对照，后续部分开源仓库已不得不显式固定低版本仿真器，例如 `openpi` 锁定 `mujoco==3.2.3`（提交 `2692235c93ae7a68101b320f8d1cdecee3fe78ab`），`RLinf/LaWAM` 文档亦要求安装 `mujoco==3.3.2。

**推测性解释与二级影响（Speculative Explanations & Implications）**：

`LIBERO-Object` 对 `mujoco >= 3.3.3` 的光照与材质变暗格外敏感，一个合理的机理解释在于：OpenVLA-7B 在预训练阶段未充分引入视觉颜色/光照数据增强（这一点与 SimplerEnv 协作维护者在 Issue `#92` 中关于 OpenVLA 视觉脆弱性的观察相呼应），而 `LIBERO-Object` 的核心辨别任务是在桌面场景中区分 10 种外观各异的食品容器（字母汤罐头、奶油奶酪、沙拉酱、烧烤酱、番茄酱等），环境光照与反差变化更容易干扰纯第三人称 RGB 视觉编码。同时，即便回退至 `mujoco==3.3.2`，社区复现值（84.8%–85.2%）仍较论文报告值（88.4%）低 3.2–3.6 个百分点，这可能与作者实际实验时使用更早期的 MuJoCo 版本（如 3.2.x）或非 A100 GPU 上的数值非确定性有关。若后续研究按 OpenVLA 官方仓库默认依赖复跑 OpenVLA 基线，或在不同 MuJoCo 版本下将新方法与论文中的 76.5% 直接同表比较，仅此一项环境漂移就可能引入 4.00–5.35 个百分点的隐性偏置。

## 3. 核心发现二：主表与附录指标的算术复核及标准误口径异常

本审计对论文正文 Table 1（Sec 5.3）、Table 2（Sec 5.4）、Table 6 / Fig 4（Google Robot 评测）以及附录 Table 12（Appendix E.2 LIBERO 仿真基准）的全部公开数值执行了逐项算术还原与二项/分层标准误校验。结果表明，论文各项均值加总与真机小样本表格基本自洽，但附录 Table 12 的标准误存在可验证的公式矛盾与聚类层级低估。

**直接观察到的事实（Directly Observed Facts）**：

对 Table 12（Appendix E.2，LIBERO 仿真基准）的均值核查显示，三个受控方法的四套件算术平均均与报告值一致：Diffusion Policy 为 `(78.3 + 92.5 + 68.3 + 50.5) / 4 = 72.400%`（报告 72.4%），Octo 为 `(78.9 + 85.7 + 84.6 + 51.1) / 4 = 75.075%`（四舍五入报告 75.1%），OpenVLA 为 `(84.7 + 88.4 + 79.2 + 53.7) / 4 = 76.500%`（报告 76.5%）。然而在标准误（StdErr）层面，对照官方 `README.md` 与论文表述“每个成功率均为 3 个随机种子 × 500 回合的均值”，核算揭示出下表所列的三处舍入/公式异常：

| 模型（Table 12） | 指标项 | 论文报告均值 ± StdErr | 伯努利理论 SE（$\sqrt{p(1-p)/N}$ | 分层传播 SE（$\frac{1}{4}\sqrt{\sum \mathrm{SE}_i^2}$ | 算术核查判定 |
| --- | --- | --- | --- | --- | --- |
| Diffusion Policy (scratch) | Spatial / Object / Goal / Long | 78.3±1.1 / 92.5±0.7 / 68.3±1.2 / 50.5±1.3% | 1.064 / 0.680 / 1.201 / 1.291%（N = 1,500） | — | 4 项均与 N = 1,500 伯努利 SE 四舍五入吻合 |
| Diffusion Policy (scratch) | **Average** | **72.4 ± 0.7%** | **0.577%**（N = 6,000，应舍入为 0.6%） | **0.542%**（由报告 SE 传播为 0.549%） | **异常**：报告 0.7% 高于合并值 0.123 pp、高于分层值 0.158 pp |
| Octo (fine-tuned) | **Spatial** / Object / Goal / Long | **78.9±1.0** / 85.7±0.9 / 84.6±0.9 / 51.1±1.3% | **1.053** / 0.904 / 0.932 / 1.291%（N = 1,500） | — | Object/Goal/Long 吻合；**Spatial 理论值 1.053% 常规舍入为 1.1%，高于报告 1.0%** |
| Octo (fine-tuned) | Average | 75.1 ± 0.6% | 0.558%（N = 6,000，舍入为 0.6%） | 0.528%（由报告 SE 传播为 0.519%） | 与 N = 6,000 合并伯努利吻合；高于分层值 |
| OpenVLA (fine-tuned) | Spatial / Object / Goal / Long | 84.7±0.9 / 88.4±0.8 / 79.2±1.0 / 53.7±1.3% | 0.929 / 0.827 / 1.048 / 1.287%（N = 1,500） | — | 4 项均与 N = 1,500 伯努利 SE 四舍五入吻合 |
| OpenVLA (fine-tuned) | **Average** | **76.5 ± 0.6%** | **0.547%**（N = 6,000，应舍入为 0.5%） | **0.519%**（由报告 SE 传播为 0.509%） | **异常**：合并与分层公式均四舍五入为 0.5%，低于报告值 0.6% |

作为对照，对**正文其余三张核心表格的核查均未发现算术矛盾**。在 Table 1（Sec 5.3，Franka-Tabletop PEFT 消融，N = 33 回合）中，Full FT（69.7 ± 7.2%，对应 23.0/33 = 69.70%）、Last layer only（30.3 ± 6.1%，10.0/33）、Frozen vision（47.0 ± 6.9%，15.5/33 = 46.97%）、Sandwich（62.1 ± 7.9%，20.5/33 = 62.12%）、LoRA r = 32（68.2 ± 7.5%，22.5/33 = 68.18%）与 LoRA r = 64（68.2 ± 7.8%，22.5/33 = 68.18%）均精确对应 0.5 分步长的部分得分计数；由于三值分布 `{0, 0.5, 1}` 的方差严格低于同均值二元分布 `{0, 1}`，其报告标准误（6.1%–7.9%）略低于纯二元样本标准误（8.12%–8.82%）在数理上完全自洽，且 LoRA r = 32 可训练参数占比 `97.6 / 7188.1 = 1.358%` 与正文所述“1.4%”相符。在 Table 2（Sec 5.4，8 个代表性 BridgeData V2 量化评测任务）中，按正文 BridgeData V2 每任务 10 次试次计（即 N = 80 回合），bfloat16（71.3 ± 4.8%，57.0/80 = 71.25%）、int8（58.1 ± 5.1%，46.5/80 = 58.125%）与 int4（71.9 ± 4.7%，57.5/80 = 71.875%）同样吻合半整数部分得分及相应略低的标准误。在 Table 6 / Fig 4（Google Robot 评测，12 任务 × 5 次 = 60 回合）中，RT-2-X（78.3 ± 5.4%，47/60，二元样本 SE = 5.36%）、RT-1-X（33.3 ± 6.1%，20/60，SE = 6.14%）、Octo（26.7 ± 5.8%，16/60，SE = 5.76%）与 OpenVLA（85.0%，51/60；该行标准误在公开摘录中未显示）的整数计数与二元样本标准误同样严密吻合。

**推测性解释与统计含义（Speculative Explanations & Statistical Implications）**：

对照正文小样本表格的严密自洽，Table 12 的两项统计特征更值得审视。首先，12 个单套件 SE 紧密贴合 $\sqrt{p(1-p)/1500}$

## 4. 核心发现三：LIBERO 数据集重构、180° 旋转与基线对比失衡

针对官方代码库 `experiments/robot/libero/` 目录的逐项代码审计表明，OpenVLA 实际微调与评测的“LIBERO”经历了四重定制化数据重构，而评测协议设定与未开源的受控基线进一步放大了跨方法、跨框架的可比性风险。

**直接观察到的事实（Directly Observed Facts）**：

在训练数据清洗层面，`experiments/robot/libero/regenerate_libero_dataset.py` 的头部文档与主循环清楚记载了四项改造：通过在仿真器中回放原始遥操作演示，将观测图像分辨率由 128×128 提升至 256×256；调用 `is_noop(action, prev_action=None, threshold=1e-4)` 过滤静止动作帧（判定标准为非夹爪维度的欧氏范数 `np.linalg.norm(action[:-1]) < 1e-4` 且当前夹爪指令等于前一步夹爪指令，首步仅检查第一条件）；在回放结束时仅当 `if done:` 为真才保存轨迹，剔除所有重放失败的演示；以及在 HDF5 转 RLDS 流程中对图像执行 180° 旋转。在 GitHub Issue `#316` 中，用户将同一重构脚本应用于 `LIBERO-90` 时发现，任务 `LIVING_ROOM_SCENE_2_pick_up_the_butter_and_put_it_in_the_basket` 在经过过滤后全部演示均被移除（`LIBERO-10` 未出现该现象）。

在图像朝向与推理预处理层面，`experiments/robot/libero/libero_utils.py` 的 `get_libero_image(obs, resize_size)` 对第三人称相机帧 `obs["agentview_image"]` 执行了 `[::-1, ::-1]` 切片操作，并注释为 `"rotate 180 degrees to match train preprocessing"[cite: 27, 29]。对此，Issue `#295`（2025 年 8 月提交，截至观测仍为 Open 且无作者回复）指出，若仅因渲染帧上下颠倒而做矫正，标准操作应为垂直翻转而非同时翻转左右轴的 180° 旋转。在视图切分方面，OpenVLA 的 Table 12 模型仅接收单个第三人称视角与语言指令，未使用腕部相机或本体状态（作者后续工作 OpenVLA-OFT 加入腕部相机与本体状态后将均值由纯第三人称的 95.3% 提至 97.1%）。

在官方评测脚本 `experiments/robot/libero/run_libero_eval.py` 的协议核查方面，未发现动作反归一化键误用或隐匿重试预算的直接证据，但暴露出三项实现细节与跨框架分歧。其一，关于 **`unnorm_key` 与夹爪映射**：脚本先令 `cfg.unnorm_key = cfg.task_suite_name`，随后在 `cfg.unnorm_key not in model.norm_stats` 且存在 `{cfg.unnorm_key}_no_noops` 时自动切换至 `_no_noops` 键并断言存在，避免静默回退至 `bridge_orig`；同时针对 `openvla` 族模型执行 `normalize_gripper_action` 与 `invert_gripper_action(action)[cite: 24, 25, 48]。其二，关于**初始状态、回合预算与 `center_crop`断言**：脚本通过`task_suite.get_task_init_states(task_id)`顺序遍历每任务`num_trials_per_task = 50`个固定初始场景（每套件 500 回合），先执行`num_steps_wait = 10` 步稳定等待，再按各套件最长训练演示硬编码步数上限——`libero_spatial` 为 220 步（最长演示 193 步）、`libero_object` 为 280 步（最长演示 254 步）、`libero_goal` 为 300 步、`libero_10` 为 520 步、`libero_90`为 400 步[cite: 24, 40, 49, 50]。第三方工程评测对比指出，HuggingFace LeRobot 将`LIBERO-Spatial` 步数上限放宽至 280 步（多出 60 步），使“LIBERO-Spatial”这一指标名称在跨框架间并不等价[cite: 40]。此外，`run_libero_eval.py`中的保护断言写作`if "image_aug" in cfg.pretrained_checkpoint: assert cfg.center_crop`，但官方 HuggingFace 权重名（如 `openvla/openvla-7b-finetuned-libero-spatial`）并不含 `"image_aug"`子串，若用户显式传入`--center_crop False`，该断言并不会拦截（仅依赖 `GenerateConfig`默认值`center_crop: bool = True`）[cite: 5, 24]。其三，关于**异常处理与重试审计**：脚本包含 `except Exception as e: print(f"Caught exception: {e}")`并写入日志文件的捕获分支。需明确说明的是，由于公开索引未能提取该`except` 块之后的完整循环控制流，本审计无法静态确认发生异常时是计为失败、跳过单步抑或排除在分母之外，故将该代码段列为第三方本地复核的首要检查点。

在基线对比与透明度层面，官方 `README.md`（2024 年 10 月 15 日新增的故障排查章节）明确写道：因 OpenVLA 未采用动作分块（action chunking），模型对微调数据中的停顿或微小动作极为敏感，推理时容易“卡死”。而当社区用户在 Issue `#162` 请求复现 Table 12 中的基线结果时，作者回复表示**不计划发布任何基线方法的代码或检查点**；社区用户在 Issue `#215` 中自行尝试复现 Octo 的 LIBERO 微调评测时，成功率始终为 0%。同时，作者在 Issue `#218` 中承认 LIBERO 结果表的最后几行（与其他 SOTA 方法的对比）“较为不受控（more uncontrolled）”。

**推测性解释与二级影响（Speculative Explanations & Implications）**：

尽管 OpenVLA 的 `*_no_noops` 重构后来被 OpenVLA-OFT、`openpi` 等诸多后续工作沿用为新事实标准，但在原论文 Table 12 的对照语境下，它引入了结构性不对称的潜在风险。一方面，剔除 `no-op` 动作精准对应了单步自回归离散解码模型（OpenVLA）最突出的推理卡死缺陷，而对具备动作分块（K = 8）机制的 Diffusion Policy 等基线的边际收益未必同等显著；另一方面，在训练与推理两端同步施加 180° 旋转虽然维持了微调阶段的分布内一致，却将场景左右镜像反转，可能与预训练 VLM（SigLIP + DINOv2 + Llama 2）及 Open-X 机器人预训练中习得的左右空间语言先验产生冲突（例如 `LIBERO-10` 中包含将杯子分别放至左边盘子与右边盘子的指令），需要依靠微调权重重新适配。由于作者未公开 Diffusion Policy 与 Octo 在该重构数据上的训练与评测脚本，外部审计无法核实受控基线在 256×256 输入、图像旋转、`center_crop` 及超参数搜索上是否与 OpenVLA 处于同等优化水平。

## 5. 核心发现四：微调代码缺陷、硬件非确定性与跨基准（SimplerEnv）断层

进一步向上游训练脚本与外部独立仿真基准延伸审计后，发现 OpenVLA 的复现脆弱性不仅局限于 LIBERO 仿真依赖，还贯穿了 LoRA 微调实现、推理库版本、硬件精度与零样本跨域迁移。

**直接观察到的事实（Directly Observed Facts）**：

在官方微调脚本实现上，Issue `#333` 报告了一组高度受控的消融证据：研究者在 Lambda Labs GH200（ARM64、H100、CUDA 12.3、PyTorch 2.2）上，严格使用官方配置（LoRA `rank=32`、`LR=5e-4`、`batch=16`、10k 步）在 `libero_spatial_no_noops` 上运行 `vla-scripts/finetune.py`，发现训练约至第 6,000 步时出现剧烈 loss 尖峰（约从 2.2 飙升至 5.2），动作 token 准确率骤降至接近 0 且无法恢复（最终仅 0.39，正常预期约 0.90 以上），在 10 任务 × 5 试次的评测中成功率为 **0/50（0%）**，表现为无视图像观测、每步输出相同动作 token 的模式崩塌。源码检查显示 `vla-scripts/finetune.py` 直接使用原始 `AdamW` 且**未包含梯度裁剪（`torch.nn.utils.clip_grad_norm_`）**；仅在优化器步进前添加 `max_norm=1.0` 梯度裁剪后，20k 步训练 loss 稳定从 2.4 降至 0.68、准确率升至 0.82 且不再出现尖峰。Issue `#333` 同时指出，多名用户在 Issue `#299`（自 2025 年 9 月起未关闭）中报告了相同的 0% 成功率微调崩塌现象（另有用户在 `#281` 中因 batch size 与官方超参不同仅复现出 79.0% vs 84.7%）。

在推理库与硬件敏感性方面，Issue `#287` 引用 `#346` 指出，在新版 `transformers` 环境下存在一个**静默缺陷，导致输入图像根本未被模型消费**（而官方仅在 `README.md` 提示固定 `transformers==4.40.1`）；Issue `#199` 亦记录了高版本 `transformers` 导致的 `AttributeError` 崩溃。在硬件层面，Issue `#333` 在同一台 GH200（因无 ARM64 预编译 wheel 而未安装 `flash-attn`）上直接评测作者官方权重 `openvla/openvla-7b-finetuned-libero-spatial`，仅获得 **37/50 = 74.0%**，较论文在 x86 A100 上报告的 84.7% 低 10.7 个百分点。值得注意的是，OpenVLA 团队随后在 `openvla-oft` 文档（`ALOHA.md`）中专门发出跨设备警示：“请务必使用与训练时相同的设备/GPU 测试策略，否则性能可能大幅下降”（若跨卡测试，需使用 `vla-scripts/merge_lora_weights_and_save.py` 在目标测试 GPU 上重新合并 LoRA 权重）。此外，第三方性能分析报告 `MINT-SJTU/RoboScope-Kit#155` 在对比并行评测框架与原生串行脚本运行 OpenVLA LIBERO 时，记录了 200 回合中出现 **23 次成败结果分歧**，并将其归因于 `float32/float64` 精度、`robosuite 1.4.0/1.4.1` 及 RNG 历史差异。

在跨基准对照核查（BridgeData V2 真机 vs. SimplerEnv 仿真）方面，OpenVLA 论文正文第 5 节（Fig 3 / Table 4）在真实 WidowX 机器人上通过 A/B 评测（17 任务 × 10 回合 = 170 回合）报告领先于 RT-2-X、Octo 与 RT-1-X（第三方摘要站 `wikillm.com` 摘录其 BridgeData V2 均值为 **70.6%**）；独立研究者在 `SimplerEnv#78` 中亦报告，OpenVLA 在真实 toy kitchen 的 *Put Carrot on Plate* 任务上可达约 **65%** 成功率。然而，将同一预训练检查点 `openvla/openvla-7b`（设定 `policy_setup: widowx_bridge`、`unnorm_key: bridge_orig`）部署至 SimplerEnv 的 WidowX Bridge 仿真环境时，性能大幅下滑：`SimplerEnv#78` 测得 *Put Carrot on Plate* 仿真成功率骤降至约 **10%**（真机 65% vs 仿真 10%，落差约 55 个百分点），而 Google Robot 视觉匹配下的 *Move Near* 任务表现相对正常；`openvla/openvla#84` 与 `SimplerEnv#92` 同样报告 WidowX 任务几乎无法完成。SimplerEnv 协作者 `@xuanlinli17` 在 `#92` 中直接回复确认：“OpenVLA 众所周知对 Simpler Bridge 视觉极其脆弱（因其在训练时未使用数据增强）”。同时，`SimplerEnv#78` 对末端执行器轨迹（`ee_yaw_sim_ee_traj.pdf`）的实测比对还显示仿真与真机在偏航角响应上存在偏差，SimplerEnv 维护者对此说明其控制器参数已基于 OXE Bridge 完成系统辨识（sysID），但真实控制为非阻塞式且刚度略高。

**推测性解释（Speculative Explanations）**：

将上述跨基准与跨硬件证据串联起来，可以提出一个统一的技术假说：OpenVLA 预训练阶段缺乏系统性的视觉颜色/光照增强（微调阶段亦仅采用 90% 随机裁剪增强，推理对应 `--center_crop True`），使其在零样本 SimplerEnv WidowX 渲染域迁移以及 `mujoco >= 3.3.3` 光照变暗场景中同时表现出剧烈的视觉分布外脆弱性。而在无视觉变化的纯硬件切换场景（A100 vs GH200 / 有无 Flash-Attention）下仍出现超过 10 个百分点的落差，推测源于 bfloat16 浮点累加顺序微小差异经由 7B 语言模型 7-token 自回归离散动作解码被逐帧放大——一旦 logits 扰动跨越 256-bin 离散动作边界，就会在闭环控制中演化为抓取偏位或任务超时。

## 6. 审计总结矩阵：事实与推测边界、作者回应状态及未见异常项

下表汇总全部核查维度，严格区分公开可验证的直接事实与尚待进一步实验证伪的推测性解释，并记录作者在 arXiv 版本更新、官方文档及 GitHub Issue 中的承认或修复状态。

| 审计维度与定位 | 影响程度 | 作者承认或修复状态 | 直接观察到的事实（公开可验证） | 推测性解释（待进一步证伪） |
| --- | --- | --- | --- | --- |
| 1. `libero_requirements.txt` 未锁定 `mujoco`（`LIBERO-Object` 骤降） | **高**（可致榜单反转） | **未修复**（仅锁定 `robosuite==1.4.1`，未声明 `mujoco` 版本） | 官方权重在默认环境下 `LIBERO-Object` 仅得 68.0%–72.4%（较报告 88.4% 低 16.0–20.4 pp）；仅执行 `pip install mujoco==3.3.2` 即回升至 84.8%–85.2%；`>=3.3.3` 光照变暗、`>=3.4.0` 破坏 `spatial` 任务 5 沉降 | 缺少颜色/光照增强的纯第三人称视觉编码器对多容器外观辨识任务高度敏感；回退 3.3.2 后残余约 3 pp 落差可能源于更旧 MuJoCo 版本或非 A100 精度差异 |
| 2. Table 12 标准误算术与聚类口径异常（`arXiv:2406.09246v2/v3` Appendix E.2） | **中高**（影响显著性判断） | **未说明**（第三方索引核查称未披露 3 个种子值，亦未开源 SE 汇总脚本） | 12 个单套件 SE 紧密贴合 N = 1,500 伯努利曲线；Diffusion Policy 均值 SE 报告 0.7%（N = 6,000 合并值 0.577%、分层值 0.542%）；OpenVLA 均值 SE 报告 0.6%（合并值 0.547%、分层值 0.519%）；Octo Spatial 报告 1.0%（理论 1.053%） | 扁平池化 rollout 低估了跨种子方差；均值 SE 偏差可能源于误用分母（如 N = 4,500）的非标准汇总脚本或排版录入笔误 |
| 3. LIBERO 数据重构、180° 旋转与基线不对称（`regenerate_libero_dataset.py`、`#162`、`#218`、`#295`） | **中高**（影响跨论文可比性） | **部分承认**（`#218` 承认表末 SOTA 对比不受控；`#162` 拒开源基线；`#295` 未回复） | 重构脚本升至 256×256、过滤 `is_noop` 与失败轨迹并做 `[::-1, ::-1]` 180° 旋转；`README` 承认单步模型怕停顿卡死；`LIBERO-90` 某任务被清空（`#316`）；与 LeRobot Spatial 步数上限不一致（220 vs 280） | `no-op` 过滤对单步自回归架构收益具有结构性倾斜；180° 左右镜像可能削弱预训练 VLM 的原始左右方位先验 |
| 4. `finetune.py` 缺梯度裁剪及依赖/硬件脆弱性（`#287`、`#299`、`#333`、`#346`） | **中**（阻碍训练与跨卡复现） | **部分警示**（`README` 提示 A100/包版本；`ALOHA.md` 警示同卡测训；`finetune.py` 未见修复） | 无 `clip_grad_norm_` 导致约 6k 步 loss 飙升与 0/50 模式崩塌，加 `max_norm=1.0` 后稳定收敛；新版 `transformers` 存在静默丢图缺陷（`#346`）；GH200 无 Flash-Attn 评测官方权重跌至 74.0% vs 84.7% | bfloat16 矩阵乘累加顺序微差在 7-token 离散 256-bin 闭环自回归解码中被逐帧放大 |
| 5. SimplerEnv WidowX 零样本断层（`SimplerEnv#78`、`#92`、`openvla#84`） | **中**（揭示仿真域泛化局限） | **外部确认**（SimplerEnv 协作者确认视觉脆弱性） | 同一 `openvla-7b` 在真机 *Put Carrot on Plate* 约 65%（第三方摘录论文 Bridge 均值 70.6%），在 SimplerEnv 骤降至约 10%，且伴随末端 yaw 轨迹差异 | 预训练缺少视觉数据增强叠加 WidowX 仿真动力学与真机非阻塞控制刚度差异共同导致 |
| 6. 已核查未发现异常项（均值加总、部分得分与 `unnorm_key` 逻辑） | **正常（未见异常）** | — | Table 12 四套件均值算术一致；Table 1 与 Table 2 精确吻合半整数部分得分及相应较低方差；Table 6 精确吻合整数计数与 `ddof=1` 二元 SE；`run_libero_eval.py` 自动适配 `_no_noops` 反归一化键 | — |

## 7. 可证伪核心主张与第三方独立复核规程

为确保本审计的全部结论均可由独立实验室直接验证或推翻，以下列出四项可证伪主张及对应的标准复核流程。

### 核心可证伪主张

1. **MuJoCo 版本因果归因主张**：在固定 NVIDIA A100 GPU、Python 3.10.13、PyTorch 2.2.0、`transformers==4.40.1`、`flash-attn==2.5.5`、`robosuite==1.4.1` 与官方权重 `openvla/openvla-7b-finetuned-libero-object` 的条件下，仅将 `mujoco` 从 `3.3.2`（或 `3.2.3`）切换至 `3.3.3` 及以上版本运行完整 500 回合评测，`LIBERO-Object` 成功率将下跌超过 10 个百分点。若严格控制单变量的 A/B 实测差值小于 3 个百分点，则该主张被证伪。
2. **Table 12 标准误算术与层级矛盾主张**：基于 Table 12 给出的四套件成功率与 `3 random seeds × 500 rollouts` 评测口径，无论按 N = 6,000 合并伯努利标准误（Diffusion Policy 0.577%、OpenVLA 0.547%）还是按四套件分层误差传播（Diffusion Policy 0.542%、OpenVLA 0.519%），均无法按常规四舍五入规则复现论文报告的 `0.7%` 与 `0.6%`。若作者公布 3 种子逐回合原始日志并证明有效样本数非 N = 6,000，或给出一个能够同时精确还原 Table 12 全部 15 个标准误（含 Octo Spatial `1.0%`、DP Average `0.7%` 与 OpenVLA Average `0.6%`）的统一确定性公式，则该主张被证伪。
3. **180° 旋转镜像耦合主张**：`libero_utils.py:get_libero_image` 通过 `[::-1, ::-1]` 对观测帧施加了上下与左右双轴翻转；若在不重新微调的前提下将其改为仅矫正上下颠倒的垂直翻转 `[::-1, :]`，官方 `openvla-7b-finetuned-libero-*` 权重成功率将显著崩塌。若源码实际仅执行单轴翻转，或替换为 `[::-1, :]` 后成功率变化小于 5 个百分点，则该主张被证伪。
4. **微调脚本梯度失稳主张**：使用官方未修改的 `vla-scripts/finetune.py`（无梯度裁剪）在 `libero_spatial_no_noops` 上运行默认 10k 步 LoRA 微调具有可复现的 loss 爆炸与模式崩塌风险，引入 `torch.nn.utils.clip_grad_norm_(..., max_norm=1.0)` 可显著提升收敛稳定性。若在相同数据顺序与硬件上跨多个随机种子运行原始脚本均未出现 loss 尖峰且稳定达到 80% 以上成功率，则该问题应降级为特定硬件/驱动组合问题而非通用代码缺陷。

### 第三方独立复核步骤

1. **仓库版本存证与基准环境搭建**：克隆 `https://github.com/openvla/openvla` 与 `https://github.com/Lifelong-Robot-Learning/LIBERO`，在两仓库根目录分别执行 `git rev-parse HEAD` 存档精确 commit SHA；严格按官方 `README.md` 配置 Python 3.10.13、PyTorch 2.2.0、`transformers==4.40.1`、`flash-attn==2.5.5` 与 `robosuite==1.4.1` 隔离环境。
2. **MuJoCo 单变量 A/B 实测**：在同一台 NVIDIA A100 节点上仅切换 `mujoco` 版本（依次安装 `mujoco==3.2.3`、`mujoco==3.3.2`、`mujoco==3.3.3` 与 `mujoco==3.4.0`），对每个版本执行相同评测命令 `python experiments/robot/libero/run_libero_eval.py --model_family openvla --pretrained_checkpoint openvla/openvla-7b-finetuned-libero-object --task_suite_name libero_object --center_crop True --seed 7`，保存完整日志与各版本首帧渲染图像对比亮度直方图；并在 `mujoco==3.4.0` 下额外检查 `libero_spatial` 第 5 号任务在 `env.reset()` 后黑碗的质心偏移与倾角。
3. **本地源码关键盲区逐行审计**：直接查阅本地 `experiments/robot/libero/run_libero_eval.py` 与 `experiments/robot/libero/libero_utils.py` 全文，重点核查三点：确认 `except Exception as e:` 捕获异常后的控制流是否仍将该回合正确计入 `total_episodes` 且记为失败（排除静默丢弃或隐性重试）；核实 `task_suite.get_task_init_states(task_id)` 的 50 个初始状态索引方式及 `--seed` 参数对推理与物理引擎的实际作用范围；验证 `get_libero_image` 切片确为 `[::-1, ::-1]` 并目视核对导出 rollout 视频的左右方位与语言指令是否镜像。
4. **跨种子方差与微调稳定性复核**：在固定 `mujoco==3.3.2`（或 `3.2.3`）环境下，使用 `seed ∈ {0, 7, 42}` 三个独立种子分别运行完整 500 回合，对比“扁平池化伯努利公式 $\sqrt{p(1-p)/1500}$

## 参考来源链接（Gemini Deep Research 自动检索）

1. [github.com openvla evaluation issue! · Issue #92 · simpler-env/SimplerEnv Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/92)
2. [github.com Poor performance of OpenVLA on Bridge · Issue #78 - GitHub Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/78)
3. [github.com OpenVLA: An open-source vision-language-action model for robotic Opens in a new window](https://github.com/openvla/openvla)
4. [arxiv.org OpenVLA: An Open-Source Vision-Language-Action Model - arXiv Opens in a new window](https://arxiv.org/abs/2406.09246)
5. [github.com Significantly Lower Success Rate on LIBERO-Object Benchmark #282 Opens in a new window](https://github.com/openvla/openvla/issues/282)
6. [github.com LoRA fine-tune on LIBERO-Spatial: 0% success, mode collapse Opens in a new window](https://github.com/openvla/openvla/issues/333)
7. [github.com openvla/experiments/robot/libero/regenerate_libero_dataset.py at Opens in a new window](https://github.com/openvla/openvla/blob/main/experiments/robot/libero/regenerate_libero_dataset.py)
8. [github.com Low success rate on Libero-object · Issue #335 - openvla - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/335)
9. [huggingface.co ZZR42/BadLIBERO · Datasets at Hugging Face Opens in a new window](https://huggingface.co/datasets/ZZR42/BadLIBERO)
10. [github.com mujoco>=3.4.0 silently breaks the initial-state premise of ... - GitHub Opens in a new window](https://github.com/huggingface/lerobot/issues/4390)
11. [github.com Codebase/Checkpoints for diffusoin policy on libero #162 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/162)
12. [github.com About OpenVLA-OFT performance on LIBERO task suites · Issue #218 Opens in a new window](https://github.com/openvla/openvla/issues/218)
13. [github.com Why Are LIBERO Images Rotated 180°? · Issue #295 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/295)
14. [github.com Method to normalize the image between -1 to 1. Is it mean-std norm Opens in a new window](https://github.com/octo-models/octo/issues/138)
15. [github.com Action space clarification · Issue #116 · octo-models/octo - GitHub Opens in a new window](https://github.com/octo-models/octo/issues/116)
16. [github.com scene_A has red-pink coordinates switched, scene_C has ... - GitHub Opens in a new window](https://github.com/mees/calvin/issues/41)
17. [ay-robots.com LIBERO, SimplerEnv and Robot Benchmarks Explained - AY-Robots Opens in a new window](https://www.ay-robots.com/blog/en/libero-simplerenv-and-robot-benchmarks-explained)
18. [arxiv.org OpenVLA: An Open-Source Vision-Language-Action Model - arXiv Opens in a new window](https://arxiv.org/html/2406.09246v2)
19. [github.com OpenVLA: An open-source vision-language-action model for robotic Opens in a new window](https://github.com/milarobotlearningcourse/openvla)
20. [arxiv.org OpenVLA: An Open-Source Vision-Language-Action Model - arXiv Opens in a new window](https://arxiv.org/html/2406.09246v3)
21. [arxiv.org OpenVLA: An Open-Source Vision-Language-Action Model - arXiv Opens in a new window](https://arxiv.org/html/2406.09246)
22. [roboticinference.com One API for every robot foundation model - Robotic Inference Opens in a new window](https://www.roboticinference.com/paper-results)
23. [github.com openvla/experiments/robot/libero/run_libero_eval.py at main - GitHub Opens in a new window](https://github.com/openvla/openvla/blob/main/experiments/robot/libero/run_libero_eval.py)
24. [blog.csdn.net 3090微调openvla微调复现踩坑（更新ing） 原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/qq_36497771/article/details/161624269)
25. [github.com LIBERO Environment · Issue #199 - openvla Opens in a new window](https://github.com/openvla/openvla/issues/199)
26. [huggingface.co Raw - Hugging Face Opens in a new window](https://huggingface.co/theayos/0331-srp-save-ovla/raw/5887afece36aab5be52cb2cbac339a1ea2737b05/openvla-mini-specdec/SpecVLA/openvla/experiments/robot/libero/libero_utils.py)
27. [juejin.cn 记录openVLA的LIBERO评估复现过程 - 稀土掘金 Opens in a new window](https://juejin.cn/post/7482949461565538315)
28. [blog.csdn.net LIBERO 基础及实战原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/weixin_42019995/article/details/163781635)
29. [blog.csdn.net OpenVLA项目中LIBERO依赖robosuite版本兼容性问题解析-CSDN博客 Opens in a new window](https://blog.csdn.net/gitblog_07323/article/details/148942470)
30. [huggingface.co openvla-oft/experiments/robot/libero/libero_requirements.txt Opens in a new window](https://huggingface.co/theayos/0331-srp-save-ovla/blob/1734fa1146da01eefca4d5f20243d84af78d46cb/openvla-oft/experiments/robot/libero/libero_requirements.txt)
31. [github.com LIBERO.md - tiiuae/openvla-oft-internal - GitHub Opens in a new window](https://github.com/tiiuae/openvla-oft-internal/blob/main/LIBERO.md)
32. [github.com In SimplerENV, select google robot or WidowX, unnorm_key Opens in a new window](https://github.com/openvla/openvla/issues/84)
33. [github.com (.to) is not supported for 4-bit bitsandbytes models · Issue #287 Opens in a new window](https://github.com/openvla/openvla/issues/287)
34. [arxiv.org Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Opens in a new window](https://arxiv.org/html/2502.19645v1)
35. [wikillm.com OpenVLA: An Open-Source Vision-Language-Action Model · wikillm Opens in a new window](https://wikillm.com/papers/2406.09246)
36. [huggingface.co Migrated from GitHub · introvoyz041/Openpi at 2692235 Opens in a new window](https://huggingface.co/datasets/introvoyz041/Openpi/commit/2692235c93ae7a68101b320f8d1cdecee3fe78ab)
37. [github.com owenk3/correct_vla · GitHub - GitHub Opens in a new window](https://github.com/owenk3/correct_vla)
38. [github.com profile autoregressive OpenVLA-7B bottlenecks on LIBERO and Opens in a new window](https://github.com/MINT-SJTU/RoboScope-Kit/issues/155)
39. [bifrost.ai How To Run LIBERO Evaluation And Reproduce Published Results Opens in a new window](https://www.bifrost.ai/blog/how-to-run-libero-evaluation/)
40. [github.com LaWAM/README.md at main - GitHub Opens in a new window](https://github.com/RLinf/LaWAM/blob/main/README.md)
41. [blog.csdn.net 介绍终身机器人学习的数据集LIBERO 原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/weixin_43935696/article/details/153038945)
42. [huggingface.co elan-latif/published-robot-success-rates · Datasets at Hugging Face Opens in a new window](https://huggingface.co/datasets/elan-latif/published-robot-success-rates)
43. [scribd.com 2406 09246v3-Page8 | PDF | Robot - Scribd Opens in a new window](https://www.scribd.com/document/1067030837/2406-09246v3-page8)
44. [github.com any4lerobot/libero2lerobot/README.md at main - GitHub Opens in a new window](https://github.com/Tavish9/any4lerobot/blob/main/libero2lerobot/README.md)
45. [github.com Filtering noop for LIBERO-90 · Issue #316 - openvla - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/316)
46. [roboticscenter.ai OpenVLA team: company profile, robot models and ranking Opens in a new window](https://www.roboticscenter.ai/institutions/models/openvla-team)
47. [github.com The details of fine-tuning Octo using LIBERO · Issue #215 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/215)
48. [github.com Cannot reproduce the results on LIBERO · Issue #281 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/281)
49. [huggingface.co Download ALOHA.md from iMihayo/simvla_condition - Hugging Face Opens in a new window](https://huggingface.co/iMihayo/simvla_condition/blob/e91a22ec7333ff67096065d128bdc936268c7fc5/ALOHA.md)
50. [github.com LIBERO evaluation issue #186 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/186)
51. [github.com LIBERO Reproducibility · Issue #223 - openvla - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/223)
52. [github.com Adequate unnorm_key · Issue #261 - openvla - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/261)
53. [github.com The performance in the LIBERO simulation is quite low #197 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/197)
54. [github.com How does it work on a novel image ? · Issue #17 · openvla ... - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/17)
55. [github.com Post-Training Quantization (FP8/NVFP4) on OpenVLA with LIBERO Opens in a new window](https://github.com/openvla/openvla/issues/324)
56. [github.com Support for NVIDIA RTX 50-series GPUs · Issue #131 - GitHub Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/131)
57. [arxiv.org An Information-Theoretic Bound for Vision-Language-Action Models Opens in a new window](https://arxiv.org/html/2605.25889v4)
58. [arxiv.org VLA-Cache: Efficient Vision-Language-Action Manipulation ... - arXiv Opens in a new window](https://arxiv.org/html/2502.02175v2)
59. [github.com verify openvla in robosuite · Issue #220 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/220)
60. [github.com memory leak · Issue #4 - GitHub Opens in a new window](https://github.com/openvla/openvla/issues/4)
61. [github.com Suggestion to add extern script imports to separate requirements file Opens in a new window](https://github.com/openvla/openvla/issues/5)
62. [github.com How do you load proprio when using dataset mix? · Issue #158 Opens in a new window](https://github.com/octo-models/octo/issues/158)
63. [github.com Matplotlib visualisation callback crashed during training: array Opens in a new window](https://github.com/octo-models/octo/issues/166)
64. [github.com No task inputs matching image_primary were found while I am doing Opens in a new window](https://github.com/octo-models/octo/issues/152)
65. [github.com Random behavior after fine tuning octo on new robot #29 - GitHub Opens in a new window](https://github.com/octo-models/octo/issues/29)
66. [github.com Installation and compilation issues · Issue #65 · octo-models/octo Opens in a new window](https://github.com/octo-models/octo/issues/65)
67. [github.com Help in understanding finetuning results · Issue #164 · octo-models Opens in a new window](https://github.com/octo-models/octo/issues/164)
68. [github.com Questions about hyperparameter settings for reproducing Octo #151 Opens in a new window](https://github.com/octo-models/octo/issues/151)
69. [github.com How much memory for finetuning #155 - octo-models/octo - GitHub Opens in a new window](https://github.com/octo-models/octo/issues/155)
70. [github.com 下载task_ABC_D数据集517G，解压缩只有15G，试了三次都是这样 Opens in a new window](https://github.com/mees/calvin/issues/116)
71. [github.com Robot disappears · Issue #234 · stepjam/RLBench - GitHub Opens in a new window](https://github.com/stepjam/RLBench/issues/234)
72. [github.com How to get Mask value of an object · Issue #266 · stepjam/RLBench Opens in a new window](https://github.com/stepjam/RLBench/issues/266)
73. [github.com VLA 数据工程指南：从采集到训练的完整链路 - GitHub Opens in a new window](https://github.com/sou350121/VLA-Handbook/blob/main/theory/foundation/vla_data_engineering_guide.md)
74. [arxiv.org FlowVLA: Visual Chain of Thought-based Motion Reasoning ... - arXiv Opens in a new window](https://arxiv.org/html/2508.18269v3)
75. [arxiv.org Progress-Aware Vision-Language-Action Models for Robust Robotic Opens in a new window](https://arxiv.org/html/2603.09292v1)
76. [openreview.net Energy-Based Action Heads Know When They Don't Know Opens in a new window](https://openreview.net/attachment?id=PF9lhBseXQ&name=pdf)
77. [corl25-genpriors.github.io VLA-OS: Structuring and Dissecting Planning Representations and Opens in a new window](https://corl25-genpriors.github.io/Papers/3_VLA_OS_Structuring_and_Disse.pdf)
78. [ijcai.org S²-VLA: State-Space Guided Vision-Language-Action Models for Opens in a new window](https://ijcai.org/proceedings/2026/695)
79. [aclanthology.org ProRet-VLA: Bridging Prospection and Retrospection for Long Opens in a new window](https://aclanthology.org/2026.findings-emnlp.620.pdf)
80. [researchgate.net ST4VLA: Spatially Guided Training for Vision-Language-Action Opens in a new window](https://www.researchgate.net/publication/400661387_ST4VLA_Spatially_Guided_Training_for_Vision-Language-Action_Models)
81. [arxiv.org Motion-Focused Latent Action Enables Cross-Embodiment VLA Opens in a new window](https://arxiv.org/html/2606.18955v1)
82. [github.com Bug when run maniskill3 branch · Issue #90 · simpler-env/SimplerEnv Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/90)
83. [github.com ErrorInitializationFailed on Headless A100 Server · Issue #114 Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/114)
84. [github.com Segmentation fault when evaluating in simpler_env · Issue #122 Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/122)
85. [github.com vk::PhysicalDevice::createDeviceUnique: ErrorExtensionNotPresent Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/68)
86. [github.com `Segmentation fault (core dumped)` error when calling `env.step Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/6)
87. [github.com About [svulkan2] [error] OptiX Error · Issue #64 · simpler-env ... - GitHub Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/64)
88. [github.com [svulkan2] [error] GLFW error: X11: Failed to open display #15 - GitHub Opens in a new window](https://github.com/simpler-env/SimplerEnv/issues/15)
89. [arxiv.org Continuous Reasoning for Vision-Language-Action - arXiv Opens in a new window](https://arxiv.org/html/2606.00229v1)
90. [openreview.net Static-Dynamic Disentanglement for Efficient Multi ... - OpenReview Opens in a new window](https://openreview.net/pdf/5bf9f3e3b77469c85e2934672ddb95e1fd1d9229.pdf)
91. [ijcai.org VGAS: Value-Guided Action-Chunk Selection for Few-Shot Vision Opens in a new window](https://ijcai.org/proceedings/2026/569)
92. [proceedings.iclr.cc VILLA-X: ENHANCING LATENT ACTION MODELING IN VISION Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/73471f46f69a13cede6cf2db3a6f438f-Paper-Conference.pdf)
93. [r2rl-workshop.github.io What Does It Take For A Generalist Robot Policy To Adapt From Opens in a new window](https://r2rl-workshop.github.io/assets/camera_ready_pdfs/6_What_Does_It_Take_for_a_Gene.pdf)
94. [blog.csdn.net OpenVLA-OFT+ 在真实世界ALOHA 机器人任务中的应用 - CSDN博客 Opens in a new window](https://blog.csdn.net/fuxiao___/article/details/153976627)
95. [github.com VLA^2: Empowering Vision-Language-Action Models with ... - GitHub Opens in a new window](https://github.com/zhangjiaxuan-Xuan/VLA-2)
96. [gitcode.com OpenVLA on 310P具身智能VLA大模型昇腾使用指南 - GitCode Opens in a new window](https://gitcode.com/qq_27348837/cann-recipes-embodied-ai/tree/master/manipulation/openvla/infer_with_om)
97. [gitee.com LIBERO.md · 追光少年/openvla-oft - Gitee.com Opens in a new window](https://gitee.com/yu_shaonian/openvla-oft/blob/main/LIBERO.md?skip_mobile=true)
98. [fantastic-ml.com Action Tokenization - FantasticML Opens in a new window](https://fantastic-ml.com/tasks/action-tokenization/)
99. [blog.csdn.net 【玩转VLA具身智能机械臂】（八）：OpenVLA——从视觉语言理解 Opens in a new window](https://blog.csdn.net/m0_73800387/article/details/168326542)
100. [huggingface.co theayos/0331-srp-save-ovla at main - Hugging Face Opens in a new window](https://huggingface.co/theayos/0331-srp-save-ovla/blame/main/openvla-oft/experiments/robot/aloha/robot_utils.py)
101. [arxiv.org GAE: Unleashing Physical Potential of VLM with Generalizable Opens in a new window](https://arxiv.org/html/2510.03896v2)
102. [arxiv.org Learning Robust Alignment from Critical Motion Segments - arXiv Opens in a new window](https://arxiv.org/html/2606.15587v2)
103. [scispace.com Perfect Demo Makes Poor Teacher: Learning Robust ... - SciSpace Opens in a new window](https://scispace.com/pdf/perfect-demo-makes-poor-teacher-learning-robust-alignment-yxtn5og3caic.pdf)
104. [openreview.net Learning Robust Alignment from Critical Motion Segments Opens in a new window](https://openreview.net/pdf/5350b652ebd2dd1498005f509a0cfd1a72d07869.pdf)
105. [proceedings.iclr.cc ROBOINTER:AHOLISTIC INTERMEDIATE REPRESEN- TATION Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/b81d83165e3145a2e7d33bb5e33ea913-Paper-Conference.pdf)
106. [arxiv.org From Explicit 3D Spatial Understanding to Robotic Manipulation Opens in a new window](https://arxiv.org/html/2612.11628v1)
107. [raw.githubusercontent.com Spatial Memory for Out-of-Vision Manipulation in Vision-Language Opens in a new window](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ay/li26ay.pdf)
108. [withplayground.ai Characterizing the Sim-to-Real Gap | Playground research Opens in a new window](https://www.withplayground.ai/research/sim-to-real-gap)
109. [preprints.org The Evaluation Bottleneck of Vision-Language-Action Models Opens in a new window](https://www.preprints.org/manuscript/202606.0425)
110. [pypi.org rlinf-liberopro · PyPI Opens in a new window](https://pypi.org/project/rlinf-liberopro/)
111. [github.com Zijian007/LIBERO-PRO: LIBERO-PRO is the official repository of the Opens in a new window](https://github.com/Zijian007/LIBERO-PRO)
112. [damodev.csdn.net 3090微调openvla微调复现踩坑（更新ing） - DAMO开发者矩阵 Opens in a new window](https://damodev.csdn.net/6a21182a662f9a54cb797573.html)
113. [huhohoo.com Reading OpenVLA — from an image and instruction to robot actions Opens in a new window](https://huhohoo.com/en/docs/embodied-ai/openvla-action-pipeline)
114. [openreview.net THEORETICAL ANALYSIS OF VLA LATENT INTER- FACE Opens in a new window](https://openreview.net/pdf?id=Prv7ZI5DpZ)
115. [researchgate.net Goal-oriented Backdoor Attack against Vision-Language-Action Opens in a new window](https://www.researchgate.net/publication/396457846_Goal-oriented_Backdoor_Attack_against_Vision-Language-Action_Models_via_Physical_Objects)
116. [simchowitzlabpublic.github.io Dispelling the Myths of Generative Robotic Control - GitHub Pages Opens in a new window](https://simchowitzlabpublic.github.io/much-ado-about-noising-project/static/pdf/much_ado_about_noising.pdf)
117. [proceedings.iclr.cc D2E: SCALING VISION-ACTION PRETRAINING ON DESKTOP Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/4cafca2c978ce63cafcea9f0484a93c0-Paper-Conference.pdf)
118. [arxiv.org MVP-LAM: Learning Action-Centric Latent Action via Cross ... - arXiv Opens in a new window](https://arxiv.org/html/2602.03668v3)
119. [allenai.org Molmo3: Unifying Visual Grounding and 3D Understanding in a Opens in a new window](https://allenai.org/papers/molmo3)
120. [research.nvidia.com VFlash: Fast, Accurate Visual Planning via Flash Primitive Decoding Opens in a new window](https://research.nvidia.com/labs/lpr/vflash/assets/paper/vflash.pdf?v=20261105-2)
121. [blog.csdn.net VLA 论文精读（一）OpenVLA: An Open-Source Vision ... - CSDN博客 Opens in a new window](https://blog.csdn.net/nenchoumi3119/article/details/146477032)
122. [escholarship.org General Robot Manipulation with Multi-Modal Vision ... - UC Berkeley Opens in a new window](https://escholarship.org/content/qt1nn2p5gb/qt1nn2p5gb.pdf?v=lg)
123. [ijcai.org AC2-VLA: Action-Context-Aware Adaptive Computation in Vision Opens in a new window](https://ijcai.org/proceedings/2026/228)
124. [x-humanoid.csdn.net 3090微调openvla微调复现踩坑（更新ing）_机器学习 - 天工造物局 Opens in a new window](https://x-humanoid.csdn.net/6a9ea6501a35784c841caadd.html)
125. [ay-robots.com Automatic Success Detection for Robot Policy Rollouts | AY-Robots Opens in a new window](https://www.ay-robots.com/blog/en/automatic-success-detection-for-rollouts)
126. [github.com tc-huang/lerobot-policy-openvla-oft - GitHub Opens in a new window](https://github.com/tc-huang/lerobot-policy-openvla-oft)
127. [tencentcloud.csdn.net OpenVLA推理以及问题解决 - 腾讯云开发者社区 Opens in a new window](https://tencentcloud.csdn.net/69ea78100a2f6a37c5a45c68.html)
128. [github.com openvla-decide-then-explain - ocean-luna - GitHub Opens in a new window](https://github.com/ocean-luna/openvla-decide-then-explain)
129. [arxiv.org Computer Science Jun 2024 - arXiv Opens in a new window](https://www.arxiv.org/list/cs/2024-06?skip=3925&show=2000)
130. [arxiv.org Computer Science Jun 2024 - arXiv Opens in a new window](https://www.arxiv.org/list/cs/2024-06?skip=4275&show=2000)
131. [researchgate.net (PDF) Algorithm-Architecture Co-Design for Efficient VLA Inference Opens in a new window](https://www.researchgate.net/publication/412349304_Algorithm-Architecture_Co-Design_for_Efficient_VLA_Inference_via_Speculative_Inference_and_Verification)
132. [researchgate.net A Vision-Language-Action-Physics Framework for Food Cutting via Opens in a new window](https://www.researchgate.net/publication/399707093_CulinaryCut-VLAP_A_Vision-Language-Action-Physics_Framework_for_Food_Cutting_via_a_Force-Aware_Material_Point_Method)
133. [researchgate.net Equivariant Object Representations in Vision Foundation Models via Opens in a new window](https://www.researchgate.net/publication/419736311_One_Object_Many_Forms_Equivariant_Object_Representations_in_Vision_Foundation_Models_via_Post-Training/download)
134. [scribd.com 3837083 | PDF | Artificial Intelligence - Scribd Opens in a new window](https://www.scribd.com/document/1071019533/3837083)
135. [researchgate.net (PDF) Evaluating Uncertainty and Quality of Visual Language Action Opens in a new window](https://www.researchgate.net/publication/393965006_Evaluating_Uncertainty_and_Quality_of_Visual_Language_Action-enabled_Robots)
136. [yuhuang-63908.medium.com What Data Imperative for Action Learning in Embodied AI? (2) Opens in a new window](https://yuhuang-63908.medium.com/what-data-imperative-for-action-learning-in-embodied-ai-2-882c4ade2e7d)
137. [blog.csdn.net OpenVLA在LIBERO评估复现的7大隐性陷阱与工程化落地指南原创 Opens in a new window](https://blog.csdn.net/weixin_29044157/article/details/162951802)
138. [blog.csdn.net OpenVLA学习记录（论文解读与复现微调） - CSDN博客 Opens in a new window](https://blog.csdn.net/2303_77547168/article/details/156364335)
139. [blog.csdn.net RTX 5090复现Openvla，部署，推理，微调、评估和结果分析全流程 Opens in a new window](https://blog.csdn.net/ccccc121212wtf/article/details/164843753)
140. [blog.csdn.net 如何解决OpenVLA项目LIBERO评估中的浮点异常问题：完整指南 Opens in a new window](https://blog.csdn.net/gitblog_07068/article/details/148942441)
141. [damodev.csdn.net OpenVLA学习记录（论文解读与复现微调） - DAMO开发者矩阵 Opens in a new window](https://damodev.csdn.net/6991e6be0a2f6a37c591eda8.html)
142. [damodev.csdn.net RTX 5090复现Openvla，部署，推理，微调 - DAMO开发者矩阵 Opens in a new window](https://damodev.csdn.net/6ab4ff5405257b085712e01e.html)
143. [typingmind.com Fine Tuning Openvla Oft by Orchestra-Research - TypingMind Opens in a new window](https://www.typingmind.com/skills/orchestra-research-fine-tuning-openvla-oft)
144. [github.com GitHub - zjw4321/gated-vla-cache: [IROS 2026] Code for 'Neural Opens in a new window](https://github.com/zjw4321/gated-vla-cache)
145. [personal.ntu.edu.sg ISF-VLA: An implicit 3D Vision-Language-Action Model Capitalizing Opens in a new window](https://personal.ntu.edu.sg/boan/papers/IROS2026_ISF-VLA.pdf)
146. [arxiv.org A Vision-Language-Action Model for Affordable Robotic Manipulation Opens in a new window](https://arxiv.org/html/2511.05397v1)
147. [arxiv.org Vision Action Transformer by Unlocking Full Representation of ViT Opens in a new window](https://arxiv.org/pdf/2512.06013)
148. [arxiv.org Temporally Centered SIGReg Improves Multi-Task LeWorldModel Opens in a new window](https://arxiv.org/html/2607.26924v2)
149. [openreview.net FiberTune: Preserving Action-Fiber Visual Residuals in Vision Opens in a new window](https://openreview.net/pdf?id=yNHgrgATuY)
150. [raw.githubusercontent.com Bringing Discrete Diffusion to Action Decoding in Vision-Language Opens in a new window](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liang26l/liang26l.pdf)
151. [misaka0502.github.io W2A: Distilling World Priors into Action Models for Real-Time Robot Opens in a new window](https://misaka0502.github.io/W2A/)
152. [huggingface.co openvla-mini-specdec/SpecVLA/openvla/experiments/robot/libero Opens in a new window](https://huggingface.co/theayos/0331-srp-save-ovla/blob/5887afece36aab5be52cb2cbac339a1ea2737b05/openvla-mini-specdec/SpecVLA/openvla/experiments/robot/libero/libero_utils.py)
153. [github.com openvla/README.md at main - GitHub Opens in a new window](https://github.com/openvla/openvla/blob/main/README.md)
154. [jszn.csdn.net VLA 论文精读（一）OpenVLA - 全球具身智能开发者社区 Opens in a new window](https://jszn.csdn.net/6a053f4e0a2f6a37c5aa0bb7.html)
155. [openreview.net DFA-VLA: DYNAMIC - OpenReview Opens in a new window](https://openreview.net/pdf?id=cjRWaQHwXG)
156. [preprints.org Vision-Language-Action (VLA) Models for Unmanned Aerial Opens in a new window](https://www.preprints.org/frontend/manuscript/98c9348cbfea97adab7315fa37d3b9ca/download_pub)
157. [blog.csdn.net OpenVLA：开源视觉-语言-动作模型（CoRL 2024 全文中文翻译与 Opens in a new window](https://blog.csdn.net/qq_33673253/article/details/162978938)
158. [researchgate.net ReFineVLA: Multimodal Reasoning-Aware ... - ResearchGate Opens in a new window](https://www.researchgate.net/publication/404022227_ReFineVLA_Multimodal_Reasoning-Aware_Generalist_Robotic_Policies_via_Teacher-Guided_Fine-Tuning/fulltext/69e7082cceb1c90114ebb5f5/ReFineVLA-Multimodal-Reasoning-Aware-Generalist-Robotic-Policies-via-Teacher-Guided-Fine-Tuning.pdf?origin=scientificContributions)
159. [media.eventhosts.cc Online Correction via Event-Triggered World Models for Robust VLA Opens in a new window](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/5018.pdf)
160. [epoch.ai notable AI models - Epoch AI Opens in a new window](https://epoch.ai/data/notable_ai_models.csv)
161. [papers.nips.cc Video Generators Can Be Generalizable Robot Manipulators - NIPS Opens in a new window](https://papers.nips.cc/paper_files/paper/2025/file/89a3b655a8b68ae1c76b768152c9c19d-Paper-Conference.pdf)
162. [yhscode.com Running OpenVLA Evaluation (LIBERO) on AMD Servers | Yuhang Opens in a new window](https://yhscode.com/blog/2025/amd_openvla/)
163. [github.com ModuleNotFoundError: No module named 'libero' with libero installed Opens in a new window](https://github.com/moojink/openvla-oft/issues/78)
164. [github.com [Question] SmolVLA LIBERO / MetaWorld evaluation #1316 - GitHub Opens in a new window](https://github.com/huggingface/lerobot/issues/1316)
165. [roboverse.wiki LIBERO + LIBERO-plus → RoboVerse 1:1 integration Opens in a new window](https://roboverse.wiki/dataset_benchmark/integrations/libero)
166. [docs.konnex.world OpenVLA | Konnex Docs Opens in a new window](https://docs.konnex.world/supported-ai-models/openvla)
167. [blog.csdn.net LIBERO 完整文档集索引原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/ai_moe/article/details/153775330)
168. [blog.csdn.net 【OpenVLA复现】在LIBERO环境中复现OpenVLA 原创 - CSDN博客 Opens in a new window](https://blog.csdn.net/Ever_____/article/details/162225379)
169. [researchgate.net DataMIL: Selecting Data for Robot Imitation Learning with Datamodels Opens in a new window](https://www.researchgate.net/publication/391741920_DataMIL_Selecting_Data_for_Robot_Imitation_Learning_with_Datamodels)
170. [roboticsproceedings.org SpatialVLA: Exploring Spatial Representations - Robotics Opens in a new window](https://www.roboticsproceedings.org/rss21/p011.pdf)
171. [scispace.com Video-Language Reasoning as the Sole Reward for On ... - SciSpace Opens in a new window](https://scispace.com/pdf/sole-r1-video-language-reasoning-as-the-sole-reward-for-on-2n3xppk31yyp.pdf)
172. [proceedings.iclr.cc DISPELLING THE MYTHS OF GENERATIVE ROBOTIC CONTROL Opens in a new window](https://proceedings.iclr.cc/paper_files/paper/2026/file/9299ca9ed58731945e934adb5b71728c-Paper-Conference.pdf)
173. [openreview.net CIALLO: LEARNING SHARED INTENT REPRESENTA- - OpenReview Opens in a new window](https://openreview.net/pdf/68a87089bb172e80e2f55520b3b4c00933613700.pdf)
174. [mdpi.com SIRModel: Learning Spatial Intermediate Representation to ... - MDPI Opens in a new window](https://www.mdpi.com/2673-2688/7/9/334)
