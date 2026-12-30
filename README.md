# reframe-zh

**中文 /reframe：把“说不清的需求”翻译成专业术语，再改写成能直接交给 Agent 的需求。**

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)

> 基于 poteto（Lauren Tan）pstack 的 [/reframe](https://github.com/cursor/plugins/tree/main/pstack/skills/reframe)（MIT）做中文改写与扩展。
> 本仓库新增部分采用 **MIT + No Capture（MITNC-1.1）**：除了被排除的 AI 厂商及其关联方，任何人都可以免费使用、修改、分发、商用。

---

## 它解决什么问题

你只有一句“**高级一点、有质感、像树脂**”，反复改提示词还是不对味。

`reframe-zh` 让 Agent 先把你那句话里的问题**定性**，教你 **8–12 个真正能改变产出的专业词**，再用这些词把你的需求重写一遍。它**只翻译需求，不执行任务**。

## 和原版 /reframe 的区别

| 原版 /reframe | 本版新增 |
|---|---|
| 8–12 术语 + 邻接领域 + 盲点 + 重写 | 全保留，并补上下面 5 层 |
| 无 | **双轨复述**：白话句 +（纯术语同义重写） |
| 无 | **参数级词汇**：每个术语带「参数槽」= 参数名 + 单位 + 建议取值/阈值 |
| 无 | **grill-me 锁需求**：1–2 句复述原意 + ≤3 个带默认答案的确认点，直接干 |
| 无 | **反方检验**：只打重写需求里最脆的假设 |
| 无 | **术语账本**（可选）：每轮记 3–5 词，用满 3 次算入账 |

## 安装

把 `skills/reframe-requirements/` 整个目录放进你的 Agent 技能目录即可：

```bash
# Claude Code（用户级）
cp -r skills/reframe-requirements ~/.claude/skills/

# 或 Cursor（项目级）
cp -r skills/reframe-requirements .cursor/skills/
```

没有 skills 目录的工具：把 `SKILL.md` 正文贴进系统提示词 / 自定义指令，同样能用。

## 怎么用

```
/reframe 你的 3D 模型渲染图没达到我想要的效果“树脂”
```

有图、有文件、有上文就直接附上，**不用复述流程**——读图读材料是 Agent 的活。

**输出长什么样（节选）**

> 我听到的是：你要的是树脂感没出来，现在像石膏。
> +（材质读感（material read）不一致：目标为树脂的次表面散射响应，当前呈哑光石膏样；Roughness 0.15–0.25、Subsurface Weight 0.2–0.4、IOR 1.50——数值为量级初值，标「推测」。）
>
> **3) 粗糙度（roughness）**
> - 白话：表面有多糙，越糙高光越散。
> - 原话：“没达到我想要的效果”
> - 要什么：高光是小而亮的点，不是一大片糊光。
> - 触发：高光糊成一片、看着像石膏时。
> - **参数槽：Roughness 0–1（0=镜面，1=全漫反射）；树脂 0.15–0.25，石膏感常 ≥0.6（推测）**

完整例子见 [`examples/`](examples/)。

## 版本选择（v1 – v2.6 全保留）

仓库保留 **8 个完整版本**，可按需选用，默认 **v2.6**：

| 想省事 → | 想学词 → | 想严谨 → | 全都要 → |
|---|---|---|---|
| v1 / v2.2 | v2.1 / v2.4 | v2.3 | v2.5 / **v2.6** |

- 说一句「**reframe 用 v2.3**」→ Agent 按 `versions/v2.3.md` 执行
- 长期偏好：把 `VERSIONS.md` 里那句「默认用 vX.Y；点名就切」贴进你的 Agent 记忆 / CLAUDE.md / AGENTS.md
- 连**答复框架**一起写进记忆：用 [`skills/reframe-requirements/MEMORY_RULES.md`](skills/reframe-requirements/MEMORY_RULES.md) 里的可粘贴块（双轨复述 + ≤3 个默认确认点）
- 完整对照表与切换方法见 [`skills/reframe-requirements/VERSIONS.md`](skills/reframe-requirements/VERSIONS.md)

## 仓库结构

```
reframe-zh/
├─ skills/reframe-requirements/
│  ├─ SKILL.md          # 当前默认版（= versions/v2.6.md）
│  ├─ VERSIONS.md       # 版本选择指南 + 偏好指令
│  ├─ MEMORY_RULES.md   # 答复框架记忆规则（可粘贴块）
│  └─ versions/         # v1.md … v2.6.md 全部 8 个版本 + ACTIVE
├─ examples/            # 3 个 before/after 示例
├─ LICENSE              # MITNC-1.1
├─ THIRD_PARTY_NOTICES.md
└─ CHANGELOG.md
```

## Credits & License

- 原型：poteto / [pstack `/reframe`](https://github.com/cursor/plugins/tree/main/pstack/skills/reframe)，MIT © 2026 Lauren Tan
- 中文改写与扩展：© 2026 Tangyao02，[MITNC-1.1](LICENSE)（来自 [the-shop/mitnc](https://github.com/the-shop/mitnc)）
- 上游 MIT 部分不受 MITNC 限制，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

English: see [README.en.md](README.en.md).
