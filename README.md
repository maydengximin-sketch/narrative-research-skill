# 叙事研究专项助手 · Narrative Research Skill

**🌐 [English](./README.en.md) | 简体中文**

> 一个面向 **Claude Code / Claude Agent** 的**叙事研究（Narrative Research / Narrative Inquiry）专项**方法学技能包。不是泛泛的质性研究，而是专门解决一件事：**如何把一个人（或少数人）被讲述的经验，作为有时间、有情节、有整体的"故事"来研究，而不是切碎成一堆主题码。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Lang](https://img.shields.io/badge/lang-中文%20|%20English-blue)
![Type](https://img.shields.io/badge/Claude-Skill-8A2BE2)
![Scope](https://img.shields.io/badge/覆盖-要不要用叙事→故事成文-success)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

> 给正在做叙事研究、却总在"这跟主题分析到底差在哪""才 3 个人怎么发表""怎么把碎访谈整理成一个故事""审稿说我太主观"上卡壳的你。

> 核心立场（贯穿全包）：**叙事研究的分析单位是"故事"，不是"码"。方法不是收集故事再切碎，而是把经验作为一个有情节的整体来理解。**

---

## 📑 目录

- [这是什么 / 解决什么痛点](#-这是什么--解决什么痛点)
- [它和"泛质性研究 / 扎根理论 skill"有什么不同](#-它和泛质性研究--扎根理论-skill-有什么不同)
- [内容结构](#-内容结构)
- [十二个环节能帮你做什么](#-十二个环节能帮你做什么)
- [安装与使用](#-安装与使用)
- [七条"破误区"原则](#-七条破误区原则)
- [方法学渊源](#-方法学渊源)
- [免责声明 / 贡献 / 许可](#-免责声明)
- [☕ 赞赏支持](#-赞赏支持)

---

## ✨ 这是什么 / 解决什么痛点

叙事研究是被"贴标签"最多的质性方法之一。很多论文写了"叙事研究"，却在这些地方翻车：

- 明明把故事**切碎成跨人主题码**，本质是主题分析，却自称叙事研究；
- 分不清自己在**"分析故事"还是"把资料编成故事"**（Polkinghorne 两路），审稿被挑；
- 访谈很碎，不知道怎么**情节化（emplotment）**成一个连贯的故事；
- 只会引用几句"金句"，**抽掉了情境**（时间性/社会性/地点）；
- 被问"才几个人怎么发表""太主观了吧""你怎么知道他没编"，**答不上来**；
- 讲一个人的故事，**匿名与忠实、伦理与反身性**不知如何处理。

这个 skill 把"一项经得起审稿的叙事研究该怎么做"沉淀成 Claude 能直接调用的技能包——**每个环节都带具体判定标准、正反例改写、追问清单和可套用模板**，让你少翻一次书、少踩一个坑。

## 🆚 它和"泛质性研究 / 扎根理论 skill"有什么不同

| | 泛质性研究 skill | 扎根理论 skill | 本 · 叙事研究专项 |
| --- | --- | --- | --- |
| 产物 | 主题/规范/信效度 | 一个解释性**理论** | 一个能解释结局的**故事** |
| 分析单位 | 主题/编码 | 概念/范畴 | **故事/生命/情节** |
| 独有 | COREQ、Kappa、混合方法 | 理论抽样、饱和、核心范畴 | 情节化 restory、三维空间、叙事真实、叙事伦理 |

> 三者可并用：**用 narrative-research 把"一个故事"读透，用 grounded-theory 把"一个理论"建起来，用 qualitative-research 把"整条链路"走全。**

## 📂 内容结构

```
narrative-research/
├── SKILL.md                                  # 技能主入口（Claude 自动读取）
├── references/                               # 12 份方法学子文档（用时先读）
│   ├── 00-should-you-use-narrative.md        # 你到底该不该用叙事研究
│   ├── 01-approaches-and-stance.md           # 五大取向与认识论立场
│   ├── 02-research-questions.md              # 叙事型研究问题：什么该讲成故事
│   ├── 03-sampling-and-whose-story.md        # 抽样与"谁的故事"：少而深
│   ├── 04-generating-field-texts.md          # 生成田野文本：如何"邀请故事"
│   ├── 05-emplotment-restorying.md           # 情节化与 restorying（精髓）
│   ├── 06-analysis-approaches.md             # 四种分析做法 + Polkinghorne 两路
│   ├── 07-critical-narrative.md              # 批判叙事：谁在故事里失声
│   ├── 08-trustworthiness-narrative-truth.md # 信实度与叙事真实
│   ├── 09-ethics-and-reflexivity.md          # 关系伦理与反身性
│   ├── 10-writing-and-viva.md                # 成文、呈现与答辩
│   └── 11-case-library.md                    # 四类真实研究骨架案例库
├── diagrams/
│   └── narrative-research-flow.md            # 操作循环/两路/三维空间/Labov/restory（Mermaid）
├── templates/
│   ├── narrative-interview-guide.md          # 叙事访谈提纲（邀请故事式）
│   ├── restorying-worksheet.md               # 情节化/restory 工作表
│   ├── three-dimensional-analysis-grid.md    # 三维空间分析网格
│   └── method-chapter-template.md            # 叙事研究方法章模板
├── README.md / README.en.md / LICENSE
```

## 🧭 十二个环节能帮你做什么

| 环节 | 你可以让我做的事 | 文档 |
| --- | --- | --- |
| 0 要不要用叙事 | 判断是否真需要"讲成故事"，避免包装成叙事研究 | `00` |
| 1 取向与立场 | 五取向选定与声明、检查全文自洽 | `01` |
| 2 研究问题 | 把"有多少"改写成"如何经历/如何转变" | `02` |
| 3 抽样 | "少而深"的目的抽样与论证，防审稿误伤 | `03` |
| 4 田野文本 | 设计叙事访谈——邀请故事而非一问一答 | `04` |
| 5 情节化 restory | 把碎片配置成能解释结局的连贯故事 | `05` |
| 6 分析做法 | 主题/结构/对话-表演/视觉 + 分清两路 | `06` |
| 7 批判叙事 | 加权力/边缘/社会正义/反身性视角 | `07` |
| 8 信实度 | 叙事真实观 + 效度四问 + 连贯性 | `08` |
| 9 伦理反身性 | 所有权/匿名困境/成员核查/位置性 | `09` |
| 10 成文答辩 | 把故事写成论文、方法章、答辩问答 | `10` |
| 11 案例库 | 疾病/教师/组织/文化出海四类骨架 | `11` |

## 🚀 安装与使用

作为 Claude Code / Claude Agent 的 skill 使用。把本仓库克隆到你的 skills 目录即可：

**macOS / Linux**
```bash
git clone https://github.com/maydengximin-sketch/narrative-research-skill.git \
  ~/.claude/skills/narrative-research
```

**Windows（PowerShell）**
```powershell
git clone https://github.com/maydengximin-sketch/narrative-research-skill.git "$env:USERPROFILE\.claude\skills\narrative-research"
```

装好后，直接对 Claude 说你的需求即可触发，例如：

- "我有几段深度访谈，想做叙事研究，帮我判断合不合适"
- "叙事研究和主题分析到底差在哪？"
- "帮我设计一份叙事访谈提纲，让对方愿意讲故事"
- "访谈很碎，帮我 restory 成一个连贯的故事"
- "叙事分析我该用哪种做法？"
- "审稿说我太主观 / 才 3 个人怎么发表，怎么回应？"
- "只讲一个人的故事，匿名和伦理怎么处理？"
- "帮我画三维叙事探究空间图 / 情节结构图"

> Claude 会按需读取对应 `references/` 文档，用里面的判定标准与模板来回答，而不是泛泛而谈。

## 🎯 七条"破误区"原则

1. **先判断要不要用叙事研究**——想找跨人主题就用主题分析，别包装。
2. **分清"分析故事"还是"编成故事"**（Polkinghorne 两路）。
3. **分析单位是"故事"，不是"码"**——保持整体与时序。
4. **情节化（emplotment）是精髓**——产物是能解释结局的故事，不是主题表。
5. **永远在三维空间里理解经验**——时间性/社会性/地点，别抽掉情境。
6. **叙事真实 ≠ 历史真实**——评连贯、可信、洞见，不是"是否属实"。
7. **研究者是共同建构者**——全程反身性 + 关系伦理。

## 📚 方法学渊源

- Clandinin, D. J., & Connelly, F. M. (2000). *Narrative Inquiry: Experience and Story in Qualitative Research*. Jossey-Bass.
- Connelly, F. M., & Clandinin, D. J. (1990). Stories of experience and narrative inquiry. *Educational Researcher, 19*(5), 2–14.
- Polkinghorne, D. E. (1995). Narrative configuration in qualitative analysis. *International Journal of Qualitative Studies in Education, 8*(1), 5–23.
- Riessman, C. K. (2008). *Narrative Methods for the Human Sciences*. Sage.
- Labov, W. (1972). *Language in the Inner City*. University of Pennsylvania Press.
- Pino Gavidia, L. A., & Adu, J. (2022). Critical narrative inquiry: An examination of a methodological approach. *International Journal of Qualitative Methods, 21*.
- Ollerenshaw, J. A., & Creswell, J. W. (2002). Narrative research: A comparison of two restorying data analysis approaches. *Qualitative Inquiry, 8*(3), 329–347.
- Kim, J.-H. (2016). *Understanding Narrative Inquiry*. Sage.

## ⚠️ 免责声明

本 skill 是**方法学辅助工具**，不替代你的学术判断、导师指导与目标期刊的具体规范。所有故事、情节、发现都必须**从你自己的田野文本中生成**——本仓库的案例骨架仅为体例示范，切勿套用现成结论。叙事研究涉及高度可辨识的个人经验，请严格遵守研究伦理与数据合规（`.gitignore` 已默认忽略常见数据文件，避免误传真实访谈数据）。

## 🤝 贡献

欢迎 Issue / PR：补充取向细节、修订判定标准、增加模板与流程图、改进翻译、报告错别字。学术圈一起把它打磨得更好。

## 📄 许可

[MIT](./LICENSE) — 自由使用、修改、分发，保留版权声明即可。

---

## ☕ 赞赏支持

如果这个项目帮你把叙事研究的坑绕过去了，欢迎请主包喝杯咖啡 ☕
**创作不易，你的一杯咖啡是我继续更新的动力～**（完全自愿，点个 ⭐ Star 就更开心啦）

| 支付宝 | 微信支付 |
| :---: | :---: |
| <img src="assets/alipay.jpg" width="240" alt="支付宝收款码"> | <img src="assets/wechat.jpg" width="240" alt="微信收款码"> |
| 秘境瑰宝 Mystery Realm | May |

> 也欢迎 Star ⭐ / Fork 🍴 / 分享给同样在做叙事研究的同学，这对开源项目同样是莫大的支持 🙏
