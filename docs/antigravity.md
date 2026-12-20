# Google Antigravity 还有 AI 点数，为什么提示额度用完？

Antigravity 的模型配额和 AI 点数分开计算。用 Google AI Pro 或 Ultra 订阅时，如果关闭了自动扣点，模型配额用完后就得等它重置，即使还有点数也一样。先在命令行用 `/usage` 查重置时间，再用 `/credits` 看余额，别急着充值。

## 先确认这次任务用哪个账号

以下步骤适用于个人 Google 账号通过订阅使用 Antigravity 的情况。若命令行使用 Gemini API 密钥登录，请到 Google AI Studio 核对该密钥的用量。公司账号则要向管理员确认组织分配的方案。

如果连模型都选不到，先查 [Antigravity 的年龄和地区要求](https://antigravity.google/docs/faq/)。使用者须年满 18 岁，所在地区也要受支持。普通 Google AI Pro 免费试用可用的模型和额度可能少于付费版。

## 用两条命令分开查

运行 `agy` 进入交互会话，分别输入下面两条命令。

| 命令 | 看哪一项 | 能回答什么 |
| --- | --- | --- |
| [`/usage`](https://antigravity.google/docs/cli/commands/usage/) | 当前模型所在组的剩余额度和重置时间 | 何时能继续用方案内额度 |
| [`/credits`](https://antigravity.google/docs/cli/commands/credits/) | AI 点数余额和本期消耗 | 超出方案额度后，还有多少点数可用 |

从命令行工具 v1.5.22 起，也可以直接在终端运行 `agy usage`，逐行查看各项限额。桌面端用户可在设置页查看模型配额。

以付费 Pro 为例，基准配额每五小时刷新，同时受每周上限约束。假设五小时额度还剩 30%，周额度已经归零，就要看周限额那一行的重置时间。五小时倒计时结束也无法补回周额度，同组模型还共用这两项限额。

## 不急着跑完任务，怎么关闭自动扣点？

在桌面端进入 `Settings → Models`，关闭 `Enable AI credit overages`。使用命令行时，输入 `/config`，将 `Use AI Credits` 关闭。这样，当前模型的基准配额用完后，就要等它恢复。开启时，系统可接着消耗符合条件的 AI 点数，配额恢复后优先用回配额。详见 [Google 对配额和超额使用的说明](https://antigravity.google/docs/plans/)。

如果晚上要用 Flow 做视频，下午重构代码前可以先和家人约定点数预算。

> 晚上做视频要留多少共享点数？我会先关闭编程任务的自动扣点。如果中途额度用完，我可以动用多少点数继续？

到 Google One 的 [AI 点数活动记录](https://one.google.com/ai/activity)核对时间、产品类别和点数变化。按 [Google One 的点数规则](https://support.google.com/googleone/answer/16287445?hl=zh-Hans)，同时有个人和家庭方案时，页面会合计两份余额。家人可看各成员使用的共享点数总量，无法查看个人活动明细。

## 「agy 独享」能保证连续运行吗

「独享」可能只表示约定由一人使用。按 [Google One 家庭共享规则](https://support.google.com/googleone/answer/9004015?hl=zh-Hans)，Antigravity 限额仍由全家共用。复杂任务还可能比简单问答消耗更多额度。Antigravity 官方禁止多人合用、合并或转售个人权益。不要把账号或授权令牌交给别人代跑任务。

继续阅读 [Gemini 会员家庭共享，收到邀请后先查什么？](./gemini-sharing.md)
