# Ambitious AI — Prompt Playbook & Benchmark Cases

This reference provides ready-to-use prompt templates (Chinese & English) and concrete case walkthroughs illustrating **Depth (`深度`)**, **Altitude (`高度`)**, and **Range (`广度`)**.

---

## 1. Ready-to-Use Prompt Templates (`可直接复用的提示词模板`)

### 1.1 Depth Prompt (`深度提示词：用专家底层方法替代角色扮演`)

**中文版（视频实战版）：**
```text
我希望你把这项任务做得更深入，而不是仅仅扩大任务范围。在执行任务之前，先回答四个问题：
1. 如果是这个领域最顶尖的专家，他会做哪些我没有要求的事情？
2. 他会从哪些原始资料或数据入手，而不是直接使用别人整理好的信息？
3. 他会采用哪些具体的专业方法、工具或者技术？
4. 除了你自己的判断，还有哪些独立、客观的方式验证结果？
然后，根据这四个问题，重新设计任务，再开始执行。
```

**English Original (Felix Rieseberg):**
```text
I want a deeper version of this task, not a bigger one. Before rewriting it:
(1) say what a top professional in this field would do here that I'm not asking for;
(2) name the rawest material they would start from instead of what has already been digested for me;
(3) name the specific methods and tools they would use;
(4) say what, other than you or me, would show the result is right.
Then rewrite my prompt to ask for exactly that.
```

---

### 1.2 Altitude Prompt (`高度提示词：沿 L1-L4 阶梯重新思考任务本身`)

```text
我现在准备做一件事：【填写任务】。先不要执行，请帮我重新思考这个任务：
1. 我为什么要做这件事？它背后真正想解决的问题是什么？
2. 如果解决了这个问题，最终希望实现什么结果？
3. 如果不局限于我现在提出的做法，有没有更直接、更有效的方式实现这个结果？
4. 如果继续往上思考，现有的工作流程或方式，有没有可能被重新设计？
请按从简单到深入给出不同层级的解决方案，说明价值、条件并推荐最值得尝试的一种；不为了创新而增加复杂度。
```

---

### 1.3 Range Prompt (`广度提示词：名词转动词 + 调动跨领域专业能力`)

```text
不要局限于我现有的思路，帮我寻找其他专业领域有没有更好的解决方法。
（可先帮我把当前任务的“交付物名词”重述为真正要达成的“动作与结果动词”。）
这些领域的顶尖专家会使用哪些具体方法？为什么适合当前任务？
请选出最值得尝试的两三个，说明需要哪些数据和工具，以及怎么执行和验证。
```

---

## 2. Benchmark Case Walkthroughs (`核心对比案例`)

### Case A — Customer Churn Analysis (`用户流失分析：角色扮演 vs. 真正深度`)

| Approach | How It Operates | Typical Output & Limitation |
| :--- | :--- | :--- |
| **Shallow Roleplay (`反例：扮演资深数据科学家`)** | Prompt: *"请你像资深数据科学家一样，分析用户流失原因"* | Changes vocabulary ("精细化运营", "全链路归因", "心智占领") and lists generic guesses: (1) UX issues, (2) weak onboarding, (3) competitor promos. **Zero raw data touched, zero tools run, impossible to falsify.** |
| **Ambitious Depth (`正例：改变底层分析方法`)** | 1. **Raw Input**: Load `user_churn_raw.csv` / raw event logs instead of summary slides.<br>2. **Adversarial Check**: Test the team's assumption ("onboarding causes churn") directly against cohort event logs.<br>3. **Instruments**: Run Python/SQL survival & statistical significance tests (`p < 0.01`).<br>4. **New Knowledge + Outside Judge**: Build a behavioral model over historical logs, discover an unspotted early signal (*users failing to complete the core action within 72h of signup spike in churn*), and verify predictive power on holdout data. | Produces **falsifiable, statistically validated root causes** and discovers blind spots humans missed. |

---

### Case B — Quarterly Business Review (`季度复盘：高度 L1->L4 与广度跨界改造`)

#### Climbing the Altitude Ladder (`高度四层演进`)
- **L1 完成交付物**: Feed quarterly numbers + company slide template -> finish `Q3季度复盘.pptx` in 1 hour instead of 1 day. *(Faster, but pure task completion.)*
- **L2 发现问题**: Feed full raw business metrics -> isolate structural changes and anomalies (e.g., *core retention dropped 28% in mid-August*).
- **L3 支持决策**: Identify the **3 most urgent leadership decisions** (e.g., *lower renewal threshold vs. redesign 72h new-user activation vs. cut low-ROI ad channels*), quantifying each option's **benefit, cost, and risk**.
- **L4 重构工作机制**: Ask *why* QBR exists — to spot issues and reallocate resources. Waiting until quarter-end means Q1/early-Q3 problems are discovered months too late. Design an automated loop (`实时指标监测 -> 异常预警 -> 自动归因 -> 行动建议`), **backtest on historical data** to prove it catches the August drop weeks earlier, and run it alongside QBR until the manual deck ceremony becomes obsolete.

#### Expanding Across Range (`广度跨学科破局`)
- **Noun -> Verb**: Reframe *"make `Q3季度复盘.pptx`"* into *"help executives understand true business causality and make high-stakes decisions within 30 minutes."*
- **3 Cross-Domain Methods Applied**:
  1. **Statistics (`统计学`)**: Run confidence and variance checks so leadership never reacts to random noise.
  2. **Cognitive Psychology (`认知心理学`)**: Restructure information hierarchy around executive cognitive load and decision points rather than departmental org charts.
  3. **Investigative Journalism / Short-Selling (`新闻调查 / 做空机构尽调`)**: Cross-examine primary operational evidence against reported metrics to uncover buried clues and optimistic bias.
