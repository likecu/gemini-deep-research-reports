# Gemini Deep Research — AI & Embodied AI Benchmark Audit Reports

本仓库收录了 **2026-12-29** 通过 Gemini Deep Research 并行生成的 3 份 AI / 具身智能基准论文独立调研报告。选题依据 [`stlin256/paper-broadside`](https://github.com/stlin256/paper-broadside/blob/main/AGENTS.md) 规范，排除了已登记及未合并 PR 覆盖的论文，聚焦公开可核查的评测协议、代码实现一致性、计分器缺陷与数据泄漏线索。

> [!NOTE]
> **AI 生成与核查边界声明**
> 以下报告均由 Gemini Deep Research 自动检索并撰写，仅经过格式整理与脱敏导出，**尚未由独立人工逐行复核全部外部链接与代码行号**；若计划据此向 `paper-broadside` 提交正式案件 PR，需按其 `CONTRIBUTING.md` 规范逐项本地独立复算并验证原始源码与数据快照。

## 报告清单

| 序号 | 审计对象 | 核心发现摘要 | 报告文件 | Gemini 会话链接 |
| :---: | --- | --- | --- | --- |
| 1 | **OpenVLA** (`arXiv:2406.09246v2/v3`, SimplerEnv 对照) | LIBERO `libero_requirements.txt` 未锁定 `mujoco` 版本致 `LIBERO-Object` 成功率在 `mujoco>=3.3.3/3.4` 下大幅下滑；附录 Table 12 声称 3 种子评测但标准误紧贴 1,500 样本池化伯努利公式；`regenerate_libero_dataset.py` 清洗重渲染与无控基线混列；`finetune.py` 缺梯度裁剪及 WidowX 仿真/真机断层 | [01-openvla-arXiv-2406.09246.md](reports/01-openvla-arXiv-2406.09246.md) | [Session 1](https://gemini.google.com/app/81c7ec8ee8ad994f) |
| 2 | **MathVista** (`arXiv:2310.02255v3`, ICLR 2024 Oral) | 官方 `get_most_similar()` 最近邻编辑距离回退在空值/畸形提取时确定性偏置向首选项或 `"No"`（`--ignore_empty_extractions` 长期未默认启用）；Table 2 Zero-shot 行技能分母口径与其余行不一致及 Human 行加权偏差；非视觉捷径复核 | [02-mathvista-arXiv-2310.02255.md](reports/02-mathvista-arXiv-2310.02255.md) | [Session 2](https://gemini.google.com/app/4208be5a5b87a1e3) |
| 3 | **τ-bench** (`arXiv:2406.12045v1`, ICLR 2025) | 官方仓库 `few_shot_data/` 与测试集高度重合（非原论文 Table 2 零样本设定，但污染下游 few-shot 评测）；`calculate_reward` 复用 `self.step()` 与单边字符串/数值校验缺陷；`run.py` 捕获超时异常静默记为 0 分对 `pass^k` 的放大效应；航空/零售标注缺陷统计与后续 `τ²-bench` / `τ³-bench` 修复追踪 | [03-tau-bench-arXiv-2406.12045.md](reports/03-tau-bench-arXiv-2406.12045.md) | [Session 3](https://gemini.google.com/app/2ade666271c1af2f) |

## 目录结构

```text
.
├── README.md
└── reports/
    ├── 01-openvla-arXiv-2406.09246.md
    ├── 02-mathvista-arXiv-2310.02255.md
    └── 03-tau-bench-arXiv-2406.12045.md
```
