# Claude 和 Grok 订阅选哪个？买了会员怎么取消续费？

经常核对长文档，可以先试 Claude。需要追踪 X 上的原始消息，可以先试 Grok。已经买了会员想停掉续费，先看收据。网页购买的回对应产品的账单页，Apple 或 Google Play 扣费的回原商店取消。

## Claude 订阅

先看自己用 Claude 做什么。读文件和写作时偶尔用到高级功能，可以先试一个月 Pro。考虑更高档位时，先在设置里打开 Usage，看哪一种额度先用完。

| 这周遇到的情况 | 下一步 |
| --- | --- |
| 偶尔有一天达到短时上限，恢复后能完成任务 | 记录恢复时间，比较等待一次和升档一个月的成本 |
| 连续多天在编程任务中途达到上限 | 先查 Claude Code 登录的是哪个账号，再比较 Pro 和 Max 的短时、每周额度 |
| Max 经常在周末前用完，项目无法推迟 | 对照 Ultra 的每周用量和账号适用条件，核对升级当日实付和下次扣款 |

**首次订阅**　登录日常使用的 Claude 个人账号，从[Claude 官方套餐页](https://claude.com/pricing)选择方案。支付前核对当前邮箱、按月还是按年扣款，以及下次续费金额。

**已有会员**　如果 Claude Code 提示按量计费，先查使用的是会员账号还是开发者控制台。通过 Console 按量付费登录的用户，可在 Claude Code 里运行 `/login`，选回自己的订阅账号。使用 API 密钥的程序仍由 API 账单计费。

### Max 20x 改名后怎么选，API 赠额能抵会员费吗？

2026 年 12 月 23 日核对 [Claude 官方套餐页](https://claude.com/pricing)及 [Ultra 说明](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)。旧 Max 20x 用户自动迁移至 Ultra，原订阅价格不变；不要用旧名称推断当前用量倍数。

| 网页个人套餐（美元，未含税） | 月付 | 套餐用量 | 每月 API 赠额 |
| --- | ---: | --- | ---: |
| Pro | $20 | 基础付费用量 | 无 |
| Max | $100 | 5 小时及每周用量均为 Pro 的 5 倍 | $100 |
| Ultra | $200 | 每周用量为 Pro 的 10 倍；已验证账号无 5 小时上限 | $200 |

手机应用内价格可能不同，具体用量仍受产品和模型限制。

API 赠额不是月费折扣，也不是 Claude Code 交互式编程额度。合资格新订户连续订阅 7 天后可在网页 Billing 关联一个 Console 组织申领；额度每月发放、不跨周期累计。可用于 Claude API 等平台服务，不抵扣交互式 Claude Code 或额外用量，也不适用于第三方云平台。若额度耗尽，预购余额或自动充值仍可能产生支出，先检查 Console 账单及自动充值设置。[API 赠额官方条款](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans)。

## Claude 假日用量活动（2026 年 12 月 22 日核实）

如果正在考虑升级 Max 或 Ultra，先确认本月是否已经享受官方用量活动，再决定是否需要升档。

| 项目 | 本次活动条件 |
| --- | --- |
| 套餐内用量 | 符合资格的 Pro、Max、Ultra、Team 和按席位计费的 Enterprise，活动期内用量扣减速度减半，自动生效；截至北京时间 2027 年 1 月 4 日 08:00 |
| 账号资格 | 个人账号或相应组织须在北京时间 2026 年 12 月 22 日 02:00 前创建；Free 不适用 |
| 一次性额度重置（已到期） | 领取资格与套餐开通或席位分配时间有关；使用期限已于北京时间 12 月 25 日 15:59 结束，未使用的重置失效。双倍用量是另一项权益，仍按其独立条款执行 |
| 不适用 | API 调用、另购用量积分以及通过第三方云平台使用 Claude 的费用不在活动范围内 |

2026 年 12 月 26 日按官方条款复核：一次性重置已结束，符合资格的双倍用量活动仍在有效期内。这是临时用量权益，不是会员价格减半。活动结束后按平时速率扣减用量。实际资格以账号内 Usage 和官方条款为准。[Anthropic 活动原文](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion)。

## 用两道题做一次对照试用

选两件上周做过的事，保留自己核实过的答案。两边都开新对话，给同样的材料、提示词和截止时间。先试现有功能，遇到无法上传或搜索的情况，单独记下限制。

| 任务 | 提问示例 | 怎么验收 |
| --- | --- | --- |
| 比较两版公开招标文件 | 列出交付日期、数量和验收条件的变化，逐项给出新旧原文和 PDF 页码。 | 翻到对应页核对，特别看附表里的数字和单位。 |
| 追踪一次产品发布 | 找到官方公告和发布者在 X 上的原帖，标出发布时间、开放地区和申请条件。找不到的写明未知。 | 打开每条链接，检查是否把预告当成上线，把转述当成原帖。 |

按 [Claude 文件上传说明](https://support.claude.com/en/articles/8241126-upload-files-to-claude)，101 到 1000 页的 PDF 只提取文字，可截取图表单独再测。[Grok 能搜索公开帖子和网页](https://help.x.com/en/using-x/about-grok)，但会自行判断是否搜索，记得查证出处。

## Claude Pro 和 Grok 会员，哪一份值得付费？

把追问、核实和改稿都算进用时。假设每周核对四份文件，Claude 每份快 8 分钟，另有一次发布跟踪，Grok 快 15 分钟。两边都答对时，选 Claude 每周净省 17 分钟。若经常漏掉交付日期，就别让速度决定选择。

还要算上写代码的用量。同一份个人订阅下，[Claude Code 和聊天共用额度](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)。新版套餐中，[Grok 和 Grok Build 共用每周额度](https://docs.grok.com/x-subscription/usage-limits)，仅限套餐内的自有模型，第三方模型另计费。若常在周中用尽额度，记下要等多久、耽误了哪件事。如果现有额度够用，可以先不升级。

## 哪里可以取消续费

| 收据或套餐名称 | 从哪里取消 |
| --- | --- |
| Claude 网页版或桌面版 | 在设置里进入 Billing，点 Cancel。[官方建议至少提前 24 小时取消](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription)，已付费权益保留到本期结束。 |
| 旧版网页订阅 | [SuperGrok](https://docs.grok.com/grok/faq) 在 Grok 的 Billing 管理。[X Premium](https://help.x.com/en/using-x/x-premium) 回 X 的订阅设置处理。 |
| [The X Subscription](https://docs.grok.com/x-subscription/cancel) | 在 Grok 网页直购就打开控制台的 Billing & invoices，在当前套餐菜单取消。从 X 购买则回 X 操作。 |

收据由 Apple 或 Google Play 开具的，回对应商店管理订阅。通过 Apple 另购的 Grok Build 要单独取消。操作后核对到期日，若仍有两笔续费，按[扣款排查步骤](./billing.md)逐笔查。
