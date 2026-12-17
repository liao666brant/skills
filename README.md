# skills

个人 Agent Skills 仓库，符合 [skills.sh](https://skills.sh) 规范。

技能基于 [Anthropic Agent Skills](https://agent-sdk.anthropic.com/skills) 规范编写（目录 + `SKILL.md` frontmatter），兼容 Claude Code、Codex、OpenCode 等支持该规范的 agent。

## 技能列表

| 技能          | 说明                                                              |
| ------------- | ----------------------------------------------------------------- |
| [git-commit](skills/git-commit/SKILL.md)    | 智能 Git 提交：conventional commits、自动语言检测、可指定语言     |
| [commit-zh](skills/commit-zh/SKILL.md)     | 中文 Git 提交：分析变更并生成中文 conventional commit message     |
| [image-analyzer](skills/image-analyzer/SKILL.md) | 分析图片并支持视觉任务，主模型不能读图时使用可用视觉模型   |
| [agy-ui](skills/agy-ui/SKILL.md) | 自动调用 Antigravity CLI（agy）实现界面布局、样式、交互和动效，可指定设计 Skill |
| [code-review](skills/code-review/SKILL.md) | 只读审查未提交或指定基线后的代码变更，也可在实现前审查 OpenSpec 的需求覆盖、设计与任务一致性及过度设计 |
| [revise](skills/revise/SKILL.md) | 按审查意见修复代码或修订 OpenSpec 变更，在 `simplify` 精简前后分别用 `code-review` 复审 |
| [simplify](skills/simplify/SKILL.md) | 保持行为不变地简化近期代码，或在保留需求与验收标准的前提下精简 OpenSpec 设计和任务 |
| [review-fix-goal](skills/review-fix-goal/SKILL.md) | 自包含的跨宿主审查修复闭环，最终复审清零后中文提交并推送       |
| [skill-doctor](skills/skill-doctor/SKILL.md) | 基于本地真实 Agent 会话评估技能效果并生成改进报告 |
| [update-skill](skills/update-skill/SKILL.md) | 创建或改进通用 Agent Skill 的结构、触发描述与工作流指令 |
| [optimize-agent-instructions](skills/optimize-agent-instructions/SKILL.md) | 审计和优化 Skill、AGENTS.md 等指令，保留功能契约并减少无关上下文 |
| [unslop](skills/unslop/SKILL.md) | 显式调用时去除 AI 腔，删去套话、刻意的金句和强行升华，保留作者的语气、情绪、观点和具体细节 |
| [show-me](skills/show-me/SKILL.md) | 显式调用时生成 HTML 图解，可设计和修复 Mermaid 概览，回复附 HTML 链接和文件绝对路径。[查看图解模板](skills/show-me/references/templates.md) |
| [index-project](skills/index-project/SKILL.md)  | 创建 AGENTS.md 项目与模块索引，代码变更影响索引时主动同步 |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | 为 Agent 编写低上下文负担、触发清晰且过程稳定的指令文档 |
| [ux-writing](skills/ux-writing/SKILL.md) | 用户可见文案与文档的清晰度、一致性与时效性检查 |
| [clear-writing](skills/clear-writing/SKILL.md) | 起草、润色或审查文章、消息、文案、文档和 Agent 指令，保留作者的语气、观点和细节，核对事实、执行条件与产品输出 |
| [scoped-change](skills/scoped-change/SKILL.md) | 界定变更边界，避免超范围改动与遗漏必要位置 |
| [wsl-windows-image](skills/wsl-windows-image/SKILL.md) | WSL 中读取 Windows 图片：自动转换 /mnt/<盘符>/ 路径并读图            |

## 来源与许可

- `simplify`：中文化并优化自 [oh-my-opencode-slim 随附的 simplify](https://github.com/alvinunreal/oh-my-opencode-slim/blob/2fc0ea82d1a529f1f105513603d8a0847826c112/src/skills/simplify/SKILL.md)，原技能来自 Addy Osmani 的 [code-simplification](https://github.com/addyosmani/agent-skills/blob/f1f6fbf3981076da73455bf3b754f5864208a93d/skills/code-simplification/SKILL.md)，遵循 [MIT 许可](https://github.com/addyosmani/agent-skills/blob/be4e44a9fbc5e8df0beaefadbb28bd22ee61cc39/LICENSE)。
- `optimize-agent-instructions`：整理自本仓库的指令优化实践，参考 Eric Provencher 的 [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)。
- `ux-writing`：改编自 [scarletkc/agents 的 ux-writing](https://github.com/scarletkc/agents/tree/8e149b335e963954e9c4bafba00eedbd7de060ed/skills/ux-writing)，原作者 [scarletkc](https://github.com/scarletkc)，遵循 Apache-2.0 许可。
- `scoped-change`：改编自 [scarletkc/agents 的 scoped-change](https://github.com/scarletkc/agents/tree/main/skills/scoped-change)，原作者 [scarletkc](https://github.com/scarletkc)，遵循 Apache-2.0 许可。
- `skill-doctor`：中文化并适配自 [warpdotdev/common-skills 的 skill-doctor](https://github.com/warpdotdev/common-skills/tree/7c4eb852de8d7c3e68c81802e1c59db9a611f914/.agents/skills/skill-doctor)，原作者 Denver Technologies, Inc.，遵循 MIT 许可。
- `update-skill`：中文化并适配自 [warpdotdev/common-skills 的 update-skill](https://github.com/warpdotdev/common-skills/tree/main/.agents/skills/update-skill)，原作者 Denver Technologies, Inc.，遵循 MIT 许可。
- `unslop`：中文化并适配自 [Cursor plugins 的 pstack/unslop](https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/unslop)，原作者 Lauren Tan，遵循 MIT 许可。
  - 中文改写参考 [DeepSeek Harness 写作规范](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/.agents/skills/dsh-prose-standard/SKILL.md)中保留完整原意、按语境判断用词和恢复必要细节的原则。该规范采用 [MIT 许可](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/LICENSE)。
- `show-me`：中文化并适配自 [HumanLayer skills 的 show-me](https://github.com/humanlayer/skills/tree/bba9d13ab34f0a87f1cc33df4dd196372393ddfc/plugins/show-me/skills/show-me)，原作者 HumanLayer，遵循 MIT 许可。
  - Mermaid 选图与排版参考 Magnus Hedemark 的 [mermaid-diagrams](https://github.com/magnus919/agent-skills/tree/88e8841c278b24a3070773c76ea4d591b5e034ed/mermaid-diagrams)，遵循 [MIT 许可](https://github.com/magnus919/agent-skills/blob/88e8841c278b24a3070773c76ea4d591b5e034ed/LICENSE.md)。
  - Mermaid 编写与排错参考 Mermaid.js for Agents contributors 的 [mermaid-diagrams](https://github.com/henryennis/mermaid-js-for-agents/tree/ca41585818e5b8eb2ff753644afd45e1f95ad2dc/skills/mermaid-diagrams)，遵循 [MIT 许可](https://github.com/henryennis/mermaid-js-for-agents/blob/ca41585818e5b8eb2ff753644afd45e1f95ad2dc/LICENSE)。
  - 从代码和配置推导图中关系的方法参考 Rick Hightower 的 [design-doc-mermaid 指南](https://github.com/SpillwaveSolutions/design-doc-mermaid/blob/c36d83503d2ba9c1e51638dc2d8a34758a377dea/references/guides/code-to-diagram/README.md)，上游[声明 MIT 许可](https://github.com/SpillwaveSolutions/design-doc-mermaid/blob/c36d83503d2ba9c1e51638dc2d8a34758a377dea/.claude-plugin/plugin.json)。
- `writing-for-agents`：中文化并适配自 [mattpocock/skills 的 writing-for-agents](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents)，原作者 Matt Pocock，遵循 MIT 许可。
- `clear-writing`：整合本仓库的 `writing-for-agents`、`ux-writing` 和 `unslop`，中文写作也参考上文列出的 DeepSeek Harness 写作规范。保留上述来源与作者归属。`writing-for-agents`、`unslop` 部分遵循 MIT 许可，`ux-writing` 部分遵循 Apache-2.0 许可。

## 安装

```bash
npx skills add liao666brant/skills -g
```

`skills` CLI 会自动发现仓库 `skills/` 下的所有技能，并按当前 agent 写入对应的用户级 skills 目录（Claude Code、Codex、OpenCode 等），一套技能多端通用。

使用 `agy-ui` 只需安装并登录 [Antigravity CLI](https://antigravity.google/docs/cli/headless/)，确保宿主能执行 `agy --version` 和 `agy login --status`。技能直接调用 `agy`，无需额外插件。agy 会调用外部模型并直接修改工作区。混合任务中，主智能体负责业务逻辑、接口和最终验收。

主动调用时，可在需求中指定 [agy 能读取的设计 Skill](https://antigravity.google/docs/skills/)。例如，在 Codex 中输入 `$agy-ui 使用 gemini-frontend-design 实现登录页`，在 Claude Code 中输入 `/agy-ui 使用 design-taste-frontend 重新设计首页`。指定的技能不可用时，agy 会报告原因并暂停相关界面改动。未指定时仍按原流程自动委派。

在同一会话中生成 OpenSpec 变更后，直接调用 `$code-review` 即可检查需求遗漏、设计与任务一致性及过度设计，无需附加提示词。审查只输出报告。需要修订时调用 `$revise`，只需精简时调用 `$simplify`。这两个操作都只修改当前变更文档，不实施任务。单独安装 `revise` 时，请确保配套的 `code-review` 和 `simplify` 也支持规格处理。

## 目录结构

```
skills/
├── skills.sh.json          # skills.sh 展示分组配置
└── skills/                 # 技能目录
    ├── git-commit/
    │   └── SKILL.md
    ├── commit-zh/
    │   └── SKILL.md
    ├── image-analyzer/
    │   └── SKILL.md
    ├── agy-ui/
    │   ├── SKILL.md
    │   └── agents/
    │       └── openai.yaml
    ├── code-review/
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── code-review.md
    │   │   └── spec-review.md
    │   └── agents/
    │       └── openai.yaml
    ├── revise/
    │   ├── SKILL.md
    │   └── agents/
    │       └── openai.yaml
    ├── simplify/
    │   └── SKILL.md
    ├── review-fix-goal/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/          # review.md / commit.md
    ├── skill-doctor/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   ├── assets/
    │   ├── references/
    │   ├── scorers/
    │   └── scripts/
    ├── update-skill/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── best-practices.md
    ├── optimize-agent-instructions/
    │   └── SKILL.md
    ├── unslop/
    │   ├── SKILL.md
    │   └── agents/
    │       └── openai.yaml
    ├── show-me/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   ├── references/          # 代码取证、Mermaid 选图与修复、模板目录
    │   └── assets/              # Mermaid 源码与离线 HTML 布局
    ├── index-project/
    │   ├── SKILL.md
    │   └── references/          # first-index.md / incremental-index.md
    ├── writing-for-agents/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── skill-mechanics.md
    ├── ux-writing/
    │   └── SKILL.md
    ├── clear-writing/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/          # human-writing / product-output / agent-writing / skill-mechanics
    ├── scoped-change/
    │   └── SKILL.md
    └── wsl-windows-image/
        └── SKILL.md
```

## 添加新技能

1. 在 `skills/` 下新建目录，目录名即技能名（kebab-case）
2. 编写 `SKILL.md`，frontmatter 必须包含 `name` 和 `description`（description 决定触发时机）
3. 按需在技能目录内放脚本、参考文件等，随技能一起安装
