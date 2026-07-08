# Narrative Research Skill

**🌐 English | [简体中文](./README.md)**

> A **Narrative Research / Narrative Inquiry** methodology skill for **Claude Code / Claude Agent**. Not generic qualitative research — it solves one thing: **how to study a person's (or a few people's) told experience as a temporally ordered, emplotted, whole story, instead of chopping it into a pile of thematic codes.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Lang](https://img.shields.io/badge/lang-中文%20|%20English-blue)
![Type](https://img.shields.io/badge/Claude-Skill-8A2BE2)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

> Core stance (throughout): **the unit of analysis in narrative research is the *story*, not the *code*.** The point is not to collect stories and shred them, but to understand experience as an emplotted whole.

---

## ✨ What it is / the pain it solves

Narrative research is one of the most mislabeled qualitative methods. Common failures this skill targets:

- Shredding stories into cross-person themes (really thematic analysis) while calling it narrative research;
- Confusing **"analysis of narratives" vs "narrative analysis"** (Polkinghorne's two paths);
- Not knowing how to **emplot** fragmented interviews into one coherent story;
- Quoting "golden lines" but stripping out context (temporality / sociality / place);
- No answer to "only N participants?", "isn't this subjective?", "how do you know they didn't make it up?";
- Not handling **anonymity, fidelity, relational ethics and reflexivity** when telling one person's story.

Every stage ships **decision criteria, good/bad rewrites, probing checklists, and reusable templates**.

## 🆚 vs the generic qualitative / grounded-theory skills

| | Generic qualitative | Grounded theory | This · Narrative |
| --- | --- | --- | --- |
| Product | themes / reporting standards | an explanatory **theory** | a **story** that explains its ending |
| Unit | themes / codes | concepts / categories | **story / life / plot** |
| Unique | COREQ, Kappa, mixed methods | theoretical sampling, saturation | emplotment/restory, 3-D space, narrative truth, narrative ethics |

> Use them together: **narrative-research to read *one story* deeply, grounded-theory to build *one theory*, qualitative-research for the *whole pipeline*.**

## 📂 Structure

```
narrative-research/
├── SKILL.md                                  # main entry (auto-read by Claude)
├── references/                               # 12 methodology docs (read on demand)
│   ├── 00-should-you-use-narrative.md
│   ├── 01-approaches-and-stance.md
│   ├── 02-research-questions.md
│   ├── 03-sampling-and-whose-story.md
│   ├── 04-generating-field-texts.md
│   ├── 05-emplotment-restorying.md
│   ├── 06-analysis-approaches.md
│   ├── 07-critical-narrative.md
│   ├── 08-trustworthiness-narrative-truth.md
│   ├── 09-ethics-and-reflexivity.md
│   ├── 10-writing-and-viva.md
│   └── 11-case-library.md
├── diagrams/narrative-research-flow.md       # Mermaid diagrams
├── templates/                                # interview guide, restory worksheet, 3-D grid, method chapter
└── README.md / README.en.md / LICENSE
```

## 🚀 Install

Clone into your Claude skills directory:

**macOS / Linux**
```bash
git clone https://github.com/maydengximin-sketch/narrative-research-skill.git \
  ~/.claude/skills/narrative-research
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/maydengximin-sketch/narrative-research-skill.git "$env:USERPROFILE\.claude\skills\narrative-research"
```

Then just tell Claude what you need (e.g. "help me restory these fragmented interviews", "how is this different from thematic analysis", "reviewer says it's too subjective — how do I respond"). Claude reads the relevant `references/` doc and answers with its criteria and templates.

## 🎯 Seven myth-busting principles

1. **Decide whether you even need narrative research** — want cross-person themes? use thematic analysis.
2. **Distinguish "analyzing stories" vs "composing a story"** (Polkinghorne's two paths).
3. **The unit is the *story*, not the *code*** — keep the whole and the timeline.
4. **Emplotment is the core** — the product is a story that explains the ending, not a theme table.
5. **Always read experience in the three-dimensional space** — temporality / sociality / place.
6. **Narrative truth ≠ historical truth** — judge coherence, credibility, insight.
7. **The researcher is a co-constructor** — reflexivity + relational ethics throughout.

## 📚 Key sources

Clandinin & Connelly (2000); Connelly & Clandinin (1990); Polkinghorne (1995); Riessman (2008); Labov (1972); Pino Gavidia & Adu (2022); Ollerenshaw & Creswell (2002); Kim (2016).

## ⚠️ Disclaimer

A methodological aid — it does not replace your academic judgment, supervisor, or target journal's norms. All stories, plots and findings must emerge from **your own field texts**; the case skeletons are illustrative only. Narrative research involves highly identifiable personal experience — follow research ethics and data compliance strictly (`.gitignore` ignores common data files by default).

## 📄 License

[MIT](./LICENSE).

---

> ⭐ Star / 🍴 Fork / share it with fellow narrative researchers — it all helps.
