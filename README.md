# AI Thinking Assessment

**AI 思维与驾驭能力评估**　·　[English](README.en.md)　·　[完整示例](examples/worked-example.md)　·　[评分细则](skills/ai-thinking-assessment/references/rubric.md)　·　[CC BY-NC 4.0](LICENSE)

一个由用户主动启动的 Codex 技能。选一段真实协作经历，看看自己怎样定义问题、验证猜想、审查 AI，以及最值得改变的一个动作。

> AI 说“来了 40 人，比上次的 25 人多，新文案有效”。你追问两次各有多少人报名，才发现到场率从 50% 降到了 40%。  
> 这次追问能说明你审查了比较基准。要判断文案是否有效，还得排除活动主题等因素。[看完整虚构案例](examples/worked-example.md)

## 开始使用

**1 · 安装**　在支持 `$skill-installer` 的 Codex 中发送下面一行。此步骤只安装技能，不评分。若技能列表没有刷新，重启 Codex。[安装与调用说明](https://learn.chatgpt.com/docs/build-skills)

```text
$skill-installer 请从 https://github.com/Wong-LT/AI-Thinking-Assessment/tree/main/skills/ai-thinking-assessment 安装 ai-thinking-assessment
```

**2 · 主动评分**　在有实际协作过程的对话中发送下面一行。也可以用技能选择器点名，再说明评估范围。

```text
$ai-thinking-assessment 请只评估本次对话中我的思考与 AI 协作。给出证据、反例和一条可操作的改进建议。
```

**3 · 缩小范围**　也可以只看某一项。需要评估过去的工作时，主动提供脱敏片段，标明哪些话是你说的、哪些是 AI 说的，以及你最终做了什么决定。

```text
$ai-thinking-assessment 只评估下面这段对话中我的审查纠错能力。区分 AI 自己发现的问题和我独立发现的问题。
```

## 你会得到什么

- **结果**　每项 0–10 分，步长 0.5 分，另列证据置信度。五项齐全才给维度分，十项齐全才给总分。9 分及以上需要跨任务证据，单个任务每项最高 8 分。
- **依据**　把判断对应到用户实际提出的问题、选择、验证和修正。缺少证据记为 N/A，既不补零，也不折算。
- **建议**　说明一个值得保留的动作、一种可能的盲区，以及下次如何验证改进是否有用。

| 底层思维能力 · 50 分 | AI 驾驭能力 · 50 分 |
|---|---|
| A1 问题切入能力 | B1 需求表达 |
| A2 逻辑推理能力 | B2 任务规划 |
| A3 系统性思维 | B3 过程控制 |
| A4 创新能力 | B4 审查纠错 |
| A5 元认知能力 | B5 经验沉淀与自动化 |

**提出大胆猜想不会自动扣分。** 评分会区分试探一种可能、把它当作事实采纳、看到反证后修订判断。AI 独立产出的创意和成果不自动计入用户得分。

本量表用于个人复盘。它没有人群常模，无法测量智商、先天天分或个人排名。样本、模型和上下文都会影响评价。[查看报告结构](skills/ai-thinking-assessment/references/report.md)

## 启动与数据边界

- [调用配置](skills/ai-thinking-assessment/agents/openai.yaml)已关闭隐式调用。用户主动发起一次，评估一次。没有定时任务或后台监控。
- 技能只使用当前可见且获准的材料。它不搜索其他会话，不建立档案，不把评分或对话上传至仓库、回传给作者或写入文件。结果仅在当前对话中显示。
- 仓库只包含文本和界面配置。使用时仍受聊天平台自身的数据处理与记录设置约束。请先移除敏感信息，不要在公开 Issue 或 PR 中粘贴真实记录或个人报告。

## 许可与反馈

© 2026 [Wong-LT](https://github.com/Wong-LT) · [署名－非商业性使用 4.0 国际](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)。允许按许可条款非商业性分享和改编，**本许可不授予商用权**。详见 [LICENSE](LICENSE)。

欢迎用虚构案例提交评分建议。正式版本由仓库维护者审核。可直接查阅[技能入口](skills/ai-thinking-assessment/SKILL.md)。
