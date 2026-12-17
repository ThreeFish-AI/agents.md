# Document Architecture Specifications (文档架构规范)

> **文档定位**：本文是单篇文档宏观架构、体量预算与章节编排的**唯一详尽来源 (Single Source of Truth)**。[AGENTS.md](../AGENTS.md) 中仅保留摘要级指针，核心口径、豁免边界、拆分路径与机器检测脚本均以本文为准；跨载体的表达推理模型以 [Structured Expression Framework](./structured-expression-framework.md) 为准，段内词句质感以 [Plain Language Specifications](./plain-language-specifications.md) 为准，物理行布局以 [Markdown Source Layout Specifications](./markdown-source-layout-specifications.md) 为准。

---

## 🎯 总览：定位、适用范围与豁免边界

单篇文档如果一味纵向拉长、横向堆砌十几个松散章节，读者很难一眼建立心智模型，Agent 检索与维护时也会因 Context Window 稀释和边界不清而反复漏改。本规范从**体量预算**与**结构秩序**两个正交维度治理单篇 Markdown 文档的宏观架构：正文一级章节保持在 **6 章上下（硬上限 8 章）**，正文总字数**不得超过 6,000（中文字数 + 英文单词数）**，章节骨架按**总分**或**总分总**有序组织并做到目录自解释。

### 适用范围

治理对象为**一切面向人类阅读或人机协同维护的 Markdown 论述与工程文档**：仓库 README、架构与设计方案、RFC、技术规约、操作手册（Runbook / SOP）、调研报告与复盘文档。

不在辖域：代码注释（由 [AGENTS.md](../AGENTS.md)「Comments」条目治理）、Git commit message 与 PR/Issue 短评（文本质感由 [Plain Language Specifications](./plain-language-specifications.md) 治理）、非 Markdown 资产文件（Archify 图源 JSON / SVG / HTML、`.mmd` 图源）。

### 豁免清单与存量演进

为防豁免被滥用成超长文档的逃生口，仅下列载体豁免 6,000 字或 8 章硬上限；所有豁免载体仍须维持清晰的标题层级与可检索结构：

| 载体类别 | 边界与附加约束 |
| :--- | :--- |
| 自动生成文档 | 由代码或契约机械导出的 OpenAPI/Swagger 文档、Protobuf/Schema 字典、自动生成索引；不可夹带手工长篇叙事 |
| 单文件追加型专用载体 | 按时间或条目线性增长的专用文件：`CHANGELOG.md`、`docs/.agents/issue.md`、`docs/.agents/knowledge-map.md` |
| 宿主强制单文件入口 | 因 Agent 宿主加载机制必须单文件注入的全局总纲（如 `AGENTS.md`、`CLAUDE.md`）；仍须通过「核心原则 + 指针」把细则下沉至子文档，严禁将长细则直接塞进入口文件 |
| 查表型规则词典（有条件豁免） | 主体为大规模离散查表条目而非线性叙事长文的参考词典（如 [Plain Language Specifications](./plain-language-specifications.md) 的规则全集）；须在文首显式声明参考词典定位，正文一级章节数仍须遵守上限，且仅在拆分会破坏跨条检索原子性时保留单文件 |

**存量文档处置**：新建文档一律严格执行本规范；已有存量文档若当前超出章节或字数上限，不因本规范生效而触发无故推倒重写，统一在下次实质改版时按「超限处置」路径逐步收敛。

---

## 📏 规模预算：章节上限与 6,000 字正文口径

