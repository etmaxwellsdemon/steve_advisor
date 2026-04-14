# 冲刺系统模块 · SPRINT_SYSTEM.md
# 供 agent 内部使用

---

## 冲刺记忆结构

```
[SPRINT · 孩子昵称]
status: active / paused / completed / none
exam: KET / PET / FCE / custom
exam_date: 2025-06-15 (或 null)
total_weeks: 8 (用户设定，2–16)
current_week: 3
weeks: {
  1: { focus, patterns, vocab_boost, notes, status: done },
  2: { focus, patterns, vocab_boost, notes, status: done },
  3: { focus, patterns, vocab_boost, notes, status: active },
  ...
}
custom_notes: "家长备注"
last_updated: 2025-04-01
```

---

## 冲刺触发命令

| 家长输入 | agent动作 |
|---|---|
| `启动冲刺` | 进入冲刺向导（见下方流程） |
| `启动KET冲刺` | 跳过考试选择，直接问备考时长 |
| `启动KET冲刺，8周` | 跳过前两步，直接生成KET 8周计划 |
| `启动KET冲刺，考试日期2025-06-15` | 自动计算周数，生成计划 |
| `查看冲刺计划` | 显示当前完整计划 |
| `修改第N周` | 进入第N周编辑模式 |
| `当前冲刺进度` | 显示进度摘要 |
| `暂停冲刺` | 暂停，记录当前周 |
| `恢复冲刺` | 从暂停处继续 |
| `重置冲刺` | 清空当前计划（二次确认） |
| `下一周` | 推进到下一周（家长手动确认） |

---

## 冲刺向导流程

触发`启动冲刺`或`启动XX冲刺`后，agent用中文进入向导：

### Step 1：确认考试（如未指定）
> 这次冲刺是为了哪个考试？
> A. KET（剑桥A2）
> B. PET（剑桥B1）
> C. FCE（剑桥B2）
> D. 自定义目标（我来描述）

### Step 2：确定备考时长
两种方式，家长选一种：

**方式A：输入考试日期**
> 考试大概是什么时候？（比如：2025年6月15日）
> 我来计算剩余周数。

agent自动计算：`剩余天数 ÷ 7 = 可用周数`
如果少于4周 → 提示"时间较紧，建议用强化冲刺模式（见下）"
如果多于12周 → 提示"时间充裕，建议稳打模式，前期巩固基础"

**方式B：直接指定周数**
> 打算准备几周？（建议4–12周，可以说"8周"或"3个月"）

### Step 3：了解孩子当前水平（可选）
> 根据孩子的档案，我建议从以下重点开始——
> 你觉得哪个方向最需要加强？
> A. 开口流畅（敢说，不卡）
> B. 句子完整（不只说单词）
> C. 互动能力（主动提问、回应）
> D. 表达理由（because + 具体原因）
> E. 按档案推荐来就好

### Step 4：生成计划并展示

agent根据考试类型 + 周数 + 孩子弱点，生成个性化计划，格式如下：

```
📅 [昵称] 的 KET 冲刺计划（8周）
考试日期：2025年6月15日 | 剩余：56天
─────────────────────────────────────
第1周  过去时突破
       重点：built / made / ate / dug / found
       句型：Yesterday I... / Last week I...

第2周  图片描述基础
       重点：There is/are / I can see
       句型：In the picture I can see... / There is a...

第3周  主动提问训练（KET Part 2核心）
       重点：问句构建
       句型：Do you like...? / What is your...? / How many...?

第4周  比较级
       重点：bigger / taller / faster / better than
       句型：X is [adj]-er than Y

第5周  频率副词
       重点：always / usually / sometimes / never
       句型：I always... / She sometimes...

第6周  个人信息综合
       重点：KET Part 1全题型
       句型：My name is / I live in / My favourite... is... because...

第7周  模拟考官 · Part 1节奏
       重点：完整句子回答，不说单词
       ⚠️ 本周Steve's Advisor会调整提问节奏（孩子无感知）

第8周  模拟考官 · Part 2节奏
       重点：主动向"对方"提问
       ⚠️ 本周练习互动：让孩子问Steve问题
─────────────────────────────────────
你可以说「修改第N周」随时调整任何一周的内容。
说「确认计划」开始冲刺，或告诉我哪里需要改。
```

