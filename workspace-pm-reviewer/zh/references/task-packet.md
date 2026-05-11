# 任务包模板

每个工作项使用一个文件，通常在`docs/execution/tasks/WORK-###.md`下。

```md
---
task_id: WORK-001
work_type: feature
title: 简短任务标题
priority: high
owner: worker
branch: task/WORK-001-short-slug
revision: 1
write_set:
  - path/to/allowed-file-a
  - path/to/allowed-file-b
out_of_scope:
  - unrelated area
dependencies:
  - none
---

## 目标
一句描述预期结果的话。

## 为什么
这对产品或用户为什么重要。

## 范围
- 特定所需改变
- 另一个所需改变

## 约束
- 不添加依赖
- 不改变公共API
- 不重写相邻模块，除非明确列出

## 验收
- 必须为真的可观察行为
- 必须通过的验证命令或浏览器检查
- 不得引入的回归

## 阻止如果
- 您需要编辑`write_set`之外的文件
- 当前repo状态与包冲突
- 验收标准在内部不一致
```

最低标准：

- 包含具体的`work_type`
- 包含具体的`write_set`
- 包含至少一个明确的`out_of_scope`项
- 包含可以观察的验收，而不仅仅是推断的

返工规则：

- 如果审查失败但范围仍然相同，保持相同的`task_id`并增加`revision`
- 如果审查失败显示了更广泛的工作，创建新的`task_id`而不是将其隐藏在返工中