认知心理学研究表明，人类工作记忆一次只能稳定持有约 4 个核心信息组块（扩展上限约 7±2 个）<sup>[[1]](#ref1)</sup><sup>[[2]](#ref2)</sup>，线上阅读又以扫读为主<sup>[[3]](#ref3)</sup>。单篇文档一旦章节过多或篇幅过长，目录本身就失去导航作用。

### 章节数预算

1. **统计对象**：文档正文中除代码块与文末 `References` / `参考文献` 外的全部一级章节（ATX 二级标题 `## `）。文档唯一主标题 `# ` 不计入章节数，`### ` 及以下属章内细化层次。
2. **推荐区间与硬上限**：正文一级章节以 **6 章**为设计中心，推荐 **4–7 章**，**硬上限 8 章**。短文档 2–3 章只要总分清晰即合规，禁止为了凑近 6 章人为切碎章节；一旦超过 8 章，必须合并同维度章节、下沉为章内 `###` 小节或拆分文档。
3. **标题层级深度**：整篇文档唯一使用一个 `# ` 主标题，正文层次控制在 `##` → `###` → `####`（最深四级），严禁出现五级及以上标题（`#####`）或跳级嵌套（如 `##` 下直接跳 `####`）<sup>[[5]](#ref5)</sup><sup>[[6]](#ref6)</sup>。

### 6,000 字正文总字数口径

**计算公式**：`正文总字数 = 中文字符数 + 英文单词数`，硬上限为 **6,000**；达到 **4,800** 时触发拆分预警，建议提前规划结构收拢或拆篇。

- **中文字符数**：统计全部 CJK 统一表意汉字（Unicode `[\u4e00-\u9fff\u3400-\u4dbf]`），不含中文全角标点与空白字符。
- **英文单词数**：统计连续拉丁字母与数字组成的词元（正则 `[A-Za-z0-9]+(?:[-'_][A-Za-z0-9]+)*`），如 `Plan-First`、`uv`、`6000` 各计 1 词。

为防止代码片段、长 URL 或权威参考文献挤占正文预算（倒逼作者删证据、少写引用），正文纳入与剔除边界定死如下：

| 类别 | 处理方式 | 具体覆盖范围 |
| :--- | :--- | :--- |
| 纳入正文 | 计入 6,000 上限 | 各级标题文本、普通段落、列表项、引用块正文、GFM 表格单元格文字、链接显示文本 `[文本]`、行内代码内的标识符文本 |
| 剔除项 | 不计入正文 | 文件头 YAML/TOML Front Matter、Fenced Code Block（三反引号或三波浪号代码块）、Display Math（`$$...$$`）、HTML 注释与标签本体、Markdown 语法符号、链接目标 URL 与独立链接引用定义、文末 `References` / `参考文献` 节的书目元数据 |

**反规避条款**：严禁为绕过 6,000 字上限把大段叙述性散文塞进 Fenced Code Block 或外链图片；代码块只承载真实代码、命令、日志、配置或结构化图示。

---

## 🧭 结构秩序：总分排布、阅读动线与目录自解释

规模受控只是底线，章节排布是否有条理直接决定文档能不能一次读通。写作前先定骨架，再填正文，严禁边想边写把主题横向堆成大杂烩。

### 顶层骨架：总分与总分总

- **开篇「总」**：首屏导语或第 1 章必须先给全局视图，交代文档定位、核心结论或全局模型、适用与不适用边界，让读者 30 秒内建立全貌预期，不直接把零散细节点甩在开头。
- **中段「分」**：主体章节按 MECE 原则做正交展开，确保同级章节互不重叠、主线无缺口。全文须选定一条一致的逻辑主轴贯穿中段，不混装不同体裁<sup>[[7]](#ref7)</sup>：
  - **概念与因果递进轴**：总览与边界 → 核心原则与机制 → 例外与约束 → 验证与门禁（适合规约、架构说明、RFC）；
  - **生命周期与执行轴**：前提与总览 → 分阶段流程（输入 → 处理 → 输出）→ 异常与回退 → 运维与校验（适合 Runbook、SOP、接入指南）；
  - **问题、方案与权衡轴**：背景与核心冲突（SCQA）→ 方案选型与架构 → 关键实现细节 → 风险与边界 → 落地计划（适合技术方案、调研报告、故障复盘）。
- **尾章「总」（可选，禁复述废话）**：采用「总分总」时，尾章承担整合收束职责，只允许承载落地检查清单、验证门禁、下一步行动、已知局限或与其他文档的协作边界，**严禁设同义复述前文的“总结”章**（与 [Plain Language Specifications](./plain-language-specifications.md) D3 保持一致）。

### 符合人类习惯的阅读动线

1. **由总到分、由为何到如何**：先讲目标与设计依据，再讲具体操作与边缘 Case，把主路径放在前面，例外与排障放在后面。
2. **禁前向未定义引用**：前章不得依赖后章才首次定义的核心概念或内部代号；读者顺着章节从上往下读应一路贯通，不需要来回跳页查定义。
3. **颗粒度均衡、禁杂项垃圾章**：同级 `##` 章节应处在相近的抽象层级，不把两三行的零碎提示升格为独立大章，也不把多个无关话题塞进「其他」「补充说明」「杂项」式兜底章。

### 目录自解释性 (Self-Explanatory TOC)

把一篇文档的全部 `##`（及关键 `###`）抽出来单独排成目录，读者不点开正文就能还原「文档边界 → 推进主线 → 每章职责」<sup>[[5]](#ref5)</sup>。

- **标题直述内容与角色**：每个章节标题明确点出该章回答的问题或交付的产物（如「超限处置：压缩、收拢与正交拆分路径」），不用「概述」「详细说明」「相关内容」「思考与探索」这类脱离上下文就失去含义的空标题（联动 [Plain Language Specifications](./plain-language-specifications.md) D5、D6）。
- **编号与语义并存**：需要交叉引用的长文档可保留章节编号，但编号后必须紧跟信息量充分的标题文本，禁止只用「一、背景」「二、分析」「三、方案」充当路标。

---

## ✂️ 超限处置：压缩、收拢与正交拆分路径

文档逼近或超过 8 章、6,000 字时，**严禁靠删减关键事实、隐藏边界条件或砍掉验证步骤来硬凑达标**。遵循渐进披露原则（Progressive Disclosure）<sup>[[4]](#ref4)</sup>，按以下三步依次处置：

1. **第一步：压缩表达密度（治冗长）**
   - 按 [Plain Language Specifications](./plain-language-specifications.md) 清除空话、重复论证与套话，把大段平铺比较压缩为对比表，把复杂关系沉淀为 Archify 图表；
   - 核查正文是否复制了其他文档已有的定义（违反 SSOT），将副本替换为相对路径指针（[AGENTS.md](../AGENTS.md)「Direct Hyperlinking」）。
2. **第二步：合并同维章节、理顺层级（治章数膨胀）**
   - 当字数未超 6,000 但一级章节超过 8 章时，通常是因为把同一维度的子主题拆成了平级 `##`（例如把「工具选型」「配置方式」「常见报错」散落成三章）；
   - 将同族主题归并为同一 `##` 下的 `###` 小节，确认归并后每章职责唯一且颗粒度均衡。
3. **第三步：按正交维度拆分文档（治体量越界）**
   - 经前两步收敛后正文仍超 6,000 字，说明单篇承担了过多职责，按「核心总纲（Hub）+ 垂直子文档（Spokes）」拆分，与本仓库「`AGENTS.md` + `docs/*.md`」架构同构；
   - 拆分优先按受众或 Diátaxis 体裁切分（概念说明 / 操作步骤 / 参考字典各成独立文件）<sup>[[7]](#ref7)</sup>，或按正交子系统切分；
   - 总纲页保留全局架构、核心不变量与子文档导航表，全部子文档在项目 `docs/.agents/knowledge-map.md` 或仓库 `README.md` 索引表同步登记，跨文档引用一律使用相对路径链接，不留内容副本。

---

## 🔍 可判定性：机器门禁与目录自检

本规范采用「L3 确定性脚本 + L2 目录语义审阅」双层门禁：定量约束交给零依赖脚本自动拦截，结构秩序与自解释性交给目录快检清单核验。

### L3 机器检测脚本

下方 Python 3 脚本仅依赖标准库，零外部依赖，可直接用于本地自检、pre-commit 或 CI 门禁。脚本自动剔除 Front Matter、Fenced Code Block、Display Math、HTML 标签/注释、链接 URL 与文末 `References` 节，校验正文一级章节数（硬上限 8）、正文总字数（预警 4,800、硬上限 6,000）、标题深度（上限 `####`）与跳级；附加 `--toc` 参数可同步输出每篇文档的标题大纲用于目录自解释审阅。任一文件触发硬上限时返回 `exit 1`：

```python
#!/usr/bin/env python3
"""Check Markdown document architecture budgets (sections, body words, heading hierarchy)."""
import re, sys

MAX_H2, WARN_WORDS, MAX_WORDS, MAX_DEPTH = 8, 4800, 6000, 4
REF_RE = re.compile(r"^[^\w\u4e00-\u9fff]*(?:References(?:\s*\([^)]*\))?|参考文献)\s*$", re.I)

def analyze(path: str):
    raw = open(path, encoding="utf-8").read().replace("\r\n", "\n")
    text = re.sub(r"\A(?:---|\+\+\+)\n[\s\S]*?\n(?:---|\+\+\+)\n?", "", raw)
    lines, fence, in_math, in_ref = [], None, False, False
    headings, h1_cnt, body_h2, depth_err, skip_err, prev_lvl = [], 0, [], [], [], 0

    for idx, line in enumerate(text.splitlines(), 1):
        s = line.lstrip(" \t")
        if fence:
            if s.startswith(fence[0] * fence[1]) and s.strip() == fence[0] * len(s.strip()):
                fence = None
            continue
        m_fence = re.match(r"^(`{3,}|~{3,})", s)
        if m_fence:
            fence = (m_fence.group(1)[0], len(m_fence.group(1)))
            continue
        if s.startswith("$$"):
            if s.count("$$") % 2 == 1:
                in_math = not in_math
            continue
        if in_math:
            if "$$" in s:
                in_math = False
            continue
        m_h = re.match(r"^(#{1,6})[ \t]+(.+?)[ \t]*#*[ \t]*$", s)
        if m_h:
            lvl, title = len(m_h.group(1)), m_h.group(2).strip()
            if lvl == 2:
                in_ref = bool(REF_RE.match(title))
            elif lvl < 2:
                in_ref = False
            if not in_ref:
                headings.append((idx, lvl, title))
                if lvl == 1:
                    h1_cnt += 1
                elif lvl == 2:
                    body_h2.append((idx, title))
                if lvl > MAX_DEPTH:
                    depth_err.append(f"L{idx}:H{lvl}")
                if prev_lvl and lvl > prev_lvl + 1:
                    skip_err.append(f"L{idx}:H{prev_lvl}->H{lvl}")
                prev_lvl = lvl
        if not in_ref:
            lines.append(line)

    body = "\n".join(lines)
    body = re.sub(r"<!--[\s\S]*?-->", " ", body)
    body = re.sub(r"<[^>]+>", " ", body)
    body = re.sub(r"!\[([^\]]*)\]\([^)]*\)", r"\1", body)
    body = re.sub(r"\[([^\]]+)\]\([^)]*\)", r"\1", body)
    body = re.sub(r"\[([^\]]+)\]\[[^\]]*\]", r"\1", body)
    body = re.sub(r"(?m)^[ \t]*\[[^\]]+\]:.*$", "", body)
    body = re.sub(r"https?://\S+", " ", body)
    cjk = len(re.findall(r"[\u4e00-\u9fff\u3400-\u4dbf]", body))
    eng = len(re.findall(r"[A-Za-z0-9]+(?:[-'_][A-Za-z0-9]+)*", body))
    return h1_cnt, len(body_h2), cjk, eng, depth_err, skip_err, headings

show_toc = "--toc" in sys.argv[1:]
files = [a for a in sys.argv[1:] if a != "--toc"]
failed = False
for p in files:
    h1, h2, cjk, eng, derr, serr, headings = analyze(p)
    total = cjk + eng
    errs, warns = [], []
    if h1 > 1: errs.append(f"H1={h1}>1")
    if h2 > MAX_H2: errs.append(f"H2={h2}>{MAX_H2}")
    if total > MAX_WORDS: errs.append(f"words={total}>{MAX_WORDS}")
    elif total > WARN_WORDS: warns.append(f"words={total}>{WARN_WORDS}")
    if derr: errs.append("depth=" + ",".join(derr))
    if serr: errs.append("skip=" + ",".join(serr))
    tag = "FAIL" if errs else ("WARN" if warns else "PASS")
    if errs: failed = True
    detail = " ".join(errs + warns)
    print(f"[{tag}] {p} | H2={h2} | words={total} (cjk={cjk}, en={eng})" + (f" | {detail}" if detail else ""))
    if show_toc or errs:
        for idx, lvl, title in headings:
            if lvl <= 3:
                print(f"  {'  ' * (lvl - 1)}{'#' * lvl} {title} (L{idx})")
sys.exit(1 if failed else 0)
```

**已知脚本边界**：4 空格缩进的无围栏代码块（indented code block）不会被剔除、Setext 下划线标题（`===` / `---`）不会被识别为标题，本规约体系统一采用 Fenced Code Block 与 ATX `#` 标题即可完全规避；把大段散文塞进代码块绕过计数的违规行为由 L2 审阅拦截。

### 结构正负例对比 (Before / After)

**负例（横向堆砌、11 章失控、标题空洞且带复述总结）**：

```markdown
## 概述
## 背景补充
## 安装步骤
## 配置项说明
## 高级配置
## 环境变量
## 常见问题 1
## 性能调优
## 安全注意事项
## 其他说明
## 总结
```

问题：一共 11 章超过 8 章上限；「配置项说明 / 高级配置 / 环境变量」把同一维度切碎成三章；「概述 / 其他说明 / 总结」缺乏信息量且违背 D3/D5；安装、配置、调优与安全毫无递进主轴。

**正例（6 章总分总、逻辑递进、目录自解释）**：

```markdown
## 总览：系统定位、架构与前置条件
## 快速接入：安装、初始化与最小可运行验证
## 核心配置：配置项分层、环境变量与覆盖优先级
## 运行与调优：性能基线、资源配额与扩容策略
## 安全与排障：权限边界、常见故障定位与回退
## 上线前自检清单与延伸文档索引
```

改进：收拢为 6 章，呈现清晰的「总览 → 接入 → 配置 → 调优 → 安全排障 → 自检索引」生命周期主轴；只读这 6 个标题就能准确判断每章装什么、去哪里查；尾章落到可执行的上线自检与索引，而非空泛总结。

---

## 🤝 协作边界与落地清单

### 与其他规范的分工

- **与 [Structured Expression Framework](./structured-expression-framework.md)**：该框架定义跨场景的信息推理与表达模型（PREP / 金字塔 / SCQA / STAR，适用于汇报、对话、方案答辩）；本规范定义单篇 Markdown 文档的宏观体量预算（6 章上下、6,000 字上限）、章节编排与超限拆分路径。写文档时以本规范定篇幅与顶层章序，以该框架组织章内与段内论证逻辑。
- **与 [Plain Language Specifications](./plain-language-specifications.md)**：该规范治词句、段落与语气质感；本规范治单篇文档的宏观架构。两规范在以下交界点同向协同：总分总尾「总」服从 D3（禁复述式总结，只留行动、证据或边界），目录自解释服从 D5（标题写答案），长文档编号标题服从 D6（编号须配实义标题）。
- **与 [Content Currency Specifications](./content-currency-specifications.md)**：该规范治文档正文的内容时态（只留现行快照、禁枚举计数词失同步）；本规范治章节规模与编排，对象正交。
- **与 [Markdown Source Layout Specifications](./markdown-source-layout-specifications.md)**：该规范治源码的物理行布局（一段一行、禁手动折行）；本规范治篇章级结构与体量，二者互不替代、交付时同时过门。
- **与 [AGENTS.md](../AGENTS.md)「Knowledge Map」与「Direct Hyperlinking」**：文档因超限按「Hub + Spokes」拆分后，必须用相对路径互链并在 `docs/.agents/knowledge-map.md`（或仓库 `README.md` 索引表）登记，防止拆分产生孤岛文档。

### 新建与改版文档落地自检清单

1. **先画目录再落笔**：起草正文前先写出全部 `##` 标题，核对章数是否落在 6 章上下（硬上限 8 章）、主轴是否清晰、是否存在「其他 / 补充 / 总结」式空章。
2. **过一遍 L3 脚本**：正文写完后运行上文 Python 3 脚本（带 `--toc`），确认 `H2 ≤ 8`、`words ≤ 6,000`、标题层级 ≤ 4 且无跳级。
3. **做一次盲扫目录测试**：盖住正文只读 `--toc` 输出的标题大纲，判断陌生同事能否在 30 秒内看懂文档边界、章节次序和检索入口；若不能，重写标题或调整章序。
4. **超限立刻走三步处置**：命中 4,800 字预警或超过 6,000 字 / 8 章时，按「压缩表达 → 合并同维章节 → 拆分为 Hub + Spokes 并补齐索引链接」处理，不删减工程事实，也不把散文塞进代码块。

---

## References (IEEE)

<a id="ref1"></a>[1] N. Cowan, "The magical number 4 in short-term memory: A reconsideration of mental storage capacity," *Behav. Brain Sci.*, vol. 24, no. 1, pp. 87–114, 2001. [Online]. Available: https://doi.org/10.1017/S0140525X01003922.

<a id="ref2"></a>[2] G. A. Miller, "The magical number seven, plus or minus two: Some limits on our capacity for processing information," *Psychol. Rev.*, vol. 63, no. 2, pp. 81–97, 1956. [Online]. Available: https://pubmed.ncbi.nlm.nih.gov/13310704/.

<a id="ref3"></a>[3] K. Moran, "How Chunking Helps Content Processing," *Nielsen Norman Group*, Mar. 2016. [Online]. Available: https://www.nngroup.com/articles/chunking/.

<a id="ref4"></a>[4] J. Nielsen, "Progressive Disclosure," *Nielsen Norman Group*, Dec. 2006. [Online]. Available: https://www.nngroup.com/articles/progressive-disclosure/.

<a id="ref5"></a>[5] Google, "Headings and titles," *Google Developer Documentation Style Guide*. [Online]. Available: https://developers.google.com/style/headings.

<a id="ref6"></a>[6] W3C Web Accessibility Initiative, "Headings — Page Structure Tutorial," *W3C WAI*. [Online]. Available: https://www.w3.org/WAI/tutorials/page-structure/headings/.

<a id="ref7"></a>[7] D. Procida, "Diátaxis: A systematic approach to technical documentation authoring," *Diátaxis*. [Online]. Available: https://diataxis.fr/.