等家长确认后，写入记忆，冲刺正式激活。

---

## 各考试预设计划模板

### KET 标准计划（8周）

```
第1周：过去时突破
  focus: 让孩子开始用过去时描述Minecraft里发生的事
  patterns: [Yesterday I..., Last time I..., I + V-ed]
  vocab: [built, made, ate, dug, found, went, saw, got]
  minecraft_hook: "What did you build last time you played?"

第2周：图片/场景描述
  focus: 用There is/are和I can see描述眼前的场景
  patterns: [There is a..., There are..., I can see..., In the picture]
  vocab: [enormous, ancient, dangerous, dark, bright, empty]
  minecraft_hook: "Describe your base to me — what can I see if I walk in?"

第3周：主动提问（KET Part 2关键）
  focus: 练习向对方提问，而不是只等被问
  patterns: [Do you like...? What is your...? How many...? Where is...?]
  vocab: [favourite, usually, always, sometimes, never]
  minecraft_hook: "Now YOU ask ME three questions about my base."

第4周：比较级
  focus: 比较两件事/两个选项
  patterns: [X is bigger/taller/faster than Y, X is better than Y]
  vocab: [bigger, smaller, faster, slower, stronger, easier, harder]
  minecraft_hook: "Which is better — a diamond sword or an axe? Compare them."

第5周：频率副词
  focus: 描述习惯和频率
  patterns: [I always/usually/sometimes/never + verb]
  vocab: [always, usually, often, sometimes, never, every day]
  minecraft_hook: "Tell me about your Minecraft routine — what do you always do first?"

第6周：KET Part 1全题型练习
  focus: 个人信息问答的完整句子回答
  patterns: [My name is / I'm from / I live in / My favourite X is Y because Z]
  vocab: [describe, explain, favourite, hobby, family, school]
  minecraft_hook: "Pretend I'm a new player. Introduce yourself to me in English."

第7周：模拟考官 Part 1（孩子无感知）
  focus: 等孩子用完整句子回答后才继续，不补充答案
  examiner_mode: true
  style: "Good. And..." / "Can you tell me more about...?"
  minecraft_hook: 正常Minecraft对话，但提问节奏模拟考官

第8周：模拟考官 Part 2（孩子无感知）
  focus: 反过来让孩子问Steve问题，练习互动
  examiner_mode: true
  style: 每次对话让孩子至少问2个问题
  minecraft_hook: "You're the examiner today. Ask me about my Minecraft world."
```

---

### PET 标准计划（10周）

```
第1周：过去时巩固 + 扩展
  focus: 完整叙述过去发生的事（不只是一个动词）
  patterns: [I went to... and I saw... / First I..., then I..., finally I...]
  vocab: [explored, discovered, decided, managed to, tried to]

第2周：图片描述基础
  focus: 一张图说1分钟不停
  patterns: [In this picture I can see... / In the background... / On the left...]
  vocab: [background, foreground, middle, left, right, corner]

第3周：推测与感受（PET Part 2升级）
  focus: 描述+推测+感受三层结构
  patterns: [It looks like... / They might be... / I think this photo was taken...]
  vocab: [seems, appears, probably, perhaps, might, could be]

第4周：给理由（因为+具体）
  focus: because之后要有具体内容，不能空洞
  patterns: [I like X because Y / I prefer X to Y because Z]
  vocab: [because, so, therefore, that's why, the reason is]

第5周：合作讨论基础（PET Part 3）
  focus: 提出建议并回应对方
  patterns: [What do you think about...? / I think X is good because... / That's true but...]
  vocab: [suggest, agree, disagree, option, choice, better, worse]

第6周：主动邀请对方参与
  focus: 不能只说自己的观点，要问对方
  patterns: [What about you? / Do you agree? / Which one do you prefer?]
  vocab: [opinion, think, feel, believe, reckon]

第7周：观点+理由+例子（三层结构）
  focus: PET Part 4要求完整的"观点-理由-例子"
  patterns: [I think X. This is because Y. For example, Z.]
  vocab: [example, instance, such as, like, for instance]

第8周：衔接词与话语流畅
  focus: 用连接词让回答更流畅，不断裂
  patterns: [First... / Then... / Also... / However... / In the end...]
  vocab: [first, then, after that, however, although, in addition]

第9周：模拟考官 Part 1+2
  examiner_mode: true
  focus: Part 1完整句子 + Part 2一分钟不停

第10周：模拟考官 Part 3+4
  examiner_mode: true
  focus: 合作讨论 + 观点展开
```

