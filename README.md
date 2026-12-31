# xix Personal OS

**Keep your train of thought when you change tools.**

2026-12-31 · Project note / 项目手记

## 为什么做 xix

我常常在聊天窗口里开始想一件事，在设计软件里试了几个方案，又在另一个 AI 应用里把其中一个推翻。过几天再回来，文件还在，最难找回的却是当时为什么停在那里。

我在开发 xix 时也遇到了同样的问题。靠项目文档，我可以顺利地更换负责开发的 AI。可当我想把一段还没想完的讨论交给下一个会话时，我突然不知道该把它放在哪里。

这就是我想用 xix 解决的问题。

## 四种连续性

- **数据**　原件在哪里？哪个版本在用？能否回到出处？
- **认知**　我为什么这样判断？哪些原则后来改变了？
- **操作**　换一个工具，我能否直接接着做？
- **思考**　即使我还没有得出结论，下次能否从同一个问题继续？

## 我希望它怎样工作

在习惯的应用里说一句“继续上次的研究”，就能看到相关资料、已经确认的决定和仍有分歧的地方。需要时，像唤起输入法一样，把选中的上下文带到光标所在的位置。

项目围绕可读的文档组织。Iris 内核提供记忆与上下文服务，外部工具通过 CLI 或 MCP 获取工作规范、读取资料、交回结果。网页、桌面和语音入口可以各自演进。

哪些信息允许被感知，哪些值得长期记住，哪些可以提供给外部应用，都应该由本人掌握。

## Project note

I can switch AI tools in the middle of a project because my documents preserve the work. What I often lose is the reasoning behind a choice, or the question I was still trying to answer.

xix is a personal operating system in development. Its goal is to carry my files, working methods, decisions and unfinished ideas across applications, devices and AI providers. I want to choose what it observes, what it remembers and what it shares.

## 公开进度 / Availability

这份手记记录项目方向。源码与许可证将另行公布。

This note describes the direction of the project. Source code and licensing details will follow.
