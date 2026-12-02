# 图解模板

## 消息里的 Mermaid 概览

| 读者的问题 | 可复制的模板 |
|---|---|
| 系统由哪些模块组成，依赖指向哪里？ | [组件架构](../assets/architecture.mmd) |
| 服务运行在哪里，如何跨边界通信？ | [部署关系](../assets/deployment.mmd) |
| 这次请求怎样处理，最后得到什么结果？ | [纵向请求概览](../assets/request-overview.mmd)，适合窄屏或消息宽度未知时 |
| 谁先调用谁，成功和失败分别怎样返回？ | [完整请求时序](../assets/request-sequence.mmd)，适合宽屏详图或明确要求时序图时 |
| 哪个判断决定申请通过还是被拒绝？ | [决策流程](../assets/decision-flow.mmd) |
| 同一对象会经历哪些状态，由什么事件触发？ | [状态转换](../assets/state-lifecycle.mmd) |
| 一条输入记录经过哪些处理，无效记录去了哪里？ | [数据处理流程](../assets/data-pipeline.mmd) |
| 哪些表通过外键关联，每端能对应几条记录？ | [实体关系](../assets/data-model.mmd) |
| 调用方依赖哪个接口，谁实现它？ | [接口与实现](../assets/type-contract.mmd) |
| 哪些发布任务可以并行，哪些必须等前面的完成？ | [发布计划](../assets/release-plan.mmd) |

## 可独立打开的 HTML 详图

| 需要展开的内容 | 布局与示例 |
|---|---|
| 步骤、各步产物和结束条件 | [线性流程](../assets/diagram.html) · show-me 如何生成并交付图解 |
| 模块归属与跨边界调用 | [系统边界](../assets/system-map.html) · 书目 API 如何从检索页接到请求并读取书目库 |
| 多个参与者之间的调用与返回，包括跨列消息 | [调用时序](../assets/request-trace.html) · 按 ISBN 查询书目时的消息顺序。窄屏可在图内横向滚动 |
| 同一输入在改动前后的行为差异 | [前后对照](../assets/comparison.html) · 给 ISBN 检索加入缓存后，哪些请求还要查库 |

如果要展示参与者调用自己，可以在 HTML 中用按时间排列的消息表列出发送方、接收方和动作。

同一主题可以搭配不同视图。例如，解释增加缓存的改动，消息里标明哪次调用可以跳过，HTML 用前后对照页展开命中和未命中两种情况。
