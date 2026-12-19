# nonebot-plugin-animewifex

> 二次元老婆 · NoneBot2 插件套件 —— 完整版 + 精简版（Lite）
>
> 由 AstrBot 插件 [astrbot_plugin_animewifex](https://github.com/monbed/astrbot_plugin_animewifex) 移植而来。

群聊里的「二次元老婆」玩法：每天抽一位二次元老婆，支持**牛老婆 / 换老婆 / 交换老婆**等互动。
本仓库提供两个功能不同的版本，按群风格挑一个装。

**作者**：xiaoyaoyo23333（移植）、 MiniMax Code（AI 辅助移植与维护） 、monbed（原作者）
**仓库**：https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex

> 另有一个**独立仓库**的 Gacha 分支，在 Lite 版基础上加了「十连抽老婆」卡池玩法、
> 「收集进度」「出货记录」「up on 整部作品加权」：
> [xiaoyaoyo23333/nonebot_plugin_animewifex_gacha](https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex_gacha)

---

## 目录

- [快速开始](#快速开始)
- [两个版本怎么选](#两个版本怎么选)
- [指令](#指令)
- [玩法](#玩法)
- [配置](#配置)
- [特性](#特性)
- [常见问题](#常见问题)
- [兼容环境](#兼容环境)
- [Windows 注意事项](#windows-注意事项)
- [目录结构](#目录结构)
- [致谢](#致谢)

---

## 快速开始

**1. 装**

```bash
# 完整版
nb-cli plugin install ./nonebot_plugin_animewifex

# 或 Lite 版
nb-cli plugin install ./nonebot_plugin_animewifex_lite
```

也可以把插件目录复制到 `src/plugins/` 下再启动 NoneBot2。

> 目录名必须以 `nonebot_plugin_` 开头，`nb-cli` 才能管理它。

依赖 `nonebot2`（自带）；Windows 上建议 `pip install tzdata`（见下方注意事项）。

**2. 放图**

两个版本都是**纯本地模式**，不联网取图。图片放进对应数据目录：

```text
data/animewifex/img/wife/        ← 完整版
data/animewifex_lite/img/wife/   ← Lite 版
├── 轻小说!明日香.jpg
├── 英雄联盟!阿卡丽.jpg
└── 明日香.jpg
```

**图库来源（或自备）：**
 本插件配套图库：<https://github.com/xiaoyaoyo23333/animewifex_repo_x-ver>

下载后放进 `<数据目录>/img/wife/` 即可。本地图库优先级最高。

- 文件名按 `作品名!角色名.jpg` 命名，机器人会播报「来自《作品名》的角色名」；
  没有 `!` 就只报角色名。
- 增删图**不用重启**。

**3. 配**

默认配置直接能用。想改数据目录或关掉回复延迟：

```dotenv
ANIMEWIFEX_DATA_DIR=D:/nonebot-bot/data/animewifex
ANIMEWIFEX_REPLY_DELAY_MAX=0
```

Lite 版把前缀换成 `ANIMEWIFEX_LITE_`。改完**重启 nb**。

**4. 试**

```
群友：抽老婆
Bot ：小明，你今天的老婆是来自《轻小说》的明日香，请好好珍惜哦~ [图片]
```

只在群聊生效，私聊不触发。命令必须**整条发**（见下方「指令是严格匹配的」）。

---

## 两个版本怎么选

| | **完整版** | **Lite 版** |
| --- | --- | --- |
| 包名 | `nonebot_plugin_animewifex` | `nonebot_plugin_animewifex_lite` |
| 配置前缀 | `ANIMEWIFEX_` | `ANIMEWIFEX_LITE_` |
| 默认数据目录 | `data/animewifex` | `data/animewifex_lite` |
| 指令数 | **12** | **4** |
| 抽老婆 / 查老婆 / 换老婆 | ✅ | ✅ |
| 牛老婆 / 重置牛 / NTR 开关 | ✅ | ❌ |
| 重置换（失败禁言） | ✅ | ❌ |
| 交换老婆（发起 / 同意 / 拒绝 / 查看） | ✅ | ❌ |
| 管理员命令 | ✅ | ❌ |

- 想要热闹的全套玩法 → **完整版**
- 只想要「每天抽一个 + 抽腻了换一个」，不想有人被抢老婆 / 被禁言 → **Lite 版**

两者配置前缀与数据目录完全隔离，可以同时装在一个 NoneBot2 实例里；
但**指令名相同**，默认会各答一遍。同一实例请**只启用其中一个**，
或给其中一个设 `*_BLOCK_OTHER_PLUGINS=true` 独占。

---

## 指令

### 完整版

| 指令 | 作用 | 限制 |
| --- | --- | --- |
| `抽老婆` | 抽今天的老婆 | 每天一次，当天不再变 |
| `查老婆 [@用户]` / `查老婆 昵称` | 查自己或别人的老婆 | — |
| `换老婆` | 丢弃当前老婆重抽 | 每天 3 次 |
| `牛老婆 @用户` | 有概率抢走别人的老婆 | 默认 20%；每天 3 次 |
| `重置牛 @用户` | 重置牛的次数 | 失败被禁言 300 秒 |
| `重置换 @用户` | 重置换老婆的次数 | 失败被禁言 300 秒 |
| `交换老婆 @用户` | 向别人发起交换请求 | 每天 2 次 |
| `同意交换 @发起者` | 同意交换请求 | — |
| `拒绝交换 @发起者` | 拒绝交换请求 | — |
| `查看交换请求` | 查看当前交换请求 | — |
| `切换ntr开关状态` | 开启 / 关闭牛老婆功能 | 仅管理员 |
| `老婆帮助` | 列出全部命令 | — |

> `切换NTR开关状态` 是 `切换ntr开关状态` 的大小写别名，两个都认。

### Lite 版

| 指令 | 作用 | 限制 |
| --- | --- | --- |
| `抽老婆` | 抽今天的老婆 | 每天一次，当天不再变 |
| `查老婆 [@用户]` / `查老婆 昵称` | 查自己或别人的老婆 | — |
| `换老婆` | 丢弃当前老婆重抽 | 每天 3 次 |
| `老婆帮助` | 列出全部命令 | — |

> 「十连抽老婆」「收集进度」「出货记录」「up on」等玩法在
> [Gacha 分支](https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex_gacha) 里。

### 指令是严格匹配的

只接受「命令」本身，或「命令 + 空格 + 参数」：

| 消息 | 响应 |
| --- | --- |
| `换老婆` / `查老婆 明日香` / `牛老婆 @某人` | ✅ |
| `帮我换老婆` / `换老婆啊` / `xxxx换老婆xxxx` / `换老婆。` | ❌ |

聊天里随口提到「换老婆」不会误触发。

---

## 玩法

### 抽老婆 / 查老婆 / 换老婆

```
小明：抽老婆
Bot ：小明，你今天的老婆是来自《轻小说》的明日香，请好好珍惜哦~ [图片]

小明：查老婆
Bot ：小明的老婆是来自《轻小说》的明日香，羡慕吗？ [图片]

小明：查老婆 @小红
Bot ：小红的老婆是来自《英雄联盟》的阿卡丽，羡慕吗？ [图片]
```

一整天再发 `抽老婆` 返回同一个人（幂等）。
`换老婆` 每天 3 次，丢弃当前老婆重抽。

### 牛老婆（概率玩法）

```
小明：牛老婆 @小红
Bot ：小明，牛老婆成功！老婆已归你所有，恭喜恭喜~

小明：牛老婆 @小红
Bot ：小明，很遗憾，牛失败了！你今天还可以再试2次~
```

默认 **20%** 概率成功，每天 3 次上限。
管理员可以用 `切换ntr开关状态` 给整个群关掉这玩法。

### 交换老婆

```
小明：交换老婆 @小红
Bot ：小明 想和 @小红 交换老婆啦！请对方用"同意交换 @发起者"或"拒绝交换 @发起者"来回应~

小红：同意交换 @小明
Bot ：交换成功！你们的老婆已经互换啦，祝幸福~

小红：拒绝交换 @小明
Bot ：@小明，对方婉拒了你的交换请求，下次加油吧~
```

发起方每天 2 次上限，对方不回应就一直挂着（跨天自动失效）。

### 重置换（带赌博）

```
小明：重置换 @小红
Bot ：小明，重置换失败，被禁言300秒，下次记得再接再厉哦~
```

普通用户 30% 成功率，失败禁言 300 秒；每天 3 次重置机会。
管理员操作**必定成功**，不会禁言。

### 拟人化回复延迟

机器人不会收到指令就秒回：**每一条回复**在发出前都会随机等 2～8 秒，
模拟真人「看到消息 → 打字 → 发送」的过程。

- 区间内每次都是随机取值，节奏不会固定得像个机器人。
- 一条指令要回多条消息时，**每条各自等一次**，总等待会久一点。
- 嫌慢就把上限设成 `0`（`ANIMEWIFEX_REPLY_DELAY_MAX=0`）恢复秒回；
  只想短一点就把两个值一起调小。
- 延迟只影响「什么时候发」，不影响消息内容与玩法结果。

---

## 配置

在 `.env` 或系统环境变量里配置。完整版前缀 `ANIMEWIFEX_`：

```dotenv
ANIMEWIFEX_ADMINS=["123456789"]      # 管理员 QQ 号列表
ANIMEWIFEX_NEED_PREFIX=false         # 是否需要命令前缀触发
ANIMEWIFEX_NTR_MAX=3                 # 每日牛老婆次数
ANIMEWIFEX_NTR_POSSIBILITY=0.2       # 牛老婆成功率
ANIMEWIFEX_CHANGE_MAX_PER_DAY=3      # 每日换老婆次数
ANIMEWIFEX_SWAP_MAX_PER_DAY=2        # 每日交换请求次数
ANIMEWIFEX_RESET_MAX_USES_PER_DAY=3  # 每日重置机会次数
ANIMEWIFEX_RESET_SUCCESS_RATE=0.3    # 重置成功率
ANIMEWIFEX_RESET_MUTE_DURATION=300   # 重置失败禁言秒数
ANIMEWIFEX_REPLY_DELAY_MIN=2         # 回复前的随机延迟下限（秒）
ANIMEWIFEX_REPLY_DELAY_MAX=8         # 回复前的随机延迟上限（秒）；设 0 即关闭延迟
ANIMEWIFEX_TIMEZONE=Asia/Shanghai    # 判定「今天」的时区
ANIMEWIFEX_COMMAND_PRIORITY=0        # 匹配器优先级，越小越先执行
ANIMEWIFEX_BLOCK_OTHER_PLUGINS=false # 是否独占本插件命令
ANIMEWIFEX_DATA_DIR=                 # 数据目录，留空则用 <data_dir>/animewifex
```

Lite 版前缀 `ANIMEWIFEX_LITE_`，只有其中一部分：

```dotenv
ANIMEWIFEX_LITE_NEED_PREFIX=false          # 是否需要命令前缀触发
ANIMEWIFEX_LITE_CHANGE_MAX_PER_DAY=3       # 每日换老婆次数
ANIMEWIFEX_LITE_REPLY_DELAY_MIN=2          # 回复前的随机延迟下限（秒）
ANIMEWIFEX_LITE_REPLY_DELAY_MAX=8          # 回复前的随机延迟上限（秒）；设 0 即关闭延迟
ANIMEWIFEX_LITE_TIMEZONE=Asia/Shanghai     # 判定「今天」的时区
ANIMEWIFEX_LITE_COMMAND_PRIORITY=0         # 匹配器优先级，越小越先执行
ANIMEWIFEX_LITE_BLOCK_OTHER_PLUGINS=false  # 是否独占本插件命令
ANIMEWIFEX_LITE_DATA_DIR=                  # 数据目录，留空则用 <data_dir>/animewifex_lite
```

常见调法：

| 想要的效果 | 配置 |
| --- | --- |
| 娱乐群，放开牛 | `ANIMEWIFEX_NTR_POSSIBILITY=0.8` + `ANIMEWIFEX_NTR_MAX=10` |
| 禁止赌博 / 禁言太狠 | `ANIMEWIFEX_RESET_SUCCESS_RATE=1.0`（必成）或 `ANIMEWIFEX_RESET_MUTE_DURATION=0`（失败无痛） |
| 熊孩子群 | `ANIMEWIFEX_CHANGE_MAX_PER_DAY=10` + `ANIMEWIFEX_SWAP_MAX_PER_DAY=5` |
| 不想等待、恢复秒回 | `ANIMEWIFEX_REPLY_DELAY_MAX=0` |
| 等待短一点 | `ANIMEWIFEX_REPLY_DELAY_MIN=1` `ANIMEWIFEX_REPLY_DELAY_MAX=3` |

> 配置优先级：默认值 < NoneBot2 插件配置机制 < `.env` 的 `ANIMEWIFEX_*` < 环境变量的 `ANIMEWIFEX_*`。
> 这里显式实现了前缀读取，因为 NoneBot2 的 `get_plugin_config` 按字段名直接读环境变量
> （如 `DATA_DIR`），既没有插件前缀，也会被全局同名配置项干扰。

---

## 特性

| 特性 | 说明 |
| --- | --- |
| 每日重置 | 次数记录、交换请求跨天自动失效，零点后定时清理 |
| 并发安全 | 每群一把锁，连刷指令突破不了每日上限 |
| 数据可靠 | JSON 原子写入（临时文件 + 替换）；文件损坏时降级加载并记日志，不拖垮插件 |
| 零网络依赖 | 纯本地图库，不请求外部图床 |
| 跨版本兼容 | NoneBot2 2.2 ~ 2.5 通用 |
| 不抢别人消息 | 严格指令匹配 + `block=False`，与其它插件互不干扰 |
| 拟人化回复 | 每条回复随机延迟 2-8 秒才发出，不秒回；上限设 0 可关闭 |

---

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 指令没反应 | 必须在群里发（私聊不触发）；开了 `NEED_PREFIX` 就得用 `/抽老婆` |
| 同一个指令被回了两遍 | 想要独占就把 `ANIMEWIFEX_BLOCK_OTHER_PLUGINS=true`；想共存就保持默认 `false` |
| 某条命令单独没反应、日志显示 `module=` 别的插件 | 优先级被对方 `block` 抢走了，保持 `ANIMEWIFEX_COMMAND_PRIORITY=0`（默认） |
| 抽不出图 | 图库为空会记一条 warning；先往 `img/wife/` 放两张本地图验证链路 |
| 数据好像清零了 | 检查 NoneBot2 的启动 CWD，建议 `ANIMEWIFEX_DATA_DIR` 写绝对路径 |
| 插件加载报错 / 时区相关异常 | `pip install tzdata`（Windows 上必需） |
| 文案不报作品名 | 图库文件名去掉 `!` 前缀即可 |
| 能用 QQ 官方接口吗 | ❌ 不行，本仓库只支持 OneBot V11 / V12；需要官方接口请用 [Gacha 分支](https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex_gacha) |

---

## 兼容环境

| NoneBot2 | OneBot 适配器 | pydantic | 结果 |
| --- | --- | --- | --- |
| 2.4.2 | 2.4.6 | 2.13 | ✅ 完整版 44 项 / Lite 70 项测试通过 |
| 2.4.2 | 2.4.3 | 2.13 | ✅ 完整版 44 项 / Lite 70 项测试通过 |
| 2.5.0 | 2.4.6 | 2.13 | ✅ 完整版 44 项 / Lite 70 项测试通过 |

Windows 11 23H2 + Python 3.11.9 实测无差异：插件源码按 Python 3.9+ 语法编写，
未使用 3.12 独有特性。

### 兼容性实现方式

插件通过「能力探测 + 逐级回退」的方式编写，不绑定任何特定 NoneBot2 / 适配器版本：

| 能力 | 处理方式 |
| --- | --- |
| bot / event 获取 | 一律用依赖注入（`bot: Bot, event: Event`），不碰 `matcher.bot` / `matcher.event`——后者在 2.4+ 已不存在 |
| 机器人自身账号 | `bot.self_id`，不依赖 `Event.get_self_id()`（2.4+ 已移除） |
| 群聊判定 | `get_session_type()` → 事件 `message_type` 字段 → `group_id` 属性 |
| 发送者昵称 | `get_user_name()` → `sender.card` / `sender.nickname` → `member.card` / `user.display_name` |
| 消息段构造 | 从事件取适配器的消息段类再调其 `text()` / `at()` / `image()`，缺失则按标准字段直接构造 |
| @ 目标解析 | 按 `segment.type == "at"` + `data["qq"]` 解析，不使用适配器特有的 `is_at()` |
| 禁言 | 依次尝试 `bot.set_group_ban()` / `call_api("set_group_ban")` / `call_api("group_ban")` |
| pydantic | 同时兼容 v1（`__fields__` / `parse_obj_as` / `.copy()`）与 v2（`model_fields` / `TypeAdapter` / `model_copy()`） |

经实测：**NoneBot2 2.4.2 与 2.5.0 的核心 `Event` / `Matcher` / `MessageSegment` API 形状完全一致**，
均已移除上述便捷方法，因此当前实现对两个版本通用；更早的 2.2 / 2.3 因保留了这些方法，
会走回退链的第一级，同样可用。

---

## Windows 注意事项

| 事项 | 说明 |
| --- | --- |
| **时区数据（tzdata）** | Windows 的 Python 默认不带 IANA 时区库。未安装时插件不会崩溃，会退化为固定 UTC+8——默认时区本就是东八区，「今天」的判断依然正确；但若把 `ANIMEWIFEX_TIMEZONE` 改成其他时区（如 `America/New_York` 涉及夏令时的时区），务必 `pip install tzdata`。也可直接用 `TZ=Asia/Shanghai` 指定（NoneBot2 自身不读取 `TZ`） |
| **数据目录是相对路径** | 默认的 `data/animewifex` 相对于 **NoneBot2 的启动目录（CWD）**。用计划任务 / NSSM / 快捷方式启动时 CWD 不是项目根目录，数据会落到别处。建议在 `.env` 里显式写绝对路径：`ANIMEWIFEX_DATA_DIR=D:/nonebot-bot/data/animewifex` |
| **本地图库文件名** | 支持中文与 `!`、`空格` 等字符（`作品名!角色名.jpg`），读取与路径校验均按 UTF-8 处理 |

---

## 目录结构

```text
.
├── nonebot_plugin_animewifex/        # 完整版插件
│   ├── __init__.py                   #   主逻辑 + 消息分发
│   ├── config.py                     #   配置（pydantic）
│   ├── storage.py                    #   JSON 持久化与校验
│   ├── metadata.json                 #   NoneBot2 插件元数据
│   └── README.md                     #   详细文档
├── nonebot_plugin_animewifex_lite/   # Lite 版插件
│   └── ...
├── smoke_test.py                     # 完整版功能测试
└── smoke_test_lite.py                # Lite 版功能测试
```

---

## 致谢

- 原作者 monbed：上游 AstrBot 插件 [astrbot_plugin_animewifex](https://github.com/monbed/astrbot_plugin_animewifex)
- 原版思路：[astrbot_plugin_AW](https://github.com/zgojin/astrbot_plugin_AW)
- AI 辅助移植与维护：MiniMax Code（[本仓库](https://github.com/xiaoyaoyo23333/nonebot_plugin_animewifex)）

## License

MIT
