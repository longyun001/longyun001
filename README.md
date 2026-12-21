![Longyun · 珠宝店经营者与 AI 辅助开发者](covers/longyun001.svg)

# 你好，我是 Longyun

我经营一家珠宝店，也用 AI 辅助编程，给店里和家里做工具。

在柜台收下一件旧首饰时，我要记下重量、成色和当时的价格。等到月底盘点，我还得认得出它，找得到照片，查得清去向。这些细节决定了我怎么做「小金店」。

## 从柜台到家里

| 小金店 | NAS导航 | 家庭保险核对 |
| :---: | :---: | :---: |
| [![小金店](screenshots/1.png)](screenshots/1.png) | [![NAS导航](screenshots/2.png)](screenshots/2.png) | [![家庭保险核对](screenshots/3.png)](screenshots/3.png) |

| 项目 | 我想解决的问题 | 主要技术 |
| :--- | :--- | :--- |
| **[小金店](https://github.com/longyun001/xiaojindian)** | 金价变了，怎么查回这件旧料当时的收购成本？ | Vue 3 · Node.js · SQLite |
| **[NAS 导航](https://github.com/longyun001/nas)** | 我有一整页服务收藏，怎么只把家人要用的几个入口分享出去？ | JavaScript · Nginx · Docker |
| **[家庭保险核对](https://github.com/longyun001/family-insurance-review)** | 表格里写的缴费年限，能追溯到哪份合同的哪一页？ | Python · SQLite FTS5 · Codex Skill |

## 我怎么验证这些工具

我把日常容易出错的情况写成用例，和 AI 一起实现，再回到实际流程里核对结果。比如，一件已出库的旧料再次扫码时，系统应该拦住这笔出售。保单里的一段引文少了一个“不”字，核对时也应该能发现。

欢迎在对应项目的 Issues 里分享你遇到的情况。用虚构数据描述操作步骤就好，请保留好自己的单据、保单和服务地址。
