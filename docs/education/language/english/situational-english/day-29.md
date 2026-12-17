# Day 29 · Solving a Problem · 解决问题

> 适用范围：英语初学者 · 状态：Foundational · 最后复核：2026-12-17  
> 复用 Day 21–25、20；建议用 30–40 分钟，先闭卷完成，不引入大量新词。

[课程首页](README.md) · [上一课 Day 28](day-28.md) · [下一课 Day 30](day-30.md)


**今日旧课回忆（10 分钟）：** [Day 22](day-22.md)（+7天） · [Day 15](day-15.md)（+14天）。先回忆错词和句型，再开始新课。

## 1. 回忆与复用

写出：账号、接口、函数、错误日志、超时、复现、预期行为、根因。用 I can't ..., It should ... but ..., The cause may be ..., Next, I'll ... 各写一句。

## 2. 阅读挑战

> Issue #58 — Task not confirmed after restart
>
> Steps: Restart Agent, wait until the service reports ready, then send a navigation task. Expected: Planning receives the task and sends a response. Actual: Agent reports that the task was sent, but no response is confirmed within five seconds. The logs contain a timeout. The root cause is unknown. Reproduced twice in five attempts.

1. What happens before sending the task?
2. What is expected from Planning?
3. What does Agent report?
4. How many attempts reproduced the issue?
5. Is the root cause confirmed?

## 3. 写作挑战

- 写一个 Bug Report，包括 Title、Steps、Expected、Actual 和 Next steps。
- 根据阅读材料写一段给团队的短消息，区分观察结果与推测。
- 写一个 AI 提示词，要求 AI 分析日志、提出可能原因和验证方法，不修改代码，不编造事实。

<details>
<summary>参考答案（独立完成后展开）</summary>

account；interface；function；error log；timeout；reproduce；expected behavior；root cause。

1. Agent restarts and reports ready.
2. Planning receives the task and sends a response.
3. Agent reports that the task was sent.
4. Twice in five attempts.
5. No.

报告：Title: Task response timeout. Steps: Restart Agent, wait until ready, then send a navigation task. Expected: Planning receives the task and responds. Actual: No response is confirmed within five seconds. Next: Check both services' logs and test the connection.

消息：We reproduced the timeout twice in five attempts. The cause may be a connection or readiness issue, but we have not confirmed it.

提示词：Analyze these example logs. List possible causes and a verification step for each. Do not change the code. Separate observations from assumptions.

</details>

## 复盘与下一步

核对答案，记录 3 个错误；隔天不看答案重写。若关键信息有误，返回相关场景复习；写作表达自然且含义正确即可，不要求与范文一致。

[课程首页](README.md) · [上一课 Day 28](day-28.md) · [下一课 Day 30](day-30.md)
