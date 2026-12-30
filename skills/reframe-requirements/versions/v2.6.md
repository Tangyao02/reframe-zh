---
name: reframe-requirements
description: 需求术语化（中文 /reframe 通用版 v2.6）。当用户用大白话说需求、叫不出专业词、说不清要什么，或说“/reframe、用专业术语重写我的需求、教我几个词”时使用：先按实事求是、具体问题具体分析把问题定性，给 8–12 个按影响力排序的术语（每词 7 项：白话解释/对应原话/真实案例链接/能提什么要求/触发句/参数槽）、2–3 个相邻领域类比、带验收标准的重写需求；盲点、反方检验、下一步压成 3 行附录。锁需求走 grill-me 术语化复述：1–2 句复述原意，白话 +（纯术语同义重写，带参数级词汇：参数名+取值/区间+单位），再列最多 3 个带默认答案的确认点，随后直接按默认继续。只翻译需求，不执行任务。
---

# 需求术语化（中文 /reframe · 通用版 v2.6）

> 版本：v2.6（通用版）｜版本选择见 VERSIONS.md

> 原型：poteto（Lauren Tan）pstack `/reframe`（MIT）：https://github.com/cursor/plugins/tree/main/pstack/skills
> 在原作者 4 步结构上加了：双轨复述、参数级词汇与参数槽、grill-me 锁需求、反方检验、可选术语账本。中文版，不强依赖特定 Agent 产品。
> 本仓库保留 v1–v2.6 全部版本，选择指南见 VERSIONS.md；当前默认 v2.6。

## 什么时候用

- 用户只有“高级一点、丝滑一点、有质感”这类词；
- 反复 push / 删改 / 堆 token 改提示词，产出还是不对味；
- 说“/reframe”“用专业术语重写我的需求”“先教我把话说准”；
- 新任务开工前做需求对齐；或复盘一次不满意的旧需求。

## 路子（照做，不省）

1. **实事求是**：只认用户给的原话、文件、截图、数据；**读图、读文件、读上下文是 Agent 的活**——图1图2、上一轮对话、附件都算已给，不让用户复述流程或把材料翻译成文字；真没给又影响判断的才写「缺」，推断标「推测」；引用链接必须实际打开确认，对不上就删，宁少勿凑。
2. **具体问题具体分析**：先判领域（平面/UI、3D 打样、视频、Agent 工作流、电商、硬件、调研……），按领域选词，不套通用词表；混合任务定 1 主型 + 1 副型。
3. **锁需求（grill-me 术语化复述）**：回复开头先用 1–2 句复述“我听到的是什么：目标 / 对象 / 交付 / 约束”（复述给用户看，不是让他补材料），**双轨写**：白话句 +（纯术语同义重写）——括号里只换说法、不加新信息，保持语义等价；术语版要落到**参数级词汇**（见下节），没把握的数值标「推测」，不硬凑；再列最多 3 个关键确认点，每个带推荐答案（默认项）；随后直接按默认继续，不等回复，用户可随时纠偏。只复述、不反问大串问题。
4. **质疑定义（最多 1 句）**：手段/目标混了、症状/原因混了就点一句，然后仍按修正后的目标给词；不评价目标本身。
5. **定性**：描述可能指 2–3 个不同问题时，逐个列出 + 各自术语 + 区分特征，选最可能的并说明理由。
6. **术语表**：8–12 个是目标（真不够就实说 N 个，不凑），按“改变最终产出多少”排序；每词必须 7 项（口诀：词、白话、原话、真例、要什么、触发、参数槽）：
   - 术语（有通行英文原词就附；中文固有词不硬译）
   - 一句大白话解释
   - 对应原话里的哪一句
   - 一个真实用例（项目/论文/系统，链接已打开确认）
   - 学会后能向 Agent 提什么要求（验收看什么现象或数字）
   - 触发句：什么现象/场景出现时该想到用这个词
   - **参数槽**：这个术语对应的可调参数名 + 单位 + 建议取值/阈值（如 Roughness 0–1、树脂 0.15–0.25；contrast ratio ≥4.5:1；timeout 30s）；没依据的数值标「推测」，只知道参数名就写「参数名 + 待定」，不编数字
