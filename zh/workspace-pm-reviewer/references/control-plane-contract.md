# 进度视图合同

保持控制表面小。它不是项目维基。

推荐结构：

```text
docs/execution/
  progress.md
  tasks/
  reports/
  acceptance/
```

`progress.md`的建议内容：

```md
| 工作项 | 类型 | 进度 | 说明 |
| --- | --- | --- | --- |
| WORK-001 | feature | doing | 修订版本1已分配 |
| WORK-002 | bugfix | in_review | 已收到工作人员报告 |
| WORK-003 | docs | blocked | 等待用户输入 |
```

规则：

- 仅PM或审查者更新进度
- 工作人员不编辑`progress.md`
- 使用任务文件、报告和验收说明获取详情
- 保持`progress.md`一目了然
- 不要将其变成第二个版本控制系统
