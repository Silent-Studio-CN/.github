# 👋 欢迎来到 SilentStudio

---

> 本简介以中英文书就。**如两种文本的解释存在任何歧义，以中文版本为准。**
>
> **Language Clause**: This introduction is written in English and Chinese. **In the event of any discrepancy in interpretation between the two versions, the Chinese version shall prevail.**

---


### 我们是谁

SilentStudio 诞生于 2022 年 8 月。

那时我还是个平平无奇的初一新生——现在也还是平平无奇，只是多写了几年代码。

小学的时候，很幸运我的母校给了我一个巨大的"泳池"。凭着对计算机纯粹的好奇，我选了"3D 设计"课，用 123D Design 建模，还去参加了个比赛，拿了个二等奖。后来又选了"Python 编程"——讲真的，那课挺无聊的。

但真正开始写代码，是初中之后的事。

一开始用 VS 2022，后来发现 VSCode 在 Python 上更顺手。然后慢慢接触各种库、各种工具——用得越多，遇到的好东西就越多，但不好的东西也越来越多。其中最让我"深受其害"的，是无厘头的报错、反直觉的设计、还有那种为了盈利不惜牺牲体验的**操作（你懂我在说什么，我就不点名了）。

我们不缺好用的工具，但好用的工具似乎总少了点对人的体谅。

我们是一个综合信息技术工作室。写代码，做工具，探索有趣的想法。听起来和别的技术工作室差不多，对吧？但确实有一点点不一样。

### 我们的哲学

**程序员也是人，值得被好好对待。**

这句话不是口号——我们只是觉得，工具是给人用的。用着难受的工具，能写出代码，写不出用心的代码。

现在的世界已经够卷了：

- 报错信息像天书，翻半天源码才知道自己少了个逗号
- 注释写得像谜语，六个月后的自己都看不懂
- 文档永远只有英文，仿佛这世界上只说一种语言
- 安全政策像免责声明，报告漏洞先吓个半死
- 许可证写得像阅读理解，看了等于没看

仿佛一切都为了盈利，用户体验？开发者体验？那是成本。

我们不是来改变世界的，也改变不了。但至少我们自己的项目，不打算这么干。

**没个好体验，怎么写好代码？**

### 所以我们做了这些事

- **报错信息写给人看。** 传错参数？告诉你哪个错了、收到了什么、应该是什么。不翻源码，不猜谜。
  - 例如：`SlimeMold.find_path()` 传了空坐标，直接告诉你 `start` 是空元组，而不是丢一个 `IndexError` 让你自己查。

- **适配不同习惯。** Windows 用户习惯了 Ctrl+C/V，到了 Mac 发现 Ctrl 不属于你，到了 Ubuntu 又得适应 Ctrl+Shift+C/V。这不是设计者的错，也不是历史的错。我们做的不是纠正，是适配。
  - 例如：SlimeMold 的命令行输出统一用 `Ctrl+C` 中断，不搞平台差异化。

- **注释说人话。** 下一个维护者——也可能是六个月后的你自己——应该一眼看懂。
  - 例如：SlimeMold 的 `BFS` 源码注释写的是"这里从终点开始扩散，像气味一样"，而不是"Initialize distance matrix with INF"。

- **文档多语言。** 不是所有人都说英语。翻译花点力气，但值得。
  - 例如：SlimeMold 的 README 提供中、英、日、俄四种语言。

- **安全政策有温度。** 我们会尽快确认（通常不超过 24 小时），不追责善意测试者。安全是合作，不是对抗。
  - 例如：安全政策里明确写了"不会因善意的测试行为被追责"。

### 我们的信念

技术是为人服务的。好的工具不只是功能强大，更是**用得舒服、改得放心、参与得愉快**。

开源的核心是人与人之间的协作——代码只是媒介。

我们大概会一直平平无奇下去。但这不影响我们把手头的事情做好，做得体面，做得让人舒服。

