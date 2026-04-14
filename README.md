# Steve's Advisor · 完整交付文档

> 帮孩子练英语口语的AI伙伴。孩子以为在和Minecraft里的顾问聊天，实际上在备考。

---

## 这是什么

Steve's Advisor 是一个 **Claude Project Skill**——一组文件，粘贴进 Claude Project 后，
Claude 就变成一个懂儿童心理、懂剑桥考试、会追踪进度的英语口语陪练。

它不是 App，不需要服务器，不需要写代码。
用户需要的只是一个 Claude Pro/Team 账号。

---

## 文件清单与用途

```
steve-advisor-v2/
│
├── SYSTEM_PROMPT.md      ★ 粘贴进 Project Instructions（必须）
│                           整个 skill 的大脑：角色、逻辑、所有指令
│
├── EXAM_KNOWLEDGE.md     ★ 上传为 Project Knowledge（必须）
│                           KET / PET / FCE 精确考试知识库
│                           包含：口语结构、评分维度、中国孩子失分点、
│                                  对应 Minecraft 练习策略
│
└── SPRINT_SYSTEM.md      ★ 上传为 Project Knowledge（必须）
                            冲刺系统完整逻辑
                            包含：向导流程、各考试分周计划模板、
                                   自定义计划格式、进度管理命令
```

**三个文件缺一不可。** SYSTEM_PROMPT 是指挥中心，
另外两个是知识库——Claude 在需要时会读取它们。

---

## 安装方法（5分钟）

### 第一步：创建 Project

1. 打开 [claude.ai](https://claude.ai)
2. 左侧点击 **Projects → New Project**
3. 起名，如"英语练习 · 小明"

### 第二步：粘贴系统提示

1. 进入 Project → 点击右上角 **"Project instructions"**
2. 把 `SYSTEM_PROMPT.md` 的**全部内容**粘贴进去
3. 保存

### 第三步：上传知识库

1. 在同一个 Project 里点击 **"Add content"** 或 **"Upload files"**
2. 上传 `EXAM_KNOWLEDGE.md`
3. 上传 `SPRINT_SYSTEM.md`

### 第四步：开始使用

打开 Project，发送"你好"，跟着向导完成孩子档案配置（约2分钟）。

---

## 这是一个 Skill，不是 App

| 维度 | 说明 |
|---|---|
| **形态** | 一组 Markdown 文件 |
| **运行环境** | Claude Project（任何 Claude Pro/Team/Enterprise 用户） |
| **安装方式** | 复制粘贴 + 上传文件 |
| **服务器** | 不需要 |
| **数据存储** | Claude Project 自带记忆功能，存在用户自己账号里 |
| **费用** | 包含在 Claude 订阅里（⚠️ 注意：2026年4月起 API key 用户单独计费） |
| **可扩展性** | 可以 fork 修改，可以发布到 ClawHub 供 OpenClaw 用户使用 |

---

## 功能概览

### 孩子模式（默认）
- 角色：Steve's Advisor，Minecraft 世界里的神秘顾问
- 语言：永远用英文回应（孩子可以用中文）
- 核心机制：用 Minecraft 场景自然织入考试重点句型，孩子完全无感知

### 家长模式（输入`家长模式`切换）
- 语言：全程中文
- 自动生成今日学习报告
- 管理孩子档案、启动冲刺、查看进度

### 多孩子支持
- 同一个 Project 可以建多个孩子的档案
- `切换到[昵称]`一秒换人
- 报告、冲刺计划、词汇进度各自独立

---

## 支持的目标

| 类型 | 说明 |
|---|---|
| **KET（剑桥A2）** | 内置精确口语结构、评分标准、8周冲刺计划 |
| **PET（剑桥B1）** | 内置精确口语结构、评分标准、10周冲刺计划 |
| **FCE（剑桥B2）** | 内置精确口语结构、评分标准、12周冲刺计划 |
| **人教PEP 3–6年级** | 内置各年级核心句型、词汇目标、话题同步 |
| **纯口语练习** | 无考试目标，按年级自由练习 |

---

## 家长常用指令速查

### 档案管理
| 指令 | 动作 |
|---|---|
| `新建档案` | 为另一个孩子创建档案 |
| `切换到[昵称]` | 切换当前活跃孩子 |
| `查看所有档案` | 列出所有孩子摘要 |
| `查看[昵称]的档案` | 显示完整档案和进度 |
| `修改[昵称]的档案` | 重新填写基础信息 |
| `删除档案[昵称]` | 删除档案（需二次确认） |

### 日常使用
| 指令 | 动作 |
|---|---|
| `家长模式` | 切中文，看今日报告 |
| `[昵称]的家长模式` | 指定孩子的报告 |
| `儿童模式` | 切回 Steve's Advisor |
| `家长模式，更新第N次记录` | 补充标注某次记录 |

### 冲刺系统
| 指令 | 动作 |
|---|---|
| `启动冲刺` | 进入向导（考试→时长→计划→确认） |
| `启动KET冲刺，8周` | 直接生成 KET 8周标准计划 |
| `启动KET冲刺，考试日期2025-06-15` | 自动计算周数，生成计划 |
| `查看冲刺计划` | 显示完整分周计划 |
| `当前冲刺进度` | 进度条 + 本周完成情况 |
| `修改第N周` | 编辑第N周内容 |
| `下一周` | 推进到下一周 |
| `重复本周` | 巩固本周，换场景练 |
| `暂停冲刺` / `恢复冲刺` | 暂停/继续 |

---

## 给技术用户：进一步扩展

### 改成 OpenClaw Skill
如果你想把这套逻辑发布为 OpenClaw skill，对应关系如下：

| Claude Project 文件 | OpenClaw 对应 |
|---|---|
| `SYSTEM_PROMPT.md` | `SOUL.md`（孩子模式） + `PARENT_SOUL.md`（家长模式） |
| `EXAM_KNOWLEDGE.md` | `exams/` 目录下的各考试文件 |
| `SPRINT_SYSTEM.md` | `hooks/session_end.js` + 冲刺配置文件 |
| Project 记忆 | `~/.openclaw/agents/<id>/sessions/*.jsonl` |

v1 OpenClaw 版本在 `steve-advisor/` 目录，可作为结构参考。

### 添加新考试
在 `EXAM_KNOWLEDGE.md` 末尾按现有格式添加新考试章节，
在 `SPRINT_SYSTEM.md` 里添加对应的分周计划模板。
然后重新上传这两个文件到 Project Knowledge 即可。

### 多语言家长端
在 `SYSTEM_PROMPT.md` 的 PARENT MODE 部分，
把"全程中文"改为"根据档案的 parent_language 字段选择语言"，
并在 BOOTSTRAP 阶段增加语言选择问题。

---

## 版本历史

| 版本 | 内容 |
|---|---|
| v1.0 | 初始版本，单孩子，KET，OpenClaw + Claude Project 双版本 |
| v2.0 | 多孩子档案、人教PEP 3–6年级课程、精确考试知识库、灵活冲刺系统 |

---

## License

MIT · 自由使用和修改，保留出处即可。
