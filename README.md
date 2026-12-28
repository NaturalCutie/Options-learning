# 从正股到期权

这个学习仓库记录从读懂期权订单到独立管理模拟仓位的过程。以美股个股和 ETF 期权为起点，再学习指数期权、组合策略和风险管理。

## 从这里开始

1. 打开 [12 周学习路线](docs/roadmap.md)，按首周练习找一条历史消息，遮住后续交易结果。
2. 对照 [读单指南](docs/orders.md)，判断这是开仓、平仓还是调整已有仓位。缺什么信息就记下来。
3. 在 [策略地图](docs/strategies.md) 里查对应结构，写出损失来源和可能产生的交割义务。
4. 下载 [Excel 练习册](workbooks/options-roadmap.xlsx)，用「到期试算」推演几个股价，再用「模拟跟单」对比原单和自己的成交价。
5. 复制 [模拟复盘模板](templates/review.md)，保留未成交和主动跳过的样本。

## 怎样保存后续成果

| 内容 | 建议位置 |
| --- | --- |
| 课程笔记、习题与答案 | `lessons/01-contracts.md` 等，按课次编号 |
| 经过脱敏的订单分析 | `cases/YYYY-MM-DD-01.md` |
| 每周学习复盘 | `reviews/week-01.md` |
| 可重复使用的计算表和模板 | `workbooks/` 和 `templates/` |

每次完成一节课或一次复盘，在这里添加对应链接，并将相关文件一起提交。练习册保留空白模板，个人填写版可以放到本地的 `private/` 目录。该目录已由 Git 忽略。

请勿提交账户号码、登录凭据、未经脱敏的券商截图或私密群聊原文。示例均为虚构，不代表任何人的实盘记录。

## 学习资料

- [OIC 期权教育](https://www.optionseducation.org/) 和 [策略索引](https://www.optionseducation.org/strategies/all-strategies)
- [Cboe Options Institute](https://www.cboe.com/optionsinstitute/)
- [OCC 标准化期权风险披露文件](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
