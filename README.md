# Research Partner（研究合伙人）

一个兼顾**主动澄清目标、关键取舍协商、原始证据追溯与结论证伪**的研究型 Agent Skill，兼容 **Antigravity**、**Codex** 及其他遵循 [Agent Skills](https://agentskills.io/) 规范的 AI 助手。

它致力于把 AI 从“直接生成看似完整但未经核验的报告”转变为真正可靠的研究搭档：不瞎猜需求、不拿二手转载充当独立交叉验证、不掩盖分歧与局限。

---

## 核心特性

- **三分类克制提问（不机械盘问）**：每次行动前先区分**自行处理**（公开事实、常规核验、口径冲突自行追查）、**默认推进**（可逆小缺口说明默认值直接做）与**主动提问**（仅在会改变研究主线或涉及用户专属权衡时一轮问 1–3 个最关键问题，并给出 2–3 个真实可行的方案、收益代价与推荐项）。
- **四阶段严谨研究流**：
  1. **界定问题与分配精力**：一句话明确用途与行动边界，从反常与分歧切入，按信息价值分配精力。
  2. **先定方法，再取证与核验**：先定纳入/排除标准与指标口径再看结果；回到一手原始材料；横向核验作者、资助、利益冲突与撤稿状态；按底层数据源去重；前后追踪奠基文献与最新修订。
  3. **补齐比较、证伪与反转检验**：同时看成功与失败案例及阴性结果；用最强反例与替代解释尝试推翻核心结论；给出定量或可观察的结论反转条件。
  4. **独立质疑、双向审引用与交付**：强制反方二遍审阅；从论断查引用 + 从引用查论断双向核查；开篇直答利害、结论与置信度，事实/假设/推论/建议邻近挂钩。
- **渐进式披露（Progressive Disclosure）**：核心指令精炼在 `SKILL.md` 中，交互范例与证据核查表拆置于 `references/` 按需加载，节省上下文窗口。

---

## 适用与不适用场景

- **适用**：需要多来源证据、比较判断或研究设计的深度调研、课题选题、文献综述、行业与竞品分析、技术选型、研究报告核查与审计。
- **不适用**：普通单点事实查询、纯文本翻译、单篇摘要或常规代码修改。

---

## 仓库结构

```text
research-partner/
├── SKILL.md                  # 核心技能指令（工作流、决策协议、工具协同与交付规范）
├── README.md                 # 项目说明与安装使用指南
├── agents/
│   └── openai.yaml           # Codex 界面元数据（显示名称与默认提示词）
└── references/
    ├── dialogue.md           # 6 类典型协作与澄清场景示例（含技术选型硬约束缺失）
    └── evidence.md           # 证据工作表、4 类任务专项核查、反转演算与双向审阅方法
```

---

## 安装方法

### 1. Antigravity

**全局安装**（所有项目通用）：

- Windows (PowerShell)：
  ```powershell
  git clone https://github.com/yapengxue666/research-partner.git "$env:USERPROFILE\.gemini\config\skills\research-partner"
  ```
- macOS / Linux：
  ```bash
  git clone https://github.com/yapengxue666/research-partner.git ~/.gemini/config/skills/research-partner
  ```

**项目级安装**（仅当前仓库生效）：

将本仓库克隆至项目根目录的 `.agents/skills/research-partner/` 即可。

### 2. Codex

将本仓库克隆至 Codex 的本地 Skills 目录（如 `~/.codex/skills/research-partner`），即可通过 `$research-partner` 或默认提示词调用。

---

## 快速使用示例

- **深度调研与行业分析**
  > “用 `research-partner` 帮我调研国内外开源 Agent 框架的企业级落地现状，先澄清我的使用场景再展开。”
- **技术选型**
  > “帮我做一次向量数据库选型调研，对比托管方案、开源分布式方案和 pgvector 路线，给出结论反转条件。”
- **研究报告 / 论文核查**
  > “用 `research-partner` 审计这份行业分析报告，逐条核对关键数据的原始出处、同源转载和推断漏洞。”
