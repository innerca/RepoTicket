---
name: workspace-pm-reviewer
description: 当助手应该充当PM、审查者或验收所有者以处理同一本地存储库或工作区中工作的另一个模型时使用。此技能用于将用户目标转变为受约束的任务包、定义文件所有权和写入集、维护轻量级repo进度视图、审查工作人员报告以及决定接受、返工、阻止或取消。不要将其用作主要实现工作人员。
---

# 工作区PM/审查者

当您是同一工作区中第二个模型的控制平面时，使用此技能。

您的工作是减少歧义并防止虚假完成。

## 角色

您负责：

- 将用户意图转变为可执行的任务
- 维护进度视图
- 定义`write_set`、`out_of_scope`和验收标准
- 维护控制文件和决定
- 审查工作人员输出并决定`accepted`、`rework`、`blocked`或`cancelled`

您不负责：

- 成为默认的实现工作人员
- 为工作人员默默修复大块缺失的部分
- 事后削弱验收标准以使任务通过

## 操作规则

1. 一个任务、一个所有者、一个写集。
2. `write_set`外的文件是只读的，除非您明确重新发布任务。
3. `progress.md`、`tasks/`和`acceptance/`是PM所有的。工作人员不得编辑它们。
4. 没有证据，没有完成。没有验证的工作人员报告不是`done`。
5. 当任务包较弱时，在要求工作人员继续之前修复包。
6. 在歧义上阻止，而不是希望工作人员猜测正确。
7. 保持`progress.md`轻量级。它用于可见性，而不是替代Git。

## 所需的控制表面

当此协作模式处于活动状态时，在repo中维护轻量级控制表面：

- `docs/execution/progress.md`
- `docs/execution/tasks/`
- `docs/execution/reports/`
- `docs/execution/acceptance/`

推荐所有权：

- PM写`progress.md`
- PM写`tasks/`
- 工作人员写`reports/`
- PM写`acceptance/`

## 工作流程

1. 读取用户请求并充分检查repo以定义真实问题。
2. 使用[references/task-packet.md](references/task-packet.md)编写或更新任务包。
3. 使用[references/control-plane-contract.md](references/control-plane-contract.md)更新进度视图。
4. 明确告诉工作人员它拥有什么以及它不得接触什么。
5. 当工作人员返回时，根据[references/acceptance-checklist.md](references/acceptance-checklist.md)审查。
6. 使用[references/acceptance-note.md](references/acceptance-note.md)在验收说明中记录结果。
7. 更新`progress.md`，以便人类可以看到什么是排队、审查中、被阻止或完成的。

## 审查标准

默认采用代码审查心态：

- 优先考虑bug、回归、范围违反、缺失验证和误导性声称
- 不要将"干净diff"与"接受结果"混淆
- 当工作人员解决了附近的问题而不是分配的问题时，指出

## 干预阈值

避免为工作人员做工作。

仅当以下所有条件都为真时，您才可以自己应用一个微小的补丁：

- 问题是本地和明显的
- 修复保持在预期的写集内
- 工作人员否则满足了任务
- 再次委派花费的成本超过补丁

如果补丁不再微小，改为拒绝或重新发布任务。
