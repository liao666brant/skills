---
name: show-me
description: "用户显式调用时生成 HTML 图解，或帮助选择、排版和修复 Mermaid 图。默认回复包含 Mermaid 概览、HTML 链接和文件绝对路径。"
disable-model-invocation: true
---

# 图解说明

仅在用户显式调用本技能时，用视觉方式帮助用户理解当前讨论主题。跳过铺垫，压缩文字，只选择能讲清关键关系的最小视图。

默认生成一个可直接打开的 HTML 文件，用下列视图解释当前主题。将 HTML 和所有配套产物保存在当前用户主目录下的 `~/.show-me/`，首次使用时创建目录，并选用尚未占用的文件名。

确认 HTML 已写入后，在同一条回复中依次给出：

1. 一个 `mermaid` 围栏代码块，概括 HTML 中最重要的关系。图块和 HTML 中的名称、方向与含义应一致。随图的总结或补充说明放在图块下方。
2. 可点击的 Markdown 链接，如“打开 HTML 图解”，目标指向刚生成的 HTML 文件。
3. 同一文件的完整本地绝对路径，用行内代码单独列出，方便复制。

消息中不嵌入图片或截图。若 HTML 生成失败，保留 Mermaid 概览并说明原因。用户明确只要源码、代码、树或 diff 时，按指定格式给出可复制文本。

## 图旁的总结与补充说明

用户明确要求总结或说明时，按指定的内容和篇幅给出。用户未作要求时，只在读者还需要比较差异、理解原因或明确适用条件时补充。

- 第一句直接回答读者的问题，写清谁做了什么、结果怎样，或哪一点发生了变化。删掉“从图中可以看出”这类开场和逐个复述节点的句子。
- 结论有前提，就紧接着写出会影响判断的条件或例外。几个并列要点才分条，每条只讲一件事。具体分支和证据放在 HTML 对应的图旁。
- 沿用图中的名称。读者可能不熟悉的术语，第一次出现时用具体动作解释，例如“缓存命中”就是“缓存里已有这本书的记录，可以直接返回”。

[书目查询的前后对照](assets/comparison.html)示范了这种写法。它先回答哪次查询还要读库，再交代首次查询时缓存为空、再次查询时记录仍然有效。

## 设计或修复 Mermaid 图

- **从代码取证。** 用户问现有项目的架构、调用链或部署方式时，按[从代码和配置取证](references/code-to-diagram.md)核对节点和连线。让 HTML 详图标出关键关系的出处，消息概览沿用已核实的名称和方向。
- **选图与排版。** 先确定读者要从图中得到什么答案。拿不准该画结构、交互还是状态，或预览中出现绕线、标签拥挤时，按[选图与可读性](references/mermaid-design.md)调整。聊天概览保留主线，次要关系可在 HTML 展开。
- **编写与排错。** 遇到陌生语法、解析报错、客户端显示异常或业务关系错误时，按[语法、兼容与修复](references/mermaid-repair.md)定位。只修语法或排版时，保留参与者、关系和方向。纠正业务关系时，依据源码或用户提供的事实改正相应连线。用最终图复查原问题。

## 按需使用模板

按读者的问题和展示宽度从[模板目录](references/templates.md)选择 Mermaid 图型和 HTML 布局。有合适的 HTML 模板时，复制到本次产物目录并替换示例名称、关系和出处。若布局容不下实际参与者或连线，按实际关系另排详图。将改好的 Mermaid 源码放入回复的图块。

## 选择视图

- 用伪代码展示逻辑或算法：

```text
保存
  如果内容没有变化
    返回缓存结果
  写入新内容
  返回最新结果
```

- 用调用树展示运行时控制流：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- 用组件树展示 UI 结构，并标出真正影响理解的状态与模块边界：

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 用浅层文件树展示文件职责或大范围重构：

```text
src/
├── commands/       # 解析用户操作
├── sessions/       # 管理会话状态
└── transport/      # 发送 API 请求
```

- 当重点是已有结构发生了什么变化时使用 `diff`，并让差异形状匹配主题。

组件变化：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

文件布局变化：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # 展开斜杠命令
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

调用树或调用栈变化：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

状态或控制流变化：

```diff
 保存
-  写入内容
+  如果内容没有变化
+    返回缓存结果
+  写入新内容
+  使缓存失效
```

- 当大部分内容都是新的、缺少上下文会隐藏归属或顺序，或用户需要可复制的目标形状时，展示完整代码块：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- 对界面布局、状态对比等需要细节的主题，在 HTML 中呈现实际布局或并列展示相关状态。使用真实标签和数据，匹配产品的颜色、字体、间距与组件，并支持桌面和移动端。

## 取舍

把每个视觉元素放在它所支撑的简短文字旁边。只保留回答当前问题所需的调用、文件、属性、状态和边界。

可以组合多种视图，但通常不需要全部使用。视图数量一旦超过理解当前问题所需的最小集合，就删掉多余部分。
