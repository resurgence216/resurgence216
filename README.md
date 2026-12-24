# 金融数据分析与 AI 应用

金融学本科生，关注经营数据分析、风险管理、财务数字化和金融机构的 AI 应用。我用 Python 和 AI 辅助开发工具把业务问题做成可操作的原型，尤其关心报表里的数字能否追溯到原始记录。

## 从一张销售表开始

一张表有 73 行，销售额合计 366,304。删除一条完全重复的记录后，销售额降到 362,795。**这时能直接减去表内全部成本吗？**

还有一笔订单只记录了成本 2,123，销售额为空。如果要看收支都已知的订单，就要把两列都限定在同样的 71 笔记录上，并把缺失金额留给后续核查。

[打开 DataLens 看板和复算步骤](https://github.com/resurgence216/datalens-dashboard) · [查看模拟订单](https://github.com/resurgence216/datalens-dashboard/blob/main/sample_data.csv)

## 项目选集

| 项目 | 业务问题 | 可以查看的内容 |
| --- | --- | --- |
| [DataLens](https://github.com/resurgence216/datalens-dashboard) | 清洗和筛选如何改变经营指标？ | Streamlit 看板、清洗前后对照、原型源码和测试 |
| [Data Analyzer Pro](https://github.com/resurgence216/data-analyzer-pro) | 怎样从表格生成报告，并发现账面金额的差异？ | 500 行模拟明细、HTML 和 PDF 报告生成流程，另附独立复算方法 |
| [GAICS 学生端](https://github.com/resurgence216/gaics-showcase) | AI 引用的材料换版了，怎样避免指向错误的原文？ | 两人协作的教育原型，展示我负责的学生端流程、记忆授权和验证案例 |
| [Kronos 接入记录](https://github.com/resurgence216/Kronos-Project) | 如何给已有时序模型准备数据、划分历史和预测区间？ | 模拟 K 线、接口封装和本地部署笔记，模型来自 [Kronos 上游项目](https://github.com/shiyu-coder/Kronos) |

## 我的工作方式

在两个表格分析项目中，我主要负责提出需求、描述使用流程和预期输出，通过指令推动原型迭代。代码和测试主要由 AI 生成。这里展示的是学习项目与模拟数据，未在金融机构上线，也没有经过实盘验证。
