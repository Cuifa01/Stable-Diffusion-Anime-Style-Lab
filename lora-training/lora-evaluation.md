# Myonstyle v1｜对比评估

使用 NeoForge、WAI-Illustrious v15，对比训练的 **225 / 450 / 675 / 900 / 1125 Steps** 五个 LoRA。每个场景固定其余 Prompt、Seed、采样器、Hires.fix 和 ADetailer；只改变风格模块及测试权重。

- **Baseline：** 原画师串 + nyalia。
- **0：** 移除画师串及 nyalia，不加载 Myonstyle LoRA。
- **LoRA：** 完全替换原画师串及 nyalia，使用 `myonstyle` + 对应模型与权重。

原有 `shiny skin`、`blush` 等内容标签和完整 Negative Prompt 保留。Negative Prompt 中 EasyNegative LoRA 标签存在，但是否实际激活尚未核实。

## 标准 LoRA 训练效果检测排版（后续所有版本强制遵守）

**适用范围：** 所有 Myonstyle LoRA 训练完成后的出图评估，包括不同训练轮次、Rank、Caption、Learning Rate 等实验。以下为**当前及后续测试的统一规范**；本页下方早期 v1 实验权重属于历史记录，不要求回填或重排。

- **横轴（固定六列，顺序不可更改）：** `Zero` → `0.3` → `0.6` → `0.8` → `1.0` → `Original Reference`。不得为了减少出图量擅自删除任意一列，也不得改成以角色或 Steps 为列的排版。
- **纵轴（可变）：** 每一行对应一个**LoRA 训练 Checkpoint 的 Steps**，依当前测试选定的步数升序排列。测试可以选择 3、5 或其他数量的 Checkpoint；这里的 Steps **不是 NeoForge 采样步数**。
- **每个角色一张完整 Contact Sheet**，不能将多个角色合并成“每行一个角色”的替代版式。每行都展示固定的六列，图片保持比例，不拉伸或任意裁切。
- **Zero：** 无 Myonstyle LoRA，也不使用原始画师串和 `nyalia`；只用相同底模及对应的场景内容 Prompt。
- **0.3 / 0.6 / 0.8 / 1.0：** 使用该行对应的 Myonstyle Checkpoint，保留触发词 `myonstyle`，移除原画师串与 `nyalia`；列名即 LoRA 强度。
- **Original Reference：** 使用原画师串 + `nyalia`，不加载 Myonstyle LoRA。这是参考风格生成基准，**不是所选训练图的原始 PNG**。
- **控制变量：** 对同一角色／场景，固定 Seed、除风格模块外的 Prompt 内容、Negative Prompt、底模、Sampler、Scheduler、CFG、尺寸、Hires.fix、ADetailer 等推理参数；仅按列切换风格条件，按行切换训练 Checkpoint。不同角色可各自固定独立 Seed 和场景。
- **减少重复生成：** Zero 和 Original Reference 与训练 Checkpoint 无关，每个角色各生成一次即可，在各 Steps 行重复引用；其余每个 Checkpoint 分别生成四种 LoRA 权重图。
- **交付与验证：** 保留单张 PNG、对应 Prompt/Seed/模型/权重/Checkpoint 元数据和按统一版式制作的 Contact Sheet；只自动校验技术正确性，画风质量由人工评价。

例如仅测试 1500、2000、2500 Steps 时，应使用 **3 行 × 6 列**（下表的“图片”代表相应位置的图片）：

| LoRA Checkpoint Steps ↓ / 权重 → | Zero | 0.3 | 0.6 | 0.8 | 1.0 | Original Reference |
| --- | --- | --- | --- | --- | --- | --- |
| 1500 | 图片 | 图片 | 图片 | 图片 | 图片 | 图片 |
| 2000 | 图片 | 图片 | 图片 | 图片 | 图片 | 图片 |
| 2500 | 图片 | 图片 | 图片 | 图片 | 图片 | 图片 |

以上为默认且必须执行的训练 LoRA 检测格式；**未来只更换纵轴所选 Steps，不更换横轴**，除非用户明确要求修改这项规范。

## 第一轮：五个参考场景

Youmu / Reimu / Sakuya / Marisa / Sanae；对比 **Baseline / 0.7 / 0.8 / 0.9 / 1.0**。

**初步人工观察：** 萌系脸型、大眼睛及反光较明显，但部分头发、服装褶皱和阴影细节不足。高权重组之间的差异较小。这不能证明任何具体训练参数存在问题。

## 调整后的实验

权重范围调整为 **Baseline / 0 / 0.3 / 0.6 / 0.8 / 1.0**，以观察从无 LoRA 到较强 LoRA 的变化。

增加 **Yuuka（Blue Archive）、Gawr Gura（Hololive）、Hoshino（Blue Archive）** 三个训练角色名单之外的场景，检查同类动漫人物的跨角色风格迁移。是否未出现在实际训练样本中，以本地 Caption 核对为准。

## 第一轮训练结果与发现

![Gura 五个训练阶段和不同 LoRA 权重的对比](figures/myonstyle-v1/evaluation/gura-overview.webp)

这张图展示了 Gura 在五个训练阶段、不同 LoRA 权重下的生成效果。

从目前的结果来看，我的 LoRA 确实学到了一些画风特征，比如可爱的脸型、大眼睛和眼部反光。但和原始画师串相比，我觉得还原程度还不够。

我想保留的画风不只是人物可爱，还包括比较柔和、不那么硬朗的轮廓线，以及前发、后发之间明显的层次和阴影变化。目前模型在这些细节上的表现还不够理想。

我怀疑这和训练集有关。现有的 45 张图片大多是 Portrait，复杂构图、背景和不同光照的覆盖有限，可能让 LoRA 更容易学到面部特征，而没有充分学到其他画风细节。

所以我准备先调整训练集，再考虑第二轮训练，暂时不直接修改 Rank 或增加训练步数。

Codex 仅通过代码生成图片、校验参数及拼版；**画风评价由本人肉眼完成**。全部原始生成图与记录保存在本地；本页展示 Gura 对比图。
