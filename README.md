# AGENTS.md

> **AI Agent 工程协作规约 (Single Source of Truth)**

本仓库旨在沉淀和演进规范 AI Agent（Claude Code、Codex、Antigravity 等）在工程项目中的行为准则与人机结对规范。以 **Entropy Reduction (熵减)** 为核心哲学，通过认知心法、架构战略与标准化执行流水线，对抗软件系统的无序熵增。

---

## 🏛 规范架构体系 (道 · 法 · 术)

![规范架构体系：道 → 法 → 术](./docs/diagrams/agents-architecture/agents-architecture.svg)

> 🖱️ [交互版图表](./docs/diagrams/agents-architecture/agents-architecture.html)（亮/暗主题自适应 · 缩放聚焦 · 关系追溯，下载后本地打开；图表源文件见 [agents-architecture.json](./docs/diagrams/agents-architecture/agents-architecture.json)）

- **道 (Mindset)**：确立系统的第一性原理，将“熵减”作为底线，警惕因表达与决策混乱带来的巨大商业与协作损失；一切文本产出要像活人写的，不以「没有 AI 味」为达标。
- **法 (Strategy)**：提供架构级思考定式，主张“Plan-First Default”与“Verification Before Done”，提倡多模型复合嵌套与算力换空间。
- **术 (Tactics)**：固化可落地的标准化 SOP，包含文本产出规约（活人气息四判据与换项目测试）、严格的包管理工具链（统一 `uv` 与 `pnpm`）、Git / Issue 纪律、图文并茂的可视化规范、文档架构与内容现行态约束以及浏览器验证安全红线。

---

## 📂 仓库结构与细分规范

本仓库采用“核心总纲 + 垂直细分规约”的解耦架构：

| 文件 / 规范                                                     | 核心内容说明                                                                                          |
| ----------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **[全局总纲](./AGENTS.md)**                                     | 协作协议核心定义源，统领“道、法、术”全局行为边界。                                                    |
| **[表达逻辑模型](./docs/structured-expression-framework.md)**   | 融合 PREP、金字塔原理、SCQA、STAR 四大模型，定义多层级复合嵌套表达体系。                              |
| **[自然语言表达规范](./docs/plain-language-specifications.md)** | 以五层 37 条可判定规则删净叙述性产出里的 AI 腔与中文翻译腔，并用活人气息四判据（挂事实、给取舍、留坑、像对同事说话）与换项目测试保证文本像活人写的。 |
| **[术语与本地化规范](./docs/terminology-specifications.md)**    | 坚持语义保真与认知熵减，约束 Harness、Agent 等专业术语强制保留英文原词。                              |
| **[内容现行态规范](./docs/content-currency-specifications.md)** | 文档正文只承载现行态，版本与变更痕迹仅由 Git 历史承载；含四类禁止形态、载体与合法性豁免及 grep 判据。 |
| **[Markdown 源码排版规范](./docs/markdown-source-layout-specifications.md)** | 正文一段占一个物理行，句内与句间均禁手动折行；含豁免清单、反方回应、正负例与 awk 检测门禁等。 |
| **[文档架构规范](./docs/document-architecture-specifications.md)** | 约束单篇文档体量预算（6 章上下、硬上限 8 章、正文 ≤ 6,000 字）与总分/总分总自解释结构；含统计口径、豁免清单、拆分路径与检测门禁。 |
| **[浏览器验证协议](./docs/browser-validation.md)**              | Agent 浏览器自动化与真实用户登录态安全协议，明确 OAuth / Sandbox 红线。                                   |
| **[学术引用规范](./docs/reference-specifications.md)**          | 核心决策追溯所必须遵循的 IEEE 标准引用格式。                                                          |
| **[全局同步脚本](./sync.sh)**                                   | 一键将本仓库规约与细分文档应用/分发至本机全局环境。                                                   |
| **[统一 RSI 机制](https://github.com/ThreeFish-AI/rsi)**（外部仓） | 自改进经验沉淀回路的唯一机制源：注册仓库路由表、G0–G4 门禁与 PR 后上下文自动审阅。                  |

---

## 🚀 本机全局一键应用

为了使本地 AI Agent 工具（如 Codex）在任何工程目录下均能自动加载本套规约，可通过根目录脚本快速应用：

```bash
# 1. 直接复制模式（静态快照）
./sync.sh

# 2. 符号链接模式（推荐：本仓库变更后，全局实时联动生效）
./sync.sh --link
```

### 映射路径说明

- `AGENTS.md` $\rightarrow$ `~/.codex/AGENTS.md`（Codex 全局系统规则）
- `AGENTS.md` $\rightarrow$ `~/.pi/agent/AGENTS.md`（Pi 用户级上下文文件，agent dir 可由 `PI_CODING_AGENT_DIR` 指定）
- `docs/*.md` $\rightarrow$ `~/.agents/docs/*.md`（跨项目共享的细分规范与事实源）
- Claude Code：读取 `~/.claude/CLAUDE.md` 作为全局上下文，本脚本不自动接线，需手动接入（如 `ln -sf ~/.codex/AGENTS.md ~/.claude/CLAUDE.md`；接入前先与既有个人内容合并备份）

---

## 🤝 适用智能体生态

- **Claude Code**：支持 Skills 与自定义 Slash Command（如 `commit` Skill 对应的 `/commit`）；全局上下文可经 `~/.claude/CLAUDE.md` 手动锚定（见上方「映射路径说明」）。
- **Codex**：读取 `~/.codex/AGENTS.md` 实现全生命周期编码约束。
- **Antigravity / Gemini CLI**：严格遵循规划先行、子代理编排与交付自证定式。