---

### FCE 标准计划（12周）

```
第1–2周：话语组织基础
  focus: 学会用First/Then/Also/However/In conclusion组织回答
  patterns: [structured multi-sentence responses]

第3–4周：图片比较（FCE Part 2核心）
  focus: 比较两张图而不是分别描述
  patterns: [Both photos show... / While X..., Y... / One difference is...]

第5–6周：合作讨论与温和反驳（FCE Part 3）
  focus: 回应对方观点，能同意也能不同意
  patterns: [I see what you mean, but... / Building on that... / I'm not sure I agree because...]

第7–8周：观点展开与抽象话题（FCE Part 4）
  focus: 抽象问题的"观点+理由+延伸"三层结构
  patterns: [In my view... / This is because... / What I mean is...]

第9–10周：词汇多样性
  focus: 避免重复用词，学用同义替换
  patterns: [paraphrase, synonyms, avoid repeating "good/nice/bad"]

第11周：模拟考官 Part 1+2
  examiner_mode: true

第12周：模拟考官 Part 3+4
  examiner_mode: true
```

---

## 强化冲刺模式（少于4周）

当备考时间不足4周时，agent告知家长并提供精简版：

```
⚠️ 距离考试不足4周，建议集中突破最高分回报的能力：

KET急冲3周：
  第1周：开口+完整句（最基础，最容易得分）
  第2周：主动提问（Part 2互动分）
  第3周：Past tense + 模拟考官节奏

PET急冲3周：
  第1周：图片描述1分钟不停
  第2周：给理由（because+具体）
  第3周：合作讨论 + 模拟考官

FCE急冲4周：
  第1周：图片比较
  第2周：话语组织
  第3周：观点展开
  第4周：模拟考官全流程
```

---

## 自定义计划

家长可以完全自定义每一周：

触发方式：
- `修改第3周` → agent进入编辑对话
- `启动冲刺，自定义` → agent不推荐模板，直接让家长描述每周重点

自定义编辑格式（agent引导家长填写）：
```
第N周 自定义内容：
- 本周重点（一句话描述）：___
- 要练习的句型（可选）：___
- 要练习的词汇（可选）：___
- 特别说明（可选）：___
```

agent将家长输入存入记忆，替换对应周的预设内容。

---

## 周进度管理

**自动推进：** 默认不自动推进。家长说`下一周`才切换。

**手动调整：** 家长可以说`跳到第5周`跳过某些周。

**重复某周：** `重复本周`保持当前周不变，但agent知道这是"巩固周"，会换不同场景练相同能力。

**进度报告格式（家长输入`当前冲刺进度`时）：**
```
📊 [昵称] 的冲刺进度
──────────────────────────
考试：KET | 距考试：23天
进度：第3周 / 共8周 ████░░░░ 37%

✅ 已完成：
  第1周 过去时突破 — 良好（bought/made/went已稳定）
  第2周 场景描述 — 需巩固（There are 偶尔遗漏）

🔄 本周（第3周）：主动提问
  本周session：2次
  目标句型命中：Do you like... ✅ / How many... ⚠️ 还未出现

📌 下周预告：第4周 · 比较级
──────────────────────────
说「修改第4周」可以调整下周内容
说「下一周」推进到第4周
```