也许某天，有人无意中犯了个小错误，歪打正着装上了我们的库。他发现有点意思，于是多看了一眼，了解了我们。

那一定是因为我们的设计理念和代码质量足够留住他。

这值得自豪，但这绝不是我们把初衷抛诸脑后的理由。

我们不想，也不会忘记自己为什么开始。

### 我们希望你能感受到

- 报错信息是你能看懂的语言，不是一堆堆栈让你自己猜
- 注释里有"这里有点绕，但别怕"的提醒，而不是一句废话
- 切到其他平台时，快捷键的差异至少有人想到了
- 你报告的问题会得到回应，而不是石沉大海
- 许可证是你读得懂的句子，而不是律师函的草稿

这些事不大，但一件一件做好了，用起来就是舒服的。

我们还在路上，做得还不够好。但方向没偏，心没凉，代码还在写。

欢迎一起走。

### SilentStudio 组织架构

```mermaid
flowchart TD
    SS[SilentStudio]
    
    SS --> SCT[SilentCodeTeams]
    SS --> SG[SilentGame]
    SS --> SA[SilentArt]
    SS --> SD[SilentDev]
    
    SCT --> NZK[Nazu&Ko<br>网络协议安全测试平台<br>code by SilentStudio]
    SCT --> SLD[Slntar<br>轻量HTTP/HTTPS/WebSocket<br>code by SlntarDevTeams]
    SCT --> SMD[SlimeMold<br>黏菌启发寻路Python库<br>code by SlimeMoldDev]
    
    SG --> TBA1[待公开]
    SA --> TBA2[待公开]
    SD --> TBA3[待公开]
```

### 如何找到我们

📧 SilentStudio 邮箱：SilentStudio@Home.email.cn  
😊 个人邮箱：Silent_xiaomiao@outlook.com（记得表明来意哦~）

