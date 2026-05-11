# 工作人员报告模板

每个工作项使用一个文件，通常在`docs/execution/reports/WORK-###-report.md`下。

```md
---
task_id: WORK-001
status: done
worker: implementation
packet_revision: 1
---

## 改变的文件
- path/to/file-a
- path/to/file-b

## 摘要
- 改变了什么
- 有意不改变什么

## 验证
- 运行：命令或检查
- 结果：pass/fail
- 观察：简洁行为摘要

## 自我检查
- 范围：single-file | cross-module | architecture-level
- 复杂性：ok | concern
- 验证：ok | concern
- 测试：ok | concern
- 可观察性：ok | concern
- 说明：
  - 仅当存在真实问题或权衡时包含

## 风险
- 剩余限制
- 可能的后续

## 需要决定
- 需要PM或用户判断的任何事项
```

允许的状态值：

- `done`
- `partial`
- `blocked`

如果验证缺失或任务仍需要未批准的范围扩展，不使用`done`。

如果您响应返工通过，包含您的工作所针对的包修订。

工作人员报告不维护`progress.md`。PM在读取报告后更新进度视图。
