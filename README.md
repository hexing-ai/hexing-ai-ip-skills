<h1 align="center">IP 定位顾问</h1>

<p align="center"><strong>从你做过的事里，找到一个能一直拍下去的方向。</strong></p>

<p align="center">给短视频创作者的中文 Agent Skill。一次聊一个问题，最后交付一份七部分的账号定位报告。</p>

<p align="center">
  <a href="https://hexing-ai.github.io/hexing-ai-ip-skills/"><strong>试一次选题 ↗</strong></a> ·
  <a href="./examples/home-baking.md"><strong>看完整报告</strong></a> ·
  <a href="#开始访谈"><strong>开始访谈</strong></a>
</p>

<p align="center">
  <a href="https://hexing-ai.github.io/hexing-ai-ip-skills/"><img src="./assets/banner.png" width="640" alt="hexing-ai-ip-skills，个人 IP 与内容创作技能集。点击体验选题案例。" /></a>
</p>

<p align="center">
  <a href="https://github.com/hexing-ai/hexing-ai-ip-skills/releases/latest">下载最新版</a> ·
  <a href="./skills/ip-brief-self/SKILL.md">技能原文</a> ·
  <a href="./LICENSE">CC BY-NC-SA 4.0</a>
</p>

## 一句话，能不能拍成一条视频？

| 访谈前 | 访谈后 |
| --- | --- |
| 我在家做了快四年烘焙，想开个账号。 | 给爸妈做生日蛋糕，糖一减就塌。我试了几炉，把改过的地方摊开给你看。 |
| **知道自己会什么。** | **知道拍给谁、讲哪件事、镜头里放什么。** |

中间的转折，来自顾问追问的一句话。

> **邻居来找你做蛋糕时，最常提什么要求？** 比如，给长辈吃想少放点糖，或是孩子点名要个小恐龙造型。

聊到这里，创作者才想起，自己为了解决“少放糖又不干不塌”这个问题，反复改过配方和打发程度。**最值得拍的，可能就是那几炉没做好的蛋糕。**

