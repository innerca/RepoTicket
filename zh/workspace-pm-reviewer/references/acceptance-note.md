# 验收说明模板

每个审查的工作项使用一个文件，通常在`docs/execution/acceptance/WORK-###-acceptance.md`下。

```md
---
task_id: WORK-001
decision: accepted
reviewer: pm
---

## 发现
- 简洁的审查发现

## 所需改变
- 仅当决定是`rework`或`rejected`时使用

## 最终说明
- 剩余风险
- 后续任务（如果有）
- PM追加的进度事件
```

允许的决定值：

- `accepted`
- `rework`
- `blocked`
- `cancelled`

如果验证缺失，不标记为`accepted`。

在编写验收说明后，将相应的事件追加到`progress.md`。
