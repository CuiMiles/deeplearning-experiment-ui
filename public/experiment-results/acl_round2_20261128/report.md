# ACL Round 2 · 评测结果

[实验设置](README.md) · [机器可读汇总](summary.json)

主实验最终统计：已生成。
B2 和整句折扣的最终配对统计：已生成。

| 对照组 | 100 步训练 | 已核对完整评测集 | 整组评测 |
|---|---|---|---|
| `soccer_gmr` | 完成 | 6/6 | 完成 |
| `span_25` | 完成 | 3/3 | 完成 |
| `span_protect_25` | 完成 | 3/3 | 完成 |
| `span_30` | 完成 | 3/3 | 完成 |
| `span_protect_30` | 完成 | 3/3 | 完成 |
| `span_50` | 完成 | 3/3 | 完成 |
| `span_protect_50` | 完成 | 3/3 | 完成 |
| `omtg_temporal` | 完成 | 6/6 | 完成 |
| `scalar_discount` | 完成 | 6/6 | 完成 |
| `scalar_discount_30` | 完成 | 3/3 | 完成 |

## 已完成评测集的分数

仅列出覆盖该评测集全部题目，且输入与像素哈希均与 Round 1 一致的结果。完整配对区间由最终报告提供。

| 对照组 | 评测集 | 题数 | tF1@0.5 | EtF1 | 后续事件召回 (%) |
|---|---|---:|---:|---:|---:|
| `span` (0%) | omtg | 320 | 57.09 | 24.55 | 53.76 |
| `span_protect` (0%) | omtg | 320 | 57.97 | 27.41 | 55.82 |
| `soccer_gmr` | internal_dev | 72 | 70.10 | 59.05 | 66.22 |
| `soccer_gmr` | dev24 | 48 | 72.92 | 30.67 | 55.21 |
| `soccer_gmr` | omtg | 320 | 58.22 | 27.17 | 56.80 |
| `soccer_gmr` | holdout_multi | 301 | 72.62 | 46.86 | 66.54 |
| `soccer_gmr` | charades | 500 | 63.13 | 58.80 | — |
| `soccer_gmr` | activitynet | 500 | 65.52 | 58.67 | — |
| `span_25` | internal_dev | 72 | 69.53 | 55.11 | 63.99 |
| `span_25` | dev24 | 48 | 67.85 | 19.79 | 44.79 |
| `span_25` | omtg | 320 | 57.28 | 25.39 | 53.91 |
| `span_protect_25` | internal_dev | 72 | 70.52 | 58.97 | 66.91 |
| `span_protect_25` | dev24 | 48 | 69.65 | 25.69 | 48.96 |
| `span_protect_25` | omtg | 320 | 57.55 | 25.55 | 54.57 |
| `span_30` | internal_dev | 72 | 68.21 | 52.47 | 61.74 |
| `span_30` | dev24 | 48 | 67.43 | 18.06 | 42.71 |
| `span_30` | omtg | 320 | 56.97 | 25.10 | 52.68 |
| `span_protect_30` | internal_dev | 72 | 70.42 | 59.67 | 67.60 |
| `span_protect_30` | dev24 | 48 | 69.86 | 22.57 | 46.88 |
| `span_protect_30` | omtg | 320 | 57.19 | 25.04 | 53.75 |
| `span_50` | internal_dev | 72 | 67.94 | 51.31 | 59.90 |
| `span_50` | dev24 | 48 | 65.90 | 19.10 | 41.67 |
| `span_50` | omtg | 320 | 56.68 | 24.69 | 51.72 |
| `span_protect_50` | internal_dev | 72 | 69.25 | 54.71 | 63.37 |
| `span_protect_50` | dev24 | 48 | 68.12 | 19.79 | 42.71 |
| `span_protect_50` | omtg | 320 | 57.47 | 25.41 | 53.42 |
| `omtg_temporal` | internal_dev | 72 | 68.04 | 57.15 | 61.28 |
| `omtg_temporal` | dev24 | 48 | 70.00 | 28.24 | 56.25 |
| `omtg_temporal` | omtg | 320 | 56.10 | 25.97 | 55.29 |
| `omtg_temporal` | holdout_multi | 301 | 69.67 | 44.06 | 61.40 |
| `omtg_temporal` | charades | 500 | 61.40 | 57.73 | — |
| `omtg_temporal` | activitynet | 500 | 65.02 | 59.20 | — |
| `scalar_discount` | internal_dev | 72 | 68.23 | 57.87 | 63.44 |
| `scalar_discount` | dev24 | 48 | 67.71 | 18.40 | 44.79 |
| `scalar_discount` | omtg | 320 | 57.91 | 25.75 | 56.21 |
| `scalar_discount` | holdout_multi | 301 | 71.14 | 43.93 | 62.56 |
| `scalar_discount` | charades | 500 | 63.00 | 58.73 | — |
| `scalar_discount` | activitynet | 500 | 64.31 | 57.80 | — |
| `scalar_discount_30` | internal_dev | 72 | 67.16 | 53.36 | 61.01 |
| `scalar_discount_30` | dev24 | 48 | 68.12 | 20.14 | 44.79 |
| `scalar_discount_30` | omtg | 320 | 57.25 | 24.08 | 53.76 |

## 附件

- [B2 边界用例与整句奖励一致性核验](reward_preflight.json)
- [OMTG 删标曲线及区间](omtg_curve.csv)
- [删标效应的配对分析](paired_effects.csv)
- [B1 奖励移植对照](b1_comparison.csv)
- [误报、误拒答与单段评测](guardrails.csv)
- [训练采样中隐藏末段的命中统计](hidden_training_events.csv)
- [B2 与整句折扣配对分析](paired_comparisons.csv)
