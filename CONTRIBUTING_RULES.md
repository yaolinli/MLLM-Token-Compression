# Paper Table 维护规范

## 收录原则
- 所有候选论文须与 MLLM token compression 或列表已有的相关研究范围相符，并先核对是否已收录；同一工作的不同版本不重复新增。
- **直接收录通道：满足以下任一条件即可收录**，仍须核实论文元数据、日期、标签及链接：
  - 已有公开可访问的官方方法实现。只有 README、图片、项目页面或 coming-soon 声明的占位仓库不算开源实现；不要求复现全部实验后才收录。
  - 已有明确、公开可核实的顶级会议或期刊录用／发表信息。未开源不影响收录；投稿、在审、采用会议模板不等于录用。会议或期刊是否符合此通道不明确时，转入内容审核，不能把所有同行评审录用都视为自动收录依据。
- **其余论文必须先完成内容审核，再决定是否加入主表**。未完成审核或证据不足时，留在候选记录中，不因月份空缺、团队名气或摘要中的最高加速数字直接收录。

### 内容审核要求
- 阅读方法、主要实验及关键消融，不能只看标题和摘要。
- 对照最接近的已有工作，明确新增贡献及实质差异。仅更名、重复已有 idea、轻微组合或改动且没有充分新增证据的工作，不予收录；有价值的分析、负面结果或评测贡献也可作为收录依据。
- 检查实验是否支持核心结论，包括基线版本与强度、模型和数据覆盖、预算与训练条件是否公平，以及关键模块是否有消融支持。
- 区分 token/FLOPs 减少、prefill 加速与端到端加速，检查是否计入选择器、额外编码、小模型和重答等成本；不能把改变输入量或比较条件带来的收益全部归因于压缩方法。
- 检查方法与实现说明是否足够清楚、结果是否自洽。缺少关键证据、存在未解释的重大矛盾或整体质量不足的论文，不加入主表。
- 在候选审核记录中保留：最接近的工作、具体新增贡献、主要证据与局限、收录／暂缓／不收录结论及理由。暂缓项在出现新证据后可重新审核。

## 日期规则
- **日期以 arXiv 第一个版本（v1）的提交时间为准**
- 有些论文会发多个版本（v1, v2, ...），不要用最新版本的时间
- 格式：`YYYY/MM`

## Tag 规则

### 会议/来源 Badge
- 已发表：`[![PDF](https://img.shields.io/badge/会议名-年份-blue)]()`（如 CVPR-2026, NeurIPS-2025）
- 仅 arXiv：`[![arXiv](https://img.shields.io/badge/arXiv-年份-red)]()`
- ⚠️ **标注会议必须反复确认！** 很多论文只是用了会议模板（如 ICML 模板），不代表被接收。只有明确公开录用信息的才能标会议 badge，否则一律标 arXiv。不要给别人"手动中稿"

### Modality (purple)
- Image / Video / Audio
- 涉及音频 token 压缩或音视频联合压缩的论文，必须添加 `Audio` badge，不能仅以 Video 或 omni 代替。
- Modality & Position 列以 badge 为主；通用 image/video/omni understanding 不添加额外文字。
- 特殊场景可简短标注 `GUI screenshots`、`Multi-view 3D` 等，不在此列解释方法、训练方式或实现细节。

### Compression Position (cyan)
- Vision_Encoder / Projector / LLM / ViT

### Text Query (brightgreen)
- TQ-Yes / TQ-No（压缩是否由文本引导）
- 压缩适配框架支持多个不同压缩器、无法统一判断是否文本引导时，省略 TQ badge，避免把训练使用文本误标为文本引导剪枝。

### Compression Method (lightgrey)
- Merge / Pruning / Cross_Attention

### Usage Mode (yellow)
- **Retrain 和 Plug_In 只选一个**，不要两个都标
- Retrain：需要训练/微调才能使用
- Plug_In：训练无关，即插即用

### Speed Stage (orange) — 一般不标
- Speed_Train / Speed_Infer
- 除非论文特别强调加速某个阶段，否则不加这个 tag

### Compression Ratio (pink)
- Fix / Dynamic

### Train_Infer (yellowgreen) — 一般不标
- Train / Infer
- 除非论文特别区分训练/推理场景，否则不加这个 tag

## 排序
- **以 arXiv 第一版（v1）发布日期降序排列**，越新的越靠上
- arXiv ID 格式：`YYMM.NNNNN`，前四位 YYMM 代表年月
- **先按年月降序**：2603（2026年3月）> 2602（2026年2月）> 2510（2025年10月）
- **同一年月内**再按后面的序号降序：2602.23235 > 2602.18846 > 2602.04804
- ⚠️ 不是纯字符串排序！2603.01143 比 2602.23235 新，因为 3月 > 2月

## 其他
- Title & Authors 列保留论文标题和作者，不添加 `Team: ...` 团队信息，保持现有列表格式。
- GitHub Stars badge 用 `[![Star](https://img.shields.io/github/stars/org/repo.svg?style=social&label=Star)]()`
- GitHub 链接与 Stars badge 仅用于已有实际方法实现的官方仓库；只有 README、图片、项目页面或 coming-soon 声明的占位仓库，按未开源处理，不展示 GitHub 链接或 Stars badge，Links 列填 `-`。
- 没有 GitHub 的论文 Links 列填 `-`
- 没有详细 tag 的论文 Tags 列填 `-`
