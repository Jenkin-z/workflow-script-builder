# Workflow Script Builder

把重复业务流程转成可运行、可维护、可追溯的脚本。

先确认需求、输入输出和读写边界，再按流程复杂度实现并验证。直线任务采用单文件；需要独立验证、重跑、人工介入或部分恢复时再拆分步骤。语言和目录根据现有项目与实际需求确定。

## 工作流程

```text
需求访谈 → 外部输入预审 → 输入输出确认 → 方案确认 → 实现 → 验证交付
```

确认前只做授权范围内的只读检查和方案整理，不创建或修改实现代码。

## 操作策略

| 操作 | 处理 |
|---|---|
| 读取、计算、生成新文件 | 默认执行 |
| 修改普通文件 | 先备份，再修改 |
| 覆盖重要文件、删除、批量修改、外部写入 | 确认目标、范围与恢复方式后执行 |
| 范围不清或无法恢复 | 停止并澄清 |

实现前预检外部输入、格式、必要字段、依赖和输出目标。日志记录运行结果、产物、错误及备份信息，并对敏感数据脱敏。

## 安装

```bash
git clone https://github.com/Jenkin-z/workflow-script-builder.git ~/.config/opencode/skills/workflow-script-builder
```

## 使用

描述要重复完成的业务及已有输入，例如：

```text
每周整理供应商报价。文件在 ~/Downloads/quotes，输出一份可筛选的对比表。
```

Skill 会补齐输入格式、字段、重复处理、输出位置和验收方式，确认后再实现。

## 文件

- `SKILL.md`：需求澄清、方案、实现与验证流程。
- `references/project-contract.md`：语言无关的输入输出、风险、日志与验收约定。

## 配套运行器

[Workflow Script Runner](https://github.com/Jenkin-z/workflow-script-runner) 用于按契约执行已有脚本；本仓库负责构建和维护脚本。

## License

MIT
