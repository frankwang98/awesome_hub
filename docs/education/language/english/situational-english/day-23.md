# Day 23 · Debugging · 故障排查

> 适用范围：英语初学者（A1–A2 方向） · 状态：Foundational · 最后复核：2026-12-17  
> 课程读写 30 分钟；听说另外与 AI 对话练习。

[课程首页](README.md) · [上一课 Day 22](day-22.md) · [下一课 Day 24](day-24.md)


**今日旧课回忆（10 分钟）：** [Day 22](day-22.md)（+1天） · [Day 20](day-20.md)（+3天） · [Day 16](day-16.md)（+7天） · [Day 09](day-09.md)（+14天）。先回忆错词和句型，再开始新课。

## 1. 场景与目标

阅读错误日志、区分现象和原因、写清复现及预期行为。先浏览英文材料，再结合中文理解；完成练习前不要展开答案。

## 2. 核心词汇 Vocabulary

| 单词 | 含义 |
| --- | --- |
| bug | 缺陷 |
| error | 错误 |
| log | 日志 |
| crash | 崩溃 |
| cause | 原因 |
| fix | 修复 |
| reproduce | 复现 |
| expected | 预期的 |
| actual | 实际的 |
| timeout | 超时 |

| 常用词组 | 含义 |
| --- | --- |
| error message | 错误消息 |
| check the logs | 查看日志 |
| reproduce the issue | 复现问题 |
| expected behavior | 预期行为 |
| actual behavior | 实际行为 |
| root cause | 根本原因 |
| network timeout | 网络超时 |
| restart the service | 重启服务 |
| run a test | 运行测试 |
| confirm the fix | 确认修复 |

**学习方法：** 第一遍理解含义，第二遍遮住英文回忆拼写，第三遍把词组放进句子。每天优先掌握常用词，暂时记不住的标记出来。

## 3. 核心句型 Sentence Patterns

### I found ...

我发现……

- **I found a bug in the service.** — 我在服务中发现一个缺陷。
- **I found an error in the log.** — 我在日志里发现一个错误。

### ... fails when ...

当……时……失败

- **The test fails when the network is down.** — 网络断开时测试失败。
- **The program crashes when the file is missing.** — 文件缺失时程序崩溃。

### It should ... but ...

它应该……但……

- **It should return false, but it crashes.** — 它应该返回 false，却崩溃了。
- **It should send a message, but it times out.** — 它应该发送消息，却超时了。

### The cause may be ...

原因可能是……

- **The cause may be a network issue.** — 原因可能是网络问题。
- **The cause may be a missing file.** — 原因可能是文件缺失。

**易错点：** 错误日志是观察到的证据，不是根因；未验证的原因使用 may be 或 might be。

## 4. 场景对话 Conversation

阅读下面的原创模拟对话。先读英文，遇到实在不懂的地方再看中文；A、B 为对话双方。

### Reporting a bug 报告缺陷

**A: What happened?**  
发生了什么？

**B: The service crashed after startup.**  
服务启动后崩溃了。

**A: Can you reproduce the issue?**  
你能复现问题吗？

**B: Yes, when the file is missing.**  
能，当文件缺失时。

### Checking a fix 确认修复

**A: Have you found the cause?**  
找到原因了吗？

**B: Not yet. The logs show a timeout.**  
还没有，日志显示超时。

**A: What's your next step?**  
下一步是什么？

**B: I'll run another test.**  
我会再运行一次测试。

## 5. 阅读训练 Reading

先不翻译整篇，找到关键信息（人物、地点、时间、需求、状态等）。

Sample log:

```text
10:02:00 INFO Service started
10:02:05 INFO Sending task to planner
10:02:10 ERROR Request timed out
10:02:11 WARN Task not confirmed
```

The expected behavior is to receive a response within five seconds. The log shows no confirmed response. The root cause is not yet known.

1. What was the first error?
2. Was the task confirmed?
3. Is the root cause known?

<details>
<summary>参考答案（独立完成后展开）</summary>

1. Request timed out.
2. No.
3. No.

</details>

## 6. 写作训练 Writing

### A. 单词回忆

1. 缺陷：________
2. 日志：________
3. 原因：________
4. 复现：________
5. 实际的：________

### B. 句子翻译

1. 我在服务中发现一个缺陷。
2. 网络断开时测试失败。
3. 它应该返回 false，却崩溃了。
4. 原因可能是网络问题。

### C. 自由写作

写一个简短 Bug Report：标题、复现步骤、预期、实际、待排查事项。场景：Agent 发送任务给 Planning，未收到响应。

尽量使用本课词汇与句型，允许使用简单短句，不必逐字模仿对话。

<details>
<summary>参考答案（独立完成后展开）</summary>

**A. 单词参考**：bug / log / cause / reproduce / actual

**B. 句子参考**

1. I found a bug in the service.
2. The test fails when the network is down.
3. It should return false, but it crashes.
4. The cause may be a network issue.

**C. 写作参考（不唯一）**

> Title: Planner response timeout
>
> Steps: Start the service and send a task to the planner.
> Expected: The planner sends a response.
> Actual: The request times out.
> Next: Check the logs and the connection. The cause is not yet confirmed.

</details>

## 7. 间隔复习 Review

| 复习时间 | 主动回忆任务 |
| --- | --- |
| 当天 | 完成 A/B/C 三项及阅读题，记录错误 |
| 学完后第 1 天（Day 24） | 遮住英文，默写 5 个词组 |
| 学完后第 3 天（Day 26） | 不看课文，写出本课核心句型各一个例句 |
| 学完后第 7 天（Day 30） | 重做阅读题，改写自由写作 |
| 学完后第 14 天（Day 37） | 换一个人物、时间或地点，独立写一段新内容 |

超过 Day 30 的复习照常进行；优先复习自己错过的表达。

- [ ] 能独立回忆至少 8 个核心单词。
- [ ] 能用本课句型写出自己的句子。
- [ ] 能读懂阅读材料的关键信息。
- [ ] 能在不看范文时完成写作任务。

[课程首页](README.md) · [上一课 Day 22](day-22.md) · [下一课 Day 24](day-24.md)