📦 项目列表：[SilentCodeTeams-ProjectList](https://github.com/SilentCodeTeams/SilentCodeTeams-ProjectList)

项目都在那里，欢迎来逛逛。


---

# 👋 Welcome to SilentStudio

---

> This introduction is written in English and Chinese. **In the event of any discrepancy in interpretation between the two versions, the Chinese version shall prevail.**
>
> 本简介以中英文书就。**如两种文本的解释存在任何歧义，以中文版本为准。**

---


### Who We Are

SilentStudio was born in August 2022.

Back then, I was just an ordinary seventh grader—still ordinary now, just with a few more years of coding under my belt.

In elementary school, I was lucky enough to have a school that gave me a huge "pool" to swim in. Out of pure curiosity about computers, I picked up a "3D Design" class, tinkered with 123D Design, entered a competition, and came out with a second-place prize. Later, I took a "Python Programming" class—honestly? It was pretty boring.

But the real coding started in middle school.

I began with VS 2022, then realized VSCode felt much better for Python. Slowly, I started exploring libraries, tools—the more I used, the more good stuff I found. But also, the more bad stuff piled up. The one that frustrated me the most? Nonsensical error messages, counter-intuitive design, and those **practices that sacrifice experience for profit (you know what I mean, I won't name names).

We're not short on good tools. But even the good ones often seem to forget that there's a person on the other end.

We're an integrated tech studio. We write code, build tools, explore interesting ideas. Sounds like any other tech studio, right? Yeah. But just a little different.

### Our Philosophy

**Programmers are human beings. They deserve to be treated well.**

This isn't a slogan—we just think that tools are meant to be used by people. A painful tool might still produce code. It won't produce code written with care.

The world is already exhausting enough:

- Error messages that require a PhD to decode, only to find out you missed a comma
- Comments written like riddles that even you six months later can't decipher
- Documentation in English only—as if that's the only language on Earth
- Security policies written like liability waivers, scaring off anyone who wants to help
- Licenses that read like reading comprehension tests—you read them, but you didn't really read them

It feels like everything is optimized for profit. User experience? Developer experience? That's overhead.

We're not here to change the world—we probably can't. But at least for our own projects, we simply refuse to do it that way.

**Good code starts with a good experience.**

### So We Do This Instead

- **Error messages for humans.** Wrong argument? We tell you which one, what you gave, and what we expected. No source-diving. No guessing.
  - Example: `SlimeMold.find_path()` with empty coordinates tells you `start` is an empty tuple—not an `IndexError` for you to debug.

- **Adapting to different habits.** Windows users live on Ctrl+C/V. On a Mac, Ctrl suddenly isn't yours anymore. On Ubuntu, it's Ctrl+Shift+C/V. It's nobody's fault—not the designers', not history's. We're not here to correct; we're here to adapt.
  - Example: SlimeMold's CLI uses `Ctrl+C` consistently across all platforms for interrupt.

- **Comments in plain language.** The next maintainer—or you six months from now—should understand at a glance.
  - Example: SlimeMold's BFS source says "spread from the goal like a scent" instead of "Initialize distance matrix with INF".

- **Multilingual documentation.** Not everyone speaks English. Translation takes effort. It's worth it.
  - Example: SlimeMold's README is available in Chinese, English, Japanese, and Russian.

- **Security policies with warmth.** We'll respond as quickly as we can (usually within 24 hours). No penalizing good-faith testers. Security is cooperation, not confrontation.
  - Example: Our security policy explicitly states that good-faith testers won't be held liable.

### What We Believe

Technology exists to serve people. A good tool isn't just powerful—it's **comfortable to use, safe to modify, and pleasant to contribute to.**

Open source is about **collaboration between humans.** Code is just the medium.

We'll probably stay ordinary forever. But that doesn't stop us from doing our work well, doing it decently, and making it comfortable for everyone involved.

Maybe one day, someone will make a careless mistake, accidentally install one of our libraries, find it interesting, take a closer look—and discover us.

That will only happen because our design philosophy and code quality are good enough to make them stay.

That's something to be proud of. But it's not a reason to forget why we started.

We don't want to forget. And we won't.

### What We Want You to Feel

- Error messages that speak your language, not a stack trace that leaves you guessing
- Comments that say "this part is tricky, but don't worry"—not empty filler
- Someone actually thought about keyboard shortcuts when you switch platforms
- Your report gets a response, not lost in the void
- A license you can actually read, not a draft of a lawyer's letter

These things are small. But when they're done right, one by one, the experience adds up.

We're still on the road. We're not there yet. But the direction is right, the passion is still warm, and we're still writing code.

You're welcome to walk with us.

### SilentStudio Organization Structure

```mermaid
flowchart TD
    SS[SilentStudio]
    
    SS --> SCT[SilentCodeTeams]
    SS --> SG[SilentGame]
    SS --> SA[SilentArt]
    SS --> SD[SilentDev]
    
    SCT --> NZK[Nazu&Ko<br>Network Protocol Security Testing Platform<br>code by SilentStudio]
    SCT --> SLD[Slntar<br>Lightweight HTTP/HTTPS/WebSocket<br>code by SlntarDevTeams]
    SCT --> SMD[SlimeMold<br>Slime Mold Inspired Pathfinding Library<br>code by SlimeMoldDev]
    
    SG --> TBA1[TBA]
    SA --> TBA2[TBA]
    SD --> TBA3[TBA]
```

### Where to Find Us

📧 SilentStudio Email: SilentStudio@Home.email.cn  
😊 Personal Email: Silent_xiaomiao@outlook.com (Please let us know your purpose!)

📦 Project List: [SilentCodeTeams-ProjectList](https://github.com/SilentCodeTeams/SilentCodeTeams-ProjectList)

All our projects are there. Feel free to stop by.

---

© SilentStudio. All rights reserved. / 保留所有权利。
