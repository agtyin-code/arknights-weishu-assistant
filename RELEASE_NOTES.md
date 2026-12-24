# 卫戍助手 0.13.0-preview.11 预览版

2026 年 12 月 25 日 · 上一个公开版本 **0.13.0-preview.10**

国服 12 月 23 日闪断后，卫戍协议仍沿用 `V3_1_1`。如果你在打终极或绝境模拟，建议升级到这个版本，让本轮阵容模拟识别新的敌方强化。

## 哪几轮要重新看防线

- **终极模拟**全程敌人攻速提高，第 3 回合起移速也提高。第 3、4 回合敌人血量降低，第 5 回合起血量提高，第 7 回合起攻击力提高。前期别只看血量，先确认阻挡和治疗跟得上。
- **绝境模拟**第 11 至 15 回合敌人血量提高，留意收尾时能否及时清场。
- **远见**在领袖回合作战中叠层时，游戏已修复资金发放异常。按已到账资金安排买牌和升本。在图鉴里搜索「远见」或「12月23日」即可回看[官方公告](https://ak.hypergryph.com/news/6237)中的相关改动。

## 估算依据

本轮阵容模拟新增识别 [12 条敌方强化](https://github.com/Kengxxiao/ArknightsGameData/blob/947d8064edd40d0b0174d6cb87525d5153944d84/zh_CN/gamedata/excel/activity_table.json)。只按本轮实际读到的强化计算，各项属性分别核对例外敌人。移速按适用的百分比之和估算。若基础攻速缺失，沿用模拟默认值 100 并注明。未读到完整列表时保留基础属性。模拟结果仍有误差，缺少校准样本时不显示零漏率百分比。

## 独立打法包修订 10

- **灵巧奥术莱塔尼亚**补充坚雷、焰尾开局时的升本取舍与华法琳朝向。六莱需要「一个乐部」在场才有额外攻速。参考[原作者图解](https://www.bilibili.com/video/BV14DUmzWEZi/)和[更新后的焰尾四人终极复盘](https://www.bilibili.com/video/BV1KWSxz4E33/)。
- **铃兰二本叙**增加老鲤和可露希尔的取舍。老鲤在整备区也能提供下轮资金，可露希尔需要上场才叠层，腾位置前先确认还能否守住。参考[更新后四人终极复盘](https://www.bilibili.com/video/BV1H3UXzxEuh/)。

已安装 0.13.0-preview.9 或更高版本即可独立收到[打法包](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/strategy-packs/V3_1_1/current.json)，下载后下次启动助手生效。上述复盘来自特定组队局，升本仍看当局的费用与阵容。

## 下载与升级

| 文件 | 用途 |
| --- | --- |
| [Windows x64 安装包](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.11/WeishuAssistant-0.13.0-preview.11-win-x64-setup.exe) | 退出旧助手后运行，安装后照常启动。 |
| [便携版 ZIP](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.11/WeishuAssistant-0.13.0-preview.11-win-x64-portable.zip) | 完整解压后运行 `启动助手.cmd`。 |
| [SHA-256 校验文件](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.11/SHA256SUMS.txt) | 核对两个下载文件。 |

**本版为普通更新。** 默认启动时校验版本并检查更新，后台每 30 分钟检查一次。安装包在后台下载校验，等游戏关闭后再提示，由你确认安装。

已核对公开活动表、离线波次模拟、图鉴、选阵推荐与更新流程。尚未在闪断后的新对局中逐项核对。

**免费下载和使用，禁止售卖。** 分享或修改时请保留来源、协议与改动说明。详见[开发者协议](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/LICENSE.md)。

[完整功能介绍](https://github.com/agtyin-code/arknights-weishu-assistant#readme) · [上一公开版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.13.0-preview.10) · [历史版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases)

---

# 卫戍助手 0.13.0-preview.10 预览版

2026 年 12 月 19 日 · 上一个公开版本 **0.13.0-preview.9**

这次修复内置干员图鉴和离线流派说明中的站位错误，适用于国服卫戍协议「规程」当前规则 `V3_1_1`。

## 对局里要注意什么

- **铃兰**进入休整期时，普通只触发身前一格，精锐才触发身前两格。请把有「获得时」特质的干员放在对应位置。开局策略「御守之力」仍由你选择目标。
- **凛御银灰**的普通和精锐说明都补上了自身。战斗中，自己及身前一格符合谢拉格或灵巧条件的干员，叠层上限分别提高 75% 和 150%。这项修正沿用[国服 12 月 2 日的说明](https://ak.hypergryph.com/news/6239)。
- **另外八名干员**的图鉴明确写出「身前一格」，包括华法琳、阿米娅、塞雷娅、空弦、渡桥、旅骨、莎草和帕拉斯。普通、精锐分别核对，依据为[本期干员特质表](https://wiki.biligame.com/arknights/卫戍协议·规程·序列I/S.W.E.E.P.报告)。

## 打法订阅

[独立资料包](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/strategy-packs/V3_1_1/current.json)同期更新到修订 7。六炎新增陨星补迅捷的站位条件，铃兰二本叙补充了守线吃紧时如何选御守目标、六本找不到缪尔赛思时如何停刷。攻略参考四人终极模拟复盘，实际选择仍要看本局可用盟约、来牌和站位。

已安装 0.13.0-preview.9 的用户也可以单独收到这些打法，下载后下次启动助手生效。修复内置图鉴需要升级程序。程序和资料继续分别更新。

## 下载与升级

| 文件 | 用途 |
| --- | --- |
| [Windows x64 安装包](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.10/WeishuAssistant-0.13.0-preview.10-win-x64-setup.exe) | 退出旧助手后运行，安装后照常启动。 |
| [便携版 ZIP](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.10/WeishuAssistant-0.13.0-preview.10-win-x64-portable.zip) | 完整解压后运行 `启动助手.cmd`。 |
| [SHA-256 校验文件](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.10/SHA256SUMS.txt) | 核对两个下载文件。 |

**本版为普通更新。** 默认启动时校验版本并检查更新，后台每 30 分钟检查一次。安装包在后台下载校验，等游戏关闭后再提示，由你确认安装。

本次验证覆盖图鉴、模拟局面下的推荐和更新流程，未新增游戏实战或胜率校准结论。

**免费下载和使用，禁止售卖。** 分享或修改时请保留来源、协议与改动说明。详见[开发者协议](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/LICENSE.md)。

[完整功能介绍](https://github.com/agtyin-code/arknights-weishu-assistant#readme) · [上一公开版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.13.0-preview.9) · [历史版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases)

---

# 卫戍助手 0.13.0-preview.9 预览版

2026 年 12 月 11 日 · 上一个公开版本 **0.13.0-preview.8**

这次更新为流派与运营资料接入独立订阅。先升级一次助手，之后兼容当前游戏规则的新增打法和资料修订可以通过 JSON 更新，沿用原来的图鉴、流派与拿牌入口。

## 这次更新

- **打法资料可以独立更新。** 当前规则 `V3_1_1` 的资料使用独立版本号，从第 1 版开始，与助手版本号分别记录。
- **继续使用熟悉的入口。** 订阅资料进入原来的流派推荐与运营说明，不需要另装资料查看器。
- **日常只发资料。** 后续新增打法优先更新资料 JSON；没有新增或修订时跳过发布。游戏更新需要适配，或确认助手存在软件问题时，再发布程序版本。
- **保留已有功能。** 商店与悬赏信息、图鉴、推演详情、个人输出统计和战绩继续在原来的位置使用。

[当前规则资料](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/strategy-packs/V3_1_1/current.json)使用 GitHub 内容接口分发。资料包只包含声明的资料，不执行下载的脚本。

资料检查沿用启动时和默认每 30 分钟的检查节奏，受现有自动检查设置控制；开启自动下载时，助手在后台获取独立 JSON，不弹出安装提示。原「检查更新」在开启自动下载时也会检查资料，「下载更新」同样会触发获取。新资料在**下次启动助手后生效**。断网、包不适用或校验失败时，继续使用有效缓存或内置资料。

## 下载与升级

| 文件 | 用途 |
| --- | --- |
| [Windows x64 安装包](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.9/WeishuAssistant-0.13.0-preview.9-win-x64-setup.exe) | 退出旧助手后运行，安装后照常启动。 |
| [便携版 ZIP](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.9/WeishuAssistant-0.13.0-preview.9-win-x64-portable.zip) | 完整解压后运行 `启动助手.cmd`。 |
| [SHA-256 校验文件](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.9/SHA256SUMS.txt) | 核对两个下载文件。 |

**本版为普通更新。** 助手启动时校验本机版本并检查程序更新，运行期间默认每 30 分钟静默检查；可用安装包在后台下载和校验，等游戏关闭后提示，由你确认安装。只有明确标记为重大或安全更新并附有原因时，才允许局内提醒。

## 使用范围

资料版本与游戏规则分别匹配。当前资料针对 `V3_1_1`；游戏规则变化后，需要重新核对适用性。新增打法是运营参考，实际拿牌仍取决于本局策略、可用盟约、商店与阵容。

本版未新增关于零漏预测准确率的验证结论。沿用的经验粗估回放只有 **1 场对局**，12 个回合可估计，以 50% 为界对上了 10 轮是否零漏。中途已发生漏怪可以确认有漏，零漏需要完整结束计数。相关样本范围与遗漏机制仍可在原推演详情中核对。

**纯粹用爱发电，下载和使用都免费。** 分享和修改时请保留来源、协议与改动说明；原版、套壳版及基于本项目改出的成品均禁止售卖。[开发者协议](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/LICENSE.md)

[完整功能介绍](https://github.com/agtyin-code/arknights-weishu-assistant#readme) · [上一公开版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.13.0-preview.8) · [历史版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases)

---

# 卫戍助手 0.13.0-preview.8 预览版

2026 年 12 月 5 日 · 上一个公开版本 **0.12.0-preview.11**

**卫戍助手纯粹用爱发电，下载和使用都免费。** 欢迎提建议、修 bug，也欢迎用源码做自己的免费工具。分享时请保留来源和协议，注明改动。原版、套壳版和基于本项目改出来的成品均禁止售卖。作者保留依法追究违反协议、侵害作者权益行为的权利。[开发者协议](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/LICENSE.md)

## 下载助手

| 文件 | 用途 |
| --- | --- |
| [WeishuAssistant-0.13.0-preview.8-win-x64-setup.exe](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.8/WeishuAssistant-0.13.0-preview.8-win-x64-setup.exe) | Windows x64 安装包，安装后从桌面或开始菜单启动。 |
| [WeishuAssistant-0.13.0-preview.8-win-x64-portable.zip](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.8/WeishuAssistant-0.13.0-preview.8-win-x64-portable.zip) | 便携版，完整解压后运行 `启动助手.cmd`。 |
| [SHA256SUMS.txt](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.13.0-preview.8/SHA256SUMS.txt) | 下载文件的 SHA-256 校验表。 |

更新前先退出正在运行的卫戍助手，再运行安装包。适用于国服《明日方舟》PC 客户端和 Windows x64。

## 相比上一个公开版本的变化

### 接上 12 月 2 日更新后的卫戍

更新了客户端读取与本版干员、盟约、装备、策略和敌人资料。单人与多人对局中的商店、阵容、装备归属、队伍视角、战斗进度和 Boss 已上报个人伤害继续走同一助手入口。图鉴、流派路线和运营说明按当前规则查询。

### 商店和悬赏可以完整查看

- 已核对卡位的界面继续贴卡显示，买牌、刷新和中间留空后保留对应位置。
- 其他布局提供完整商品或悬赏列表，三选、六选里的每一项都能点开看。
- 悬赏详情列出选择费用、怪物资料、击倒奖励、生效场次和适用的候选路线。
- 免费装备与战术决策也可从现有「候选」信息入口查看顺序和内容，同名选项按位置区分。

### 经验粗估和推演依据能直接查看

准备阶段有记录时显示「经验粗估」，优先使用同模式、同回合的过往记录，缺少时参考本局此前已确认的普通回合，并进行加一平滑。点顶部统计区域可以进入分页详情，查看记录数量、来源、本局实际零漏占比，以及情景中的漏怪数和覆盖范围。

详情保留普攻对照、受支持技能与阵容情景粗估。阵容情景使用名义敌方倍率、已读准备态属性和当前支持的技能及效果，遗漏机制和操作时机仍会使漏怪数偏高或偏低。战斗中已经漏怪或确认零漏时，顶部显示本轮实况。

**这次经验粗估的回放验证只有 1 场对局。** 12 个回合能给出估算，以 50% 为界划分倾向（大于等于 50% 记为倾向零漏，低于 50% 记为倾向有漏），对上了 10 轮是否零漏。已发生漏怪的回合可以由中途观测确认有漏，零漏则用完整结束计数确认。后续仍需要更多独立对局验证，使用时可在详情中核对依据。

### 更新在后台准备

本版启动时会校验本机版本并检查更新，运行期间默认每 30 分钟静默检查一次。发现可用版本后，助手在后台下载并校验安装包。普通更新等游戏关闭后再提示，由你确认安装。

明确标记为重大或安全更新并附有原因时，才允许在局内提醒。**0.13.0-preview.8 属于普通更新。**

### 窗口更容易读和操作

主面板、顶部统计和详情按窗口空间排版，放大了统计文字与说明。推演详情支持小窗分页，隐藏开关、翻页和关闭入口各自保留。未核对的卡位布局通过列表查看。

「本局详情」补充实际玩家席位、生命、本人上场人数，以及采样至助手绘制的最近值、中位数和 P95。服务器上报等待另计。

### 本局与今日战绩可以保存

「战绩」入口会整理已经记录的首领个人输出、连续零漏、精锐同场等表现，提供本局和今日卡片，并支持导出 PNG。游戏关闭后仍可从助手等待页或「局面建议与离线图鉴」查看记录。

### 输出统计继续保留实际来源

Boss 个人占比按游戏上报的个人伤害除以首领总血量计算，结算保留最后一笔有效报告。缺报玩家保留待读取状态。普通防守输出占比使用本方本轮干员的已读输出合计。

[完整功能介绍](https://github.com/agtyin-code/arknights-weishu-assistant#readme) · [上一公开版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.12.0-preview.11) · [历史版本](https://github.com/agtyin-code/arknights-weishu-assistant/releases)

---

# 卫戍助手 0.12.0-preview.11

**卫戍助手纯粹用爱发电，下载和使用都免费。** 欢迎提建议、修 bug，也欢迎拿源码做自己的免费工具。原版、套壳版和基于本项目改出来的成品均禁止售卖。作者保留依法追究违反协议、侵害作者权益行为的权利。[开发者协议](https://github.com/agtyin-code/arknights-weishu-assistant/blob/main/LICENSE.md)

## 下载助手

[点击直接下载 Windows x64 安装包](https://github.com/agtyin-code/arknights-weishu-assistant/releases/download/v0.12.0-preview.11/WeishuAssistant-0.12.0-preview.11-win-x64-setup.exe)

适用于《明日方舟》PC 端。更新前先退出卫戍助手，再运行新安装包。

## 这次更新了什么

与上一个 GitHub 版本 **0.12.0-preview.7** 相比，这次集中修了商店提示、跨回合操作和输出统计。

### 商店里的提示补回来了

- 补上联机绝境模拟的四槽、五槽和六槽商店布局。卡牌上方的提示，以及升级、冻结、刷新的提示都会按对应卡位显示。
- 商店刷新、买牌后优先更新推荐，减少等提示重新出现的时间。

### 选好的流派能接着用

- 同一局过回合时保留手动选择的流派，短暂切换页面后可以继续原来的运营。
- 站位建议放大字号，调整位置、朝向和对应收益分行显示，翻页按钮也一起放大。
- 全屏下游戏隐藏系统鼠标时，鼠标移到助手按钮上会显示指针，方便点选和查看悬浮介绍。

### Boss 个人输出更新更及时

- 按每位玩家的累计 Boss 伤害除以 Boss 总血量计算占比，在原来的左右统计框中显示。
- Boss 战每次采样后的等待缩短到 200 毫秒，界面每 100 毫秒检查新记录。个人伤害新记录到达后直接更新输出框。
- 进入结算时保留同一局、同一回合、同一首领的最后一次个人读数，并标注「上次读数」。
- 个人数字跟随游戏已上报的伤害记录更新。首领血条先变、个人记录后到时，面板在收到记录的那一刻更新。

## 本次验证

- 通过 307 项回归测试。
- 用已保存的真实对局回放验证了联机四槽、五槽、六槽商店的卡牌与经济提示。
- 用真实 Boss 战记录验证了个人占比计算、快速显示和结算后的最后读数。此次验证使用已保存的对局记录。

安装包 SHA-256 为 `2eb0a6e542f0d7dfeeb1da66843aa0d061dabec18d2390f574dc93424b1d9e21`。

此前版本见 [0.12.0-preview.7 更新说明](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.12.0-preview.7) 和 [0.11.6 更新说明](https://github.com/agtyin-code/arknights-weishu-assistant/releases/tag/v0.11.6-preview.1)。

---

# 卫戍助手 0.11.5 预览版

**纯粹用爱发电，免费下载。** 欢迎提建议、修 bug，或者用源码做自己的免费工具。原版、套壳和改出来的成品都不能收费卖。对在中国大陆境内发生的、违反协议并侵害作者权益的行为，作者保留依法追究和起诉的权利。完整条款见[开发者协议](LICENSE.md)。

## 下载哪个文件

| 文件 | 怎么用 |
| --- | --- |
| `WeishuAssistant-0.11.5-win-x64-setup.exe` | 第一次用下这个。双击安装，再从开始菜单打开「卫戍助手」。 |
| `WeishuAssistant-0.11.5-win-x64-portable.zip` | 想用便携版就下这个。完整解压，双击 `启动助手.cmd`。 |
| `WeishuAssistant-0.11.5-source.zip` | 源码。想看推荐怎么算、想改东西就下这个。 |
| `LICENSE.md` | 开发者协议。 |
| `SHA256SUMS.txt` | 用来核对下载文件的 SHA-256。 |

适用于 **Windows x64** 和明日方舟 PC 客户端。打开助手后按 Windows 提示授权，然后开游戏进卫戍。更新前先退出助手，再运行新安装包。

## 进游戏后去哪找

- 忘了装备的三连效果，点左上角那本书。 [卫戍内置图鉴](README.md#卫戍内置图鉴)
- 不知道现在这本该买谁，看左边的「流派与拿牌」。 [商店拿牌提示](README.md#商店拿牌提示) · [1到6本运营一图流](README.md#1到6本运营一图流)
- 想查人怎么摆、谁缺装备，从「站位 / 装备」进去。 [地图站位建议](README.md#地图站位建议) · [八人装备图](README.md#八人装备图)
- 想看看这波能不能接住，读游戏顶部的零漏率，按 `W` 查怪。 [战前胜率和漏怪预测](README.md#战前胜率和漏怪预测) · [怪物图鉴与敌情](README.md#怪物图鉴与敌情)
- 三选、六选悬赏时，推荐分直接写在悬赏卡上方。 [悬赏推荐指数](README.md#悬赏推荐指数)

![一到六本运营一图流](docs/images/route-roadmap.png)

其他功能和截图见[项目首页](README.md)。
