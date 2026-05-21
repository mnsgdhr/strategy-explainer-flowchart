# Strategy Explainer Flowchart

把量化策略代码转换成人类容易理解的 HTML 策略说明图。

这个 skill 的重点不是解释“哪段代码做了什么”，而是把整套策略还原成投资/交易逻辑：市场怎么判断、股票怎么筛、什么时候买、什么时候卖、仓位怎么分、哪些参数会影响结果，以及代码里是否存在未来数据或回测失真风险。

## 适用场景

- 用户给出量化策略代码，希望生成策略说明图
- 用户要求流程图、参数图、调参指南、策略逻辑图
- 用户明确要求不要按函数或代码段解释
- 用户想看清每个参数控制什么，方便之后改策略
- 用户想检查策略是否使用未来数据
- 用户想检查回测结果是否可能被手续费、下单、持仓字段、现金更新、调度重复等问题扭曲

## 输出标准

默认生成一个可直接打开的自包含 HTML 文件，包含：

- 这套策略在做什么
- 全局参数总览
- 市场环境判断
- 候选股筛选/评分
- 卖出规则
- 买入规则
- 仓位分配
- 未来数据与回测准确度审查
- 参数修改指南
- 一句话总结

每个关键参数都要写清楚：

- 当前值
- 控制什么
- 调大/收紧会怎样
- 调小/放松会怎样

审查模块必须写清楚：

- 是否存在未来数据风险
- 是否存在回测失真风险
- 风险来自哪个策略环节
- 风险会影响信号、成交、仓位、收益还是回撤
- 优先修复建议

## UI 风格

UI 已在 skill 中固定为“暖色策略研究报告 + 流程图 + 参数卡片”风格。

其他 agent 使用这个 skill 时，应保留：

- 暖色纸张背景
- 半透明浅色报告面板
- 绿色表示偏进攻或有利状态
- 红色表示风险或防守状态
- 金色表示重点参数
- 蓝色表示数据或基础参数
- `hero`、`section`、`step`、`card` 的固定结构
- 桌面多列、移动端单列的响应式布局

不要改成暗色仪表盘、营销页、纯表格页、代码文档页或任意其他视觉风格。

## 安装方式

把本仓库克隆到 Codex skills 目录：

```powershell
git clone git@github.com:mnsgdhr/strategy-explainer-flowchart.git C:\Users\mnsgd\.codex\skills\strategy-explainer-flowchart
```

如果已有同名目录，先备份或删除旧目录后再克隆。

## 使用方式

示例请求：

```text
用 $strategy-explainer-flowchart 帮我把这段量化策略生成说明图，重点写清楚每个参数怎么影响策略，并检查未来数据和回测准确度问题。
```

也可以直接说：

```text
给我解释这个策略，用 HTML 做成流程图，不要按代码解释，要按策略逻辑解释。
```

## 文件结构

```text
strategy-explainer-flowchart/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── assets/
    └── strategy_explanation_template.html
```

## 维护说明

修改 skill 后运行校验：

```powershell
python C:\Users\mnsgd\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\mnsgd\.codex\skills\strategy-explainer-flowchart
```

提交并推送：

```powershell
git add .
git commit -m "Update strategy explainer skill"
git push
```
