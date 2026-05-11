# 工作区双技能传输

两个本地Codex技能，用于在同一存储库中运行严格的双模型工作流：

- `workspace-pm-reviewer`
- `workspace-worker`

此设置适用于共享工作区协作，其中一个模型负责分解、约束和验收，另一个模型负责有界执行。

这里，`task`表示有界工作项，不仅仅是产品功能。任务可能是`feature`、`bugfix`、`refactor`、`chore`、`docs`或`review-followup`。

设计上有意不完全自动化。

设计目标很简单：

- 保持范围小
- 保持所有权明确
- 让虚假完成变得困难
- 仅在决策点保持人类参与

## 角色

`workspace-pm-reviewer`
- 读取用户目标
- 编写任务包
- 更新进度视图
- 定义`write_set`、约束和验收
- 审查工作人员输出
- 决定`accepted`、`rework`、`blocked`或`cancelled`

`workspace-worker`
- 读取任务包
- 仅编辑分配的文件
- 验证结果
- 编写工作人员报告
- 不维护进度
- 阻止而不是猜测

`user`
- 如果需要，打开两个客户端
- 选择何时准备将任务发送给工作人员
- 要求PM技能进行审查
- 解决争议、优先级变化和不清楚的产品决定

## 生命周期

```mermaid
flowchart TD
    A["用户定义目标"] --> B["PM技能编写或更新工作项包"]
    B --> C["PM更新progress.md"]
    C --> D["工作人员技能在write_set内执行"]
    D --> E["工作人员编写带证据的报告"]
    E --> F["用户要求PM技能审查"]
    F --> G["PM更新progress.md以供审查"]
    G --> H{"审查结果"}
    H -->|accepted| I["PM编写验收说明并标记为完成"]
    H -->|rework same scope| J["PM记录返工并增加包修订版本"]
    H -->|new scope or new risk| K["PM创建后续项"]
    H -->|blocked| L["PM标记为已阻止"]
    J --> D
    K --> D
    L --> B
```

## 人类干预

人类不是消息中继。

人类仅在以下情况需要进行干预：

- 当应创建新任务时
- 当优先级改变时
- 当工作人员说`blocked`时
- 当PM说`rework`时
- 当产品意图不清楚且无法从repo推断时

如果上述情况都没有发生，工作人员应该仅读取repo工作项文件并执行。

## 存储库合同

目标项目内推荐的控制表面：

```text
docs/execution/
  progress.md
  tasks/
  reports/
  acceptance/
```

所有权：

- PM写`progress.md`
- PM写`tasks/`
- 工作人员写`reports/`
- PM写`acceptance/`

产品文件按任务通过`write_set`分配。
`progress.md`是唯一人工可读的进度视图。

## 安装

这些技能是普通文件夹。通过将它们复制或符号链接到Codex技能目录中来安装它们。

典型本地安装：

```bash
mkdir -p ~/.codex/skills
ln -s "$(pwd)/workspace-pm-reviewer" ~/.codex/skills/workspace-pm-reviewer
ln -s "$(pwd)/workspace-worker" ~/.codex/skills/workspace-worker
```

如果您更喜欢复制：

```bash
mkdir -p ~/.codex/skills
cp -R ./workspace-pm-reviewer ~/.codex/skills/
cp -R ./workspace-worker ~/.codex/skills/
```

然后启动新的Codex会话或重新打开客户端，以便技能可以再次被发现。

## 自安装模式

如果第二个模型可以读取本地文件并遵循存储库说明，您可以跳过手动安装步骤，并告诉它为自己安装该技能。

例子：

```text
读取当前存储库README并为您的自己的客户端安装workspace-worker技能。然后打开目标存储库，在docs/execution/tasks/下读取当前工作项包，并仅在声明的write_set内操作。
```

当您使用一个客户端作为PM，另一个作为工作人员时，这效果很好。

保持边界明确：

- PM端客户端应加载`workspace-pm-reviewer`
- 工作人员端客户端应加载`workspace-worker`
- 不要让工作人员仅因成功安装了技能就即兴创建自己的任务定义

## 角色注入策略

自动技能匹配可能会发生，但这不是协议的一部分。

对于这两个角色技能，协议假设人类明确的角色注入。不要依赖自动匹配来实现正确性。

以下情况需要显式注入：

- 新客户端会话开始时
- 将工作从PM交给工作人员时
- 将工作从工作人员交回PM进行审查时
- 活跃角色改变时
- 任务足够重要，以至于角色漂移会成本昂贵时

显式注入不是可选的协议糖。这是保持系统简单而不构建更重的控制平面的小人类控制层。

在交接时，人类应该明确注入预期的角色。这可以简单地是打开正确的客户端、要求它读取相应的`SKILL.md`并用一句话重申角色。

PM端注入示例：

```text
读取此存储库中的workspace-pm-reviewer/SKILL.md。仅充当PM和审查者。不要成为主要实现工作人员。
```

工作人员端注入示例：

```text
读取此存储库中的workspace-worker/SKILL.md。仅充当当前任务包的执行工作人员。留在write_set内并提交证据报告。
```

这个额外的人类步骤是有意的。它减少了意外的角色漂移，不需要添加更多的工作流机制。

## 推荐操作模式

使用两个客户端：

- 客户端A运行`workspace-pm-reviewer`
- 客户端B运行`workspace-worker`

PM客户端创建或更新工作项包。
工作人员客户端从存储库中读取它们并将报告写回到存储库。
PM客户端单独维护`progress.md`。

这避免了基于聊天的消息中继，并将协作状态保持在磁盘上。

## 文件布局

```text
transport/
  README.md
  USER_MANUAL.md
  LICENSE
  workspace-pm-reviewer/
    SKILL.md
    references/
  workspace-worker/
    SKILL.md
    references/
```

## 快速开始

1. 安装两个技能。
2. 在目标存储库中，创建`docs/execution/`。
3. 要求PM技能编写工作项包。
4. 切换到工作人员客户端，并要求它严格按照该包执行。
5. 当工作人员报告完成时，切回去并要求PM技能审查。

有关详细工作流，请参阅[USER_MANUAL.md](./USER_MANUAL.md)。
