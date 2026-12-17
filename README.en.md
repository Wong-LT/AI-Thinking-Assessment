# AI Thinking Assessment

**Assess your reasoning and AI collaboration** · [中文](README.md) · [Scoring guide](skills/ai-thinking-assessment/references/rubric.md) · [CC BY-NC 4.0](LICENSE)

Choose conversations that show how you framed a problem, tested an idea and reviewed an answer. Get one practical change to try next time. Install the skill in Codex or [use the rubric with another AI assistant](#use-another-ai-assistant).

**For your first assessment, we recommend about a month of regular AI use or a week of intensive use.** If you already have enough examples, start now. Time spent using AI before installation counts.

Pick a few different tasks. Include the turns where you explained the goal, discussed options, guided the work, caught mistakes and checked results. A final answer alone rarely shows which decisions you made.

> An assistant says attendance rose from 25 people to 40, so the new invitation worked. You ask how many people registered. The counts were 25 of 50 and 40 of 100. Attendance rose, but the attendance rate fell from 50% to 40%. Checking the denominator shows careful review. Identifying the effect of the invitation still takes a fair comparison.

## Use Codex

**1 · Install** in Codex with [the skill installer](https://learn.chatgpt.com/docs/build-skills). Installation does not run an assessment. Restart Codex if the skill does not appear.

```text
$skill-installer Install ai-thinking-assessment from https://github.com/Wong-LT/AI-Thinking-Assessment/tree/main/skills/ai-thinking-assessment
```

**2 · Start one assessment** in a conversation where you have worked with AI. Type the skill name or select it explicitly and specify the material to use.

```text
$ai-thinking-assessment Assess how I reasoned and worked with AI in this conversation. Give evidence, a counterexample if available, and one practical change.
```

**3 · Focus on one skill** if you prefer. For an earlier task, include a short redacted excerpt with speaker labels and the decision you made.

```text
$ai-thinking-assessment Assess only how I reviewed the answer in the excerpt below. Separate what I spotted from what the assistant noticed first.
```

## Use another AI assistant

You can use the rubric manually with a chat assistant that can read the materials, analyze a conversation and follow the instructions. If your platform supports the Codex skill format, you can also import the skill using that platform's installation process.

1. Paste or attach the [skill instructions](skills/ai-thinking-assessment/SKILL.md), [rubric](skills/ai-thinking-assessment/references/rubric.md) and [report template](skills/ai-thinking-assessment/references/report.md) in the same chat. These documents are primarily in Chinese.
2. Specify which part of the current conversation to review, or add redacted excerpts. Label your turns and the assistant's turns. Include your decision and any known outcome.
3. Copy the prompt below. Here `$ai-thinking-assessment` names the rubric. The platform need not recognize it as a command.

```text
Please run one $ai-thinking-assessment self-assessment using the skill instructions,
rubric and report template I provided. Review only the conversations I selected.
State which materials you can see. If a scoring document is missing, ask for it first.
Separate my contributions from the assistant's and distinguish exploring an idea from accepting a claim.
Give evidence, a score and confidence for each item. Mark unsupported items N/A.
Give a total only when all ten items are supported. End with one practical change I can try.
Reply only in this chat. Do not search other chats, save or forward results, or schedule follow-ups.
```

Scores can vary with the model and the conversation history it can see. When comparing results, use the same model, rubric and kinds of tasks where possible. Look at how the evidence for each item changed.

## Interpreting the result

| Reasoning · 50 points | AI collaboration · 50 points |
|---|---|
| A1 Problem framing | B1 Communicating requirements |
| A2 Logical reasoning | B2 Planning |
| A3 Systems thinking | B3 Oversight and delegated authority |
| A4 Innovation | B4 Reviewing and correcting |
| A5 Metacognition | B5 Capturing experience and automating repeat work |

Each item is worth 0–10 in half-point steps. The response links each judgment to an observation and reports confidence separately. A missing item stays **N/A**. A dimension needs five supported ratings, and a total needs all ten. There is no rescaling. Scores above 8 require evidence across independent tasks, so a single task is capped at 8 per item.

An exploratory idea does not lose points for being bold. The assessment looks at how you tested it, whether you treated it as established, and how you responded to contrary evidence. The assistant's independent work is credited to the assistant.

**Example of a partial result** · A transcript shows you spotted the missing denominator, checked the counts and withdrew a causal claim. B4 might earn 8/10 with medium confidence. If that is the only item requested, the result ends with an observation and a suggested check, without an overall grade.

The skill replies in your language. This is a reflection aid. Scores do not measure IQ, innate ability or population rank. [See a full fictional assessment in Chinese](examples/worked-example.md).

## Privacy and invocation

- In Codex, [implicit invocation is disabled](skills/ai-thinking-assessment/agents/openai.yaml). Each assessment requires a fresh user request. No schedules or background monitoring.
- The skill uses only authorized material visible in the conversation. It does not search other chats, create a profile, upload conversations or scores, contact the author or write reports to disk. Results appear in the current conversation.
- Your chat platform’s data processing and retention settings still apply. Redact sensitive details before use. Keep real conversations and scores out of public issues and pull requests.

## License and feedback

© 2026 [Wong-LT](https://github.com/Wong-LT) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt the material for noncommercial purposes subject to the license. **Commercial use is not licensed.** See [LICENSE](LICENSE).

Suggestions with fictional examples are welcome. The maintainer reviews proposed changes. [Read the skill instructions](skills/ai-thinking-assessment/SKILL.md).