[亲自选一次题，看看手头的素材会怎样改变选择 →](https://hexing-ai.github.io/hexing-ai-ip-skills/)　[阅读案例来源](./skills/ip-brief-self/references/interview-guide.md)

## 开始访谈

**用普通 AI 聊天工具**　[下载聊天版 Markdown](https://github.com/hexing-ai/hexing-ai-ip-skills/releases/latest/download/ip-brief-self-chat.md)，把这一个文件上传给能读 Markdown 长文的 AI，然后发送下方的开场白。

**用 Codex、Claude Code 或 Cursor**　在项目目录运行以下命令。使用 [Skills CLI](https://github.com/vercel-labs/skills) 需要 Node.js 22.20 或更新版本。

```bash
npx skills add hexing-ai/hexing-ai-ip-skills --skill ip-brief-self
```

<details>
<summary>其他安装方式 · Claude Code 插件市场 / 手动安装</summary>

**Claude Code 插件市场**　依次添加市场、安装插件。

```text
/plugin marketplace add hexing-ai/hexing-ai-ip-skills
```

```text
/plugin install ip-brief-self@hexing-ai-ip-skills
```

运行 `/reload-plugins` 或重启 Claude Code，再输入 `/ip-brief-self:ip-brief-self`。

**手动安装**　[下载技能 ZIP](https://github.com/hexing-ai/hexing-ai-ip-skills/releases/latest/download/ip-brief-self.zip) 并解压，把整个 `ip-brief-self` 文件夹放进下列目录，保留 `SKILL.md`、`references/` 和 `LICENSE`。

| 工具 | 当前项目 | 所有项目 |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |

</details>

### 第一句怎么说

上传聊天版文件，或安装技能后在项目里新开对话。试着这样说，使用 Codex 时可以在开头加上 `$ip-brief-self`。

```text
请按 IP 定位顾问的访谈流程帮我选一个短视频方向。我觉得自己挺普通的，先从我的经历聊起吧。
```

第一轮你应该只收到**一个问题和 2–4 个回答示例**。不需要提前写好个人简介，也不必每一题都能答上来。

| 你现在的情况 | 可以接着这样说 | 顾问会帮你做什么 |
| --- | --- | --- |
| 有几个想法 | “我做过招聘，也在家烤了几年蛋糕。两个都想拍。” | 分别聊透，再比较观众的需求、素材和拍摄条件，推荐一个主方向。 |
| 已经选好了 | “只聊家庭烘焙。我想知道第一批视频拍给谁看。” | 沿着这个方向核对你解决过的问题，找出最值得先服务的一类人。 |

## 顾问怎么判断

**具体的人 × 被想起的瞬间 × 你能提供的独特价值**

回到烘焙的例子。小岚下周要给爸爸过生日，昨天烤的蛋糕放凉就塌了。她此刻最想看到的，是一个也烤塌过的人翻开笔记，指给她看下一炉能先改哪一步。

[![IP 定位顾问从梳理经历、比较候选方向、确认主方向到交付报告的四个阶段，点击放大](./assets/ip-brief-overview.png)](./assets/ip-brief-overview.png)

还在探索时，顾问会比较 2–3 个方向，解释为什么优先选其中一个。你确认后，它会按[报告模板](./skills/ip-brief-self/references/report-template.md)核对六项条件，交付一份报告。

**照片由你决定。** 定稿前会单独询问一次，供出镜风格参考。直接回答「不发」就能继续聊声音、动作和现场画面。上传前请确认所用 AI 工具的隐私设置，避免提供敏感信息。

[阅读判断框架](./skills/ip-brief-self/references/positioning-framework.md) · [放大查看全景图](./assets/ip-brief-overview.png)

## 翻开这份报告

点左栏可以跳到[家庭烘焙示例](./examples/home-baking.md)的对应章节。人物和情境用于演示。

| 报告章节 | 能带到拍摄现场的决定 |
| --- | --- |
| [一 · 账号定位](./examples/home-baking.md#一你的账号定位) | 先帮人看懂失败的那一炉。接单是另一件事。 |
| [二 · 核心观众](./examples/home-baking.md#二具体的人) | 用六个维度写清小岚的处境。她会暂停看打蛋头上的弯钩。 |
| [三 · 栏目与选题](./examples/home-baking.md#三长期栏目与示范选题) | 规划 3 个栏目。拆卡点、破误区、给案例、答顾虑，每类 2–3 题，共 **8–12 条示范选题**。 |
| [四 · 人设与边界](./examples/home-baking.md#四视觉人设与内在人设) | 做一个先试过几炉的同路人。不承诺照着做就一定成功。 |
| [五 · 镜头里的你](./examples/home-baking.md#五怎么在视频里体现人设) | 笔尖从原来的用量移到新用量，停一下，让人看清。 |
| [六 · 拍法与风格](./examples/home-baking.md#六呈现形式与风格) | 一个人在厨房固定机位拍操作，再补旁白。 |
| [七 · 搜索词与提醒](./examples/home-baking.md#七选题搜索词与开拍提醒) | 搜「蛋糕放凉回缩」。做对比时，切片的位置和厚薄要接近。 |

完整报告会出现在对话里。支持写入文件的工具还会保存一份 `.md` 文档，方便下次选题时翻看。

## 今晚只拍一条，你选哪条？

小岚在生日前只来得及再试一炉。你手上有配方笔记，还没有两次试烤的对比画面。

- **A**　同一个方子，蛋白早停一会儿，切开有什么不同？
- **B**　生日之前只来得及试一炉，要记下什么？

<details>
<summary><strong>展开看顾问的选择</strong></summary>

**先拍 B。** 翻开笔记，示范怎么记用量、打发状态和时间。小岚今晚就能照着做，你也有实物可以拍。

A 值得留着。等你用同一份配方做完两炉，控制好其他条件，再把切面摆在一起。那时观众能直接看到差别。

[换一组手头素材，再选一次 →](https://hexing-ai.github.io/hexing-ai-ip-skills/?scene=compare)

</details>

这就是下图第一栏的「用 IP 定位 Skill 筛」。图中的数量是创作流程示例。批量搜题、写脚本、剪辑、复盘需要另行完成。

[![AI 短视频工作流。创作者与 AI 协作选题、写脚本、剪辑和复盘，IP 定位报告用于第一栏筛选选题](./assets/short-video-workflow.png)](./assets/short-video-workflow.png)

[放大查看工作流](./assets/short-video-workflow.png) · [下载示例报告](https://github.com/hexing-ai/hexing-ai-ip-skills/releases/latest/download/home-baking.md)

## 关于这个项目

`ip-brief-self` 是 [hexing-ai](https://github.com/hexing-ai) 个人 IP 与内容创作技能集的第一个技能。欢迎在 [Issues](https://github.com/hexing-ai/hexing-ai-ip-skills/issues) 分享哪一问帮你想清了方向，或哪一步让你卡住了。请隐去个人信息和他人资料。

采用 [CC BY-NC-SA 4.0](./LICENSE)。非商业分享或改编时请署名 [hexing-ai](https://github.com/hexing-ai/hexing-ai-ip-skills)，附上[许可链接](https://creativecommons.org/licenses/by-nc-sa/4.0/)，注明改动，并以相同许可分享改编作品。商用须事先取得作者书面许可。
