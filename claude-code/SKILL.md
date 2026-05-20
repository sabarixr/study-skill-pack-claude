---
name: study-content
description: "Use this skill whenever a user uploads lecture slides, a PDF, notes, or any educational content and wants study materials generated from it. Triggers include: 'make study notes', 'turn this into a presentation', 'create a mind map', 'help me study this', 'summarize these slides', 'make this easier to memorize', 'create revision material', 'I have an exam', 'condense this for me', 'make a ppt from this', 'study guide', or any request to transform raw educational content into a structured, learnable format. Always use this skill when the user has uploaded academic/course material and wants it restructured — even if they only ask for one output type (ppt, mind map, or notes), this skill governs all three. The skill produces three output types: (1) a clean presentation deck, (2) an interactive HTML mind map, and (3) a rich Word document with mnemonics and study aids."
---

# Study Content Skill

Transforms raw lecture slides, PDFs, or notes into three polished, exam-ready study outputs:

| Output | Format | Reference |
|--------|--------|-----------|
| Presentation deck | `.pptx` | [ppt-guide.md](references/ppt-guide.md) |
| Interactive mind map | `.html` | [mindmap-guide.md](references/mindmap-guide.md) |
| Full study notes | `.docx` | [notes-guide.md](references/notes-guide.md) |

---

## Step 0 — Read Source Material

Before generating anything, fully read and parse the uploaded content:

- Extract all topics, subtopics, definitions, examples, formulas, and lists
- Identify the **hierarchy**: major sections → subsections → detail points
- Note any special content: comparisons, processes/steps, pros/cons, diagrams described in text
- Build a mental content tree — this drives all three outputs

---

## Step 1 — Decide What to Build

| User asks for... | Build |
|------------------|-------|
| "PPT" / "slides" / "presentation" | PPT only → read [ppt-guide.md](references/ppt-guide.md) |
| "mind map" / "visual map" | Mind map only → read [mindmap-guide.md](references/mindmap-guide.md) |
| "notes" / "study notes" / "revision doc" | Notes doc only → read [notes-guide.md](references/notes-guide.md) |
| "all three" / "everything" / "help me study" | All three → read all three guides |
| Ambiguous | Build all three — more is always better for studying |

Read only the guide(s) needed. Each guide is self-contained.

---

## Step 2 — Content Structuring Rules

These rules apply to ALL three output types:

### Hierarchy (3 levels max)
```
Level 1 — Major Topic (e.g. "Software Testing")
  Level 2 — Subtopic (e.g. "7 Principles of Testing")
    Level 3 — Detail (e.g. "Pesticide Paradox: same tests stop finding bugs")
```
Never go deeper than 3 levels. If content is deeper, flatten it.

### Compression
- Slides: source content is usually far too verbose. Compress ruthlessly — one idea per bullet, max 10 words per bullet
- Mind map: labels only — 2-5 words per node
- Notes doc: full sentences allowed, but trim filler. Every sentence must earn its place

### Memory Aids (always add these)
For every major section, include at least ONE of:
- **Acronym mnemonic**: derive a word/phrase from first letters (e.g. SOLID, RSPRU)
- **Story mnemonic**: a memorable sentence using the first letters
- **Analogy**: map the concept to something everyday
- **Formula/rule box**: highlight formulas and calculation patterns visually

### Worked Examples
If the source content has examples (code snippets, calculations, scenarios), always preserve and present them clearly.

---

## Step 3 — Output & File Naming

Save all outputs to `/mnt/user-data/outputs/` with descriptive names:

```
StudyNotes_<TopicName>_PPT.pptx
StudyNotes_<TopicName>_MindMap.html
StudyNotes_<TopicName>_Notes.docx
```

Present files to the user after creation using `present_files`.

---

## Quality Checklist

Before presenting files, verify:

- [ ] All major topics from source material are covered
- [ ] Hierarchy is max 3 levels deep
- [ ] Every major section has at least one memory aid
- [ ] Worked examples are preserved and clearly formatted
- [ ] No raw slide text is copy-pasted verbatim — always restructured
- [ ] PPT: visually QA'd (convert to images, check for overflow/overlap)
- [ ] Mind map: opens in browser, all nodes visible, zoom works
- [ ] Notes doc: validate with `python scripts/office/validate.py`
