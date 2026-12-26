# douyin-growth-toolkit

抖音的生意增长七种武器和量天尺

这是一个通用的抖音品星爆单工具，不只给 Claude 用：ChatGPT、Codex、WorkBuddy、豆包等 AI 都能装。

写抖音／巨量生态方案时，先用「量天尺」（全链路验收法）按比稿五步搭方案骨架和验收条款，再按客户卡在链路的哪一段，取用洞察购因、人群蓄水、素材供给、竞价放量、搜索承接的方法。

## 里面有什么

- **量天尺（全链路验收法）v1.0 试点版**：第零关、六道关、投前登记八项、三级证据、问责六条、按生意类型选入口、小预算三步版；配套比稿五步和客户必问三句。
- **七种武器**：洗选、阈值、前置、购因、两轮、排产、框架，加上「校准」，每一件的框架、起步阈值、排期和用的时候要小心的地方。
- **平台事实与适用边界**：2026 年 12 月对照巨量引擎、巨量星图、抖音电商学习中心公开文档核对过的口径，以及没核到的清单。

## 仓库里的文件

- `douyin-growth-toolkit.skill`：打包好的 skill，Claude、ChatGPT 上传用。
- `douyin-growth-toolkit.zip`：同样的内容，`SKILL.md` 在压缩包最外层，WorkBuddy、豆包上传用。
- `douyin-growth-toolkit-full.md`：单文件版，给没有技能功能的 AI 用。
- `SKILL.md`：主干，每次都会读。比稿五步、量天尺、落到方案里、引用纪律，以及一张文件地图。
- `references/`：按链路段拆开的各家打法、平台事实和验证记录，用到哪一段读哪一个。

## 怎么装

下面是 2026 年 12 月查到的做法。各家界面改得快，按钮名以你看到的为准。

| 工具 | 用哪个文件 | 入口 |
|---|---|---|
| Claude（网页、桌面端） | `douyin-growth-toolkit.skill` | Plugins 页 › Add › Upload plugin |
| Claude Code | 整个仓库 | 克隆到 `~/.claude/skills/douyin-growth-toolkit` |
| ChatGPT（Business、Enterprise、Edu） | `douyin-growth-toolkit.skill` | Plugins › Skills › Add › Upload from your computer |
| ChatGPT（Free、Plus、Pro） | `douyin-growth-toolkit-full.md` | 新建 Project，把文件加进项目资料 |
| Codex | 整个仓库 | 克隆到 `~/.agents/skills/douyin-growth-toolkit` |
| WorkBuddy | `douyin-growth-toolkit.zip` | 专家·技能·连接器 › 技能 › + 添加技能 › 上传技能 |
| 豆包工作 | `douyin-growth-toolkit.zip` | 技能页 › 上传技能 |
| 豆包 App 和其他没有技能功能的 AI | `douyin-growth-toolkit-full.md` | 把文件发给它，或放进智能体的资料 |

### Claude

1. 下载 `douyin-growth-toolkit.skill`。
2. 打开 claude.ai 的 Plugins 页，点 Add，再点 Upload plugin，选这个文件。
3. 个人版需要在 Settings › Capabilities 里打开 Code execution and file creation。

Claude Code：把本仓库克隆成 `~/.claude/skills/douyin-growth-toolkit`（个人），或项目里的 `.claude/skills/douyin-growth-toolkit`。

### ChatGPT 和 Codex

1. Business、Enterprise、Edu：侧边栏 Plugins › Skills › Add › Upload from your computer，选 `douyin-growth-toolkit.skill`。用的时候输入 `@` 选它。
2. Free、Plus、Pro：目前不能上传技能。新建一个 Project，把 `douyin-growth-toolkit-full.md` 加进项目资料，在项目说明里写一句「写抖音方案时按这个文件的方法做」。
3. Codex：把本仓库克隆成 `~/.agents/skills/douyin-growth-toolkit`，用的时候输入 `$` 或 `/skills` 选它。

哪些套餐能上传技能，来自第三方教程；OpenAI 的文档只写了技能可以在桌面端、Codex CLI 和 IDE 插件里用。

### WorkBuddy

1. 下载 `douyin-growth-toolkit.zip`。
2. 左侧栏「专家·技能·连接器」› 顶部「技能」› 「+ 添加技能」› 「上传技能」，把压缩包拖进「导入技能」弹窗。
3. 也可以把本仓库地址发给 WorkBuddy，说「安装这个 skill」。
4. 手动装：解压后把文件夹放到 `~/.workbuddy/skills/douyin-growth-toolkit/`，开一个新对话。

### 豆包

1. 豆包工作（电脑端）：在技能页点「上传技能」，选 `douyin-growth-toolkit.zip`，或解压后的文件夹。文件夹里要有 `SKILL.md`。
2. 豆包 App、网页版的普通对话没有技能功能：把 `douyin-growth-toolkit-full.md` 作为文件发给它，再说要写的方案；常用的话，建一个智能体，把这个文件放进它的资料。

### 其他 AI

支持 `SKILL.md` 的工具（Cursor、Trae 等）按它自己的技能目录放这个文件夹。不支持的，用 `douyin-growth-toolkit-full.md`。

官方说明：[Claude](https://claude.com/docs/skills/how-to)、[Claude Code](https://code.claude.com/docs/en/skills)、[ChatGPT 与 Codex](https://learn.chatgpt.com/docs/build-skills)、[豆包工作](https://www.doubao.com/work/docs/zh-cn/articles/081010973544-skills)。WorkBuddy 的步骤来自[社区教程](https://developer.cloud.tencent.com/article/2813417)。

## 怎么用

直接说要写的方案，比如「用量天尺，给一个零食礼盒品牌写年货节抖音方案，预算有限，直播间缺素材」。Claude 里也可以输入 `/` 选 douyin-growth-toolkit。

## 说明

- 方法整理自 2026 年 12 月一场抖音服务商沙龙上 8 家服务商的分享。公开版隐去了各家公司名、案例数字和客户品牌名，用「洗选方」「阈值方」这样的叫法指代讲这件武器的那家。
- 这是试点版：七件武器来自服务商自述的成功案例，六道关的组合还没有在真实客户身上完整跑过。
- 平台的产品名称、入口和口径变得快，写进方案之前请核对现行规则。
- 内容是个人整理，不代表任何公司的立场。
