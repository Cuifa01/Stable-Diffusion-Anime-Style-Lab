# LoRA 训练

这里记录 **Myon_style** 个人画风 LoRA 的训练进度与实际生成对比，重点展示效果，训练参数和问题记录另见对应文档。

## 当前进度

- **Myonstyle_v1**：2026-11-05 使用 Ostris AI Toolkit 完成首次正式训练（**1125 / 1125 Steps**）。
- **训练数据**：45 张图片与 45 份 Caption；保存了 225、450、675、900、1125 Steps 五个阶段的权重。
- **效果评估**：正在比较不同 Checkpoint 和 LoRA 权重；尚未选定最终发布版本。

## Myonstyle_v1 · Gura 效果对比

![Gura：不同训练阶段与 LoRA 权重的生成对比](figures/myonstyle-v1/evaluation/gura-overview.webp)

上图展示 **Gawr Gura** 在不同训练阶段、不同 LoRA 权重下的对照结果。初步观察认为，LoRA 学到了一部分萌系脸型、大眼睛与眼部高光，但与原画师串 + nyalia 的目标画风仍有差距，尤其是柔和轮廓线、头发前后层次和阴影细节。以上是个人视觉判断，**不是已量化验证的画风分数**。

后续优先检查并改善训练数据的构图与光照覆盖，再决定是否进行下一轮训练。

## Myonstyle v1.2｜数据集准备（2026-11-14）

六批共生成 309 张候选，人工保留 130 张；已划分为 **100 张训练、20 张评估、10 张备用**，训练集包含全部 48 张简单背景。详见 [v1.2 训练图片筛选记录](v1.2/dataset-selection-log.md)。

> **版本编号统一（2026-12-01）**：原 `Myonstyle v2` 已统一编号为 **`Myonstyle_v1.2`**（Rank 32 / Alpha 16），原 `Myonstyle_v2_expA_rank64_alpha32` 已统一编号为 **`Myonstyle_v1.3`**（Rank 64 / Alpha 32，共用 `v1.2` 训练集）；两者均已完成本地训练，详细训练曲线与对比评估待后续补充上传。

## 详细记录

- [训练配置、Checkpoint 与曲线](lora-training.md)
- [生成测试与画风评估](lora-evaluation.md)
- [数据集说明](lora-dataset.md)
- [实验问题及调整记录](lora-development-log.md)

训练素材、完整输出和 LoRA 权重保存在本地，当前不在 GitHub 发布。