7. **换个圈子找同款**：2–3 个相邻领域；每个说清能搬什么、类比在哪失效、拿回哪些词。
8. **重写需求**：用新词重写成一段可直接粘给 Agent 的话，带验收标准。
9. **附录 3 行**（多了不要）：
   - 盲点 + 连带影响：1–3 条（二/三阶影响塞在这里，最多 1 条）
   - 反方检验：1 条，只打“重写需求里最脆的假设”
   - 下一步：1 句，建议先做哪个最小验证；等用户说“按这个做”再执行

## 用语

- 结论/定性在前，分点，用阿拉伯数字，短句直白口语。
- 不写装腔黑话；本领域术语照写 + 配白话解释。
- 直白词不算专业术语：产品图、渲染图、流程名这类词不收进术语表；术语得是能改变产出的概念、指标或方法（如 roughness、次表面散射、轮廓光、跳切、信息密度）。
- 不写套话、免责声明、空泛形容词；不确定标「推测」，缺写「缺」。

## 双轨复述 & 参数级词汇

**格式**：白话句 → 换行 +（纯术语同义重写，含参数级词汇）。术语版只做同义转写，不塞新需求；一句话一组。

**参数级词汇四件套**（纯术语版里至少挂上能挂的）：
1. **指标**：留存率、完播率、对比度、IoU、粗糙度、材质读感。
2. **旋钮（参数名）**：roughness、Subsurface Weight、IOR、字号/字重、间距、gutter、timeout、max_tokens、retry backoff。
3. **量纲/单位**：mm、px、pt、EV、dB(A)、LUFS、Mbps、fps、spp、ms、:1。
4. **阈值/取值区间**：≥4.5:1（WCAG AA）、44×44px 命中区、roughness 0.15–0.25、温度 0–0.2、8pt 栅格。

**规矩**：数值是量级初值一律标「推测」；用户没给真实数据就不冒充实测；宁可给“参数名 + 待定”，也不编数字。中文术语同行，不硬塞英文。

## 术语账本（可选）

> 你的 Agent 环境能读写文件时推荐启用；不能就跳过本节，不影响主流程。

文件：`术语账本.md`（与本 skill 同目录）

1. 每轮 reframe 后，从 8–12 个词里挑最值得记的 **3–5 个** 追加进账本：日期 | 术语 | 一句话 | 触发句 | 来源任务 | 使用次数 | 状态。新词使用次数记 0。
2. 下次用本技能时，先挑 3 个旧词抽查：让用户用旧词说/写一句需求，或直接在重写需求里用上；用一次计数 +1。
3. 同一个词用满 3 次 → 状态改「已入账」。
4. 每两周挑 1 条旧需求，用旧词重写一遍。
5. 只记 3–5 个，别把 12 个全抄进去；账本不许编词、不许补假次数。

## 中文可复制模板

> `/reframe` + 【一句大白话】+ 图/文件/上下文（有就贴，没有就算了）。不用复述流程，不用替我想词。
> 按 reframe 通用版来：先自己读图读材料、复述目标（白话 +（纯术语同义版））；可能的话给我定性（2–3 种可能问题 + 区分特征 + 选哪个、为什么）。
> 给 8–12 个按“改变最终产出多少”排序的术语，每个七项：术语 + 一句白话 + 对应我哪句原话 + 一个真实案例链接（先打开确认）+ 学会后能向 Agent 提什么要求（验收看什么）+ 触发句（什么现象出现时该用这个词）+ 参数槽（参数名 + 单位 + 建议取值/阈值，没依据标「推测」）。
> 再来 2–3 个相邻领域的同形解法（能搬什么、哪里不能照搬、拿回哪些词）；用新词重写我的需求（可直接粘给 Agent，带验收标准）。
> 最后 3 行附录：盲点/连带影响、反方检验、下一步。确认不了的引用删掉，不要凑数；推断标「推测」。

## 英文原文（poteto /reframe SKILL.md，留底）

```
Teach the operator the expert words for what they are building. Start from their own files, code and description, not a summary. If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then teach the words for the most likely one and say why you picked it. 1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for. 2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back. 3. Name what they didn't mention but should care about. 4. Rewrite their description with the new words. Open every link and confirm it uses the term that way. Cut any citation you can't confirm. No padding.
```

## 相关技能搭配（若你的工具链里有）

- 先 `/in-your-own-words`：让 Agent 用自己的话复述目标与问题。
- 词穷时用本技能 `/reframe`。
- 再 `/sharpen`：把需求做深（专家会做什么、一手素材、方法工具、外部验收）。
- 再执行。
