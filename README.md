# zhihu-answer

一个面向知乎技术与 AI 垂直领域的 Agent Skill，用于撰写、润色高赞知乎回答（覆盖大模型、Agent、软件工程、研发效能，以及技术人视角的行业与职场观察），并支持将公众号长文或书稿章节一键浓缩改编为知乎回答。

## 核心特点

- **“提亮半档”的平实克制语感**：以一线工程师的冷静实证为底色，前 3 行黄金折叠区先亮锋利结论或反直觉事实，中间靠具体案例与硬算账立住，敢下判断、不端水，也不毒舌情绪宣泄（见 [`references/voice-and-hooks.md`](references/voice-and-hooks.md)）。
- **严格字数控制与三档匹配**：快答 `500–1,000` 字、主力高赞答 `1,000–2,000` 字、深度收藏答 `2,000–3,200` 字（硬上限 ≤ 3,500 字），拒绝水字数；内置五类高频知乎题型骨架与长文浓缩改编协议（见 [`references/question-types.md`](references/question-types.md)）。
- **反 AI 味与反知乎油腻腔**：清理否定反衬排比（“不是……而是……”）、说教口癖、端水免责体及“谢邀/利益相关”等套话，严控加粗密度。
- **知乎编辑器纯 Markdown 友好**：禁用易错乱的原生 Markdown 表格（改用结构化短列表与极简文本块），段落紧致在 50–100 字，代码块压在 5–20 行，内置防折叠/防限流合规线与克制软引流模板（见 [`references/formatting-and-check.md`](references/formatting-and-check.md)）。

## 安装

### 方式一：通过 `skills` CLI 一键安装（推荐）

```bash
npx skills add LuBanLab/zhihu-answer
```

### 方式二：手动克隆到 Agent Skill 目录

```bash
# 通用 Agent Skills 目录（Antigravity / Cursor 等）
git clone https://github.com/LuBanLab/zhihu-answer.git ~/.agents/skills/zhihu-answer

# Claude Code
git clone https://github.com/LuBanLab/zhihu-answer.git ~/.claude/skills/zhihu-answer

# Codex
git clone https://github.com/LuBanLab/zhihu-answer.git ~/.codex/skills/zhihu-answer
```

## 使用方式

安装后在对话中直接触发，例如：

- “用 `$zhihu-answer` 回答这个知乎问题：AI 写代码越来越快，为什么很多团队的交付反而变慢了？”
- “把这篇公众号长文按 `$zhihu-answer` 浓缩改写成 1,500 字以内的知乎回答，文末顺带提一下系列专栏。”
- “按知乎高赞节奏润色这份回答草稿，压缩字数，去掉 AI 味和 Markdown 表格。”

## 目录结构

```text
zhihu-answer/
├── SKILL.md                             # Skill 主入口、核心规范与工作流
├── agents/
│   └── openai.yaml                      # Codex / OpenAI Agent 元信息
├── references/
│   ├── question-types.md                # 五类高频题型骨架、三档字数与长文改编协议
│   ├── voice-and-hooks.md               # 语感准则、前 3 行破题法与合规软引流
│   ├── examples.md                      # 快答、原理答、职场观察答示范
│   └── formatting-and-check.md          # 知乎纯 Markdown 规范、防限流线与 10 项自检清单
├── README.md
└── LICENSE
```

## License

[MIT](LICENSE)
