# Notes Guide — Study Content Skill

Generates a rich `.docx` study document with full explanations, tables, mnemonics, worked
examples, and exam tips. Uses the `docx` npm package.

Install: `npm install -g docx`

---

## Document Structure

Every notes document follows this layout:

```
Cover page (title, subject, document number)
  ↓
One section per Level-1 topic:
  Section header (colored, full-width)
  Definition / overview paragraph
  Key points table  (if 4+ items)
  Worked example box  (if source has examples)
  Mnemonic box  (always — one per section)
  Comparison table  (if source has pros/cons or A vs B)
  ↓
Master cheat sheet (last section — all topics in one table)
```

---

## Design System

### Colors

| Role | Hex | Usage |
|------|-----|-------|
| Primary | `1F3864` | H1 headings, section header bars |
| Secondary | `2E75B6` | H2 headings, table headers |
| Accent | `ED7D31` | H3, highlights |
| Mnemonic gold | `FFF2CC` | Mnemonic box background |
| Mnemonic text | `7B5800` | Mnemonic box text |
| Key concept blue | `DEEAF1` | Info/definition box background |
| Example yellow | `FFF8E1` | Example box background |
| Warning/tip pink | `FCE4EC` | Formula/calculation box background |
| Table header | `2E75B6` | Table header row fill |
| Row alt | `F2F2F2` | Alternating table row fill |
| White row | `FFFFFF` | Other row fill |

### Typography

```javascript
// Title (cover)
{ size: 48, bold: true, color: "1F3864", font: "Arial" }

// H1 section
{ size: 36, bold: true, color: "1F3864", font: "Arial" }

// H2 subsection
{ size: 28, bold: true, color: "2E75B6", font: "Arial" }

// H3 sub-subsection
{ size: 24, bold: true, color: "ED7D31", font: "Arial" }

// Body text
{ size: 22, font: "Arial" }  // 11pt

// Table header
{ size: 20, bold: true, color: "FFFFFF" }

// Table body
{ size: 20 }  // 10pt

// Box title
{ size: 22, bold: true }

// Box content
{ size: 22, italic: false }
```

---

## Core Helper Functions

```javascript
const {
  Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
  HeadingLevel, AlignmentType, BorderStyle, WidthType, ShadingType, LevelFormat
} = require('docx');
const fs = require('fs');

// ── Shared border style ──
const border = { style: BorderStyle.SINGLE, size: 1, color: "CCCCCC" };
const borders = { top: border, bottom: border, left: border, right: border };

// ── Paragraph helpers ──
function h1(text, color = "1F3864") {
  return new Paragraph({
    heading: HeadingLevel.HEADING_1,
    children: [new TextRun({ text, bold: true, size: 36, color })]
  });
}
function h2(text, color = "2E75B6") {
  return new Paragraph({
    heading: HeadingLevel.HEADING_2,
    children: [new TextRun({ text, bold: true, size: 28, color })]
  });
}
function h3(text, color = "ED7D31") {
  return new Paragraph({
    heading: HeadingLevel.HEADING_3,
    children: [new TextRun({ text, bold: true, size: 24, color })]
  });
}
function body(text) {
  return new Paragraph({ children: [new TextRun({ text, size: 22 })] });
}
function bullet(text, boldPart = "", rest = "") {
  return new Paragraph({
    numbering: { reference: "bullets", level: 0 },
    children: boldPart
      ? [new TextRun({ text: boldPart, bold: true, size: 22 }),
         new TextRun({ text: rest, size: 22 })]
      : [new TextRun({ text, size: 22 })]
  });
}
function numbered(text, boldPart = "", rest = "") {
  return new Paragraph({
    numbering: { reference: "numbers", level: 0 },
    children: boldPart
      ? [new TextRun({ text: boldPart, bold: true, size: 22 }),
         new TextRun({ text: rest, size: 22 })]
      : [new TextRun({ text, size: 22 })]
  });
}
function space() {
  return new Paragraph({ children: [new TextRun({ text: "" })] });
}
```

---

## Box Components

### Mnemonic Box (gold background)

Use after every section with 3+ items to memorise.

```javascript
function mnemonicBox(title, content) {
  return new Table({
    width: { size: 9360, type: WidthType.DXA },
    columnWidths: [9360],
    rows: [new TableRow({ children: [
      new TableCell({
        borders,
        width: { size: 9360, type: WidthType.DXA },
        shading: { fill: "FFF2CC", type: ShadingType.CLEAR },
        margins: { top: 120, bottom: 120, left: 180, right: 180 },
        children: [
          new Paragraph({ children: [new TextRun({ text: "🧠 " + title, bold: true, size: 22, color: "7B5800" })] }),
          new Paragraph({ children: [new TextRun({ text: content, size: 22, color: "7B5800", italics: true })] }),
        ]
      })
    ] })]
  });
}
```

**Usage:**
```javascript
mnemonicBox(
  "Mnemonic — 7 Principles of Testing",
  "\"PEEDPCA\" → Presence, Exhaustive, Early, Defect clustering, Pesticide, Context, Absence\n" +
  "Story: 'Professional Engineers Eagerly Debug Problems, Catching All issues'"
)
```

---

### Key Concept Box (blue background)

Use for definitions, important rules, or critical notes.

```javascript
function keyBox(title, items) {
  return new Table({
    width: { size: 9360, type: WidthType.DXA },
    columnWidths: [9360],
    rows: [new TableRow({ children: [
      new TableCell({
        borders,
        width: { size: 9360, type: WidthType.DXA },
        shading: { fill: "DEEAF1", type: ShadingType.CLEAR },
        margins: { top: 120, bottom: 120, left: 180, right: 180 },
        children: [
          new Paragraph({ children: [new TextRun({ text: title, bold: true, size: 22, color: "1F4E79" })] }),
          ...items.map(t => new Paragraph({ children: [new TextRun({ text: t, size: 22 })] }))
        ]
      })
    ] })]
  });
}
```

---

### Example Box (yellow background)

Use for worked examples, scenarios, code walkthroughs.

```javascript
function exampleBox(title, items) {
  return new Table({
    width: { size: 9360, type: WidthType.DXA },
    columnWidths: [9360],
    rows: [new TableRow({ children: [
      new TableCell({
        borders,
        width: { size: 9360, type: WidthType.DXA },
        shading: { fill: "FFF8E1", type: ShadingType.CLEAR },
        margins: { top: 120, bottom: 120, left: 180, right: 180 },
        children: [
          new Paragraph({ children: [new TextRun({ text: "💡 " + title, bold: true, size: 22, color: "7B3F00" })] }),
          ...items.map(t => new Paragraph({ children: [new TextRun({ text: t, size: 22 })] }))
        ]
      })
    ] })]
  });
}
```

---

### Formula Box (pink background)

Use for formulas, calculations, and coverage equations.

```javascript
function formulaBox(label, formula) {
  return new Table({
    width: { size: 9360, type: WidthType.DXA },
    columnWidths: [9360],
    rows: [new TableRow({ children: [
      new TableCell({
        borders,
        width: { size: 9360, type: WidthType.DXA },
        shading: { fill: "FCE4EC", type: ShadingType.CLEAR },
        margins: { top: 100, bottom: 100, left: 180, right: 180 },
        children: [
          new Paragraph({ alignment: AlignmentType.CENTER, children: [new TextRun({ text: label, bold: true, size: 22, color: "880E4F" })] }),
          new Paragraph({ alignment: AlignmentType.CENTER, children: [new TextRun({ text: formula, bold: true, size: 26, color: "880E4F" })] }),
        ]
      })
    ] })]
  });
}
```

---

## Table Components

### Two-Column Table

Standard structure: left column = term/label (bold), right column = explanation.

```javascript
function twoColTable(headers, rows, c1 = 2500, c2 = 6860, headerColor = "2E75B6") {
  const total = c1 + c2;
  const headerRow = new TableRow({
    children: headers.map((h, i) => new TableCell({
      borders,
      width: { size: i === 0 ? c1 : c2, type: WidthType.DXA },
      shading: { fill: headerColor, type: ShadingType.CLEAR },
      margins: { top: 80, bottom: 80, left: 120, right: 120 },
      children: [new Paragraph({ children: [new TextRun({ text: h, bold: true, size: 20, color: "FFFFFF" })] })]
    }))
  });
  const dataRows = rows.map(([c1Text, c2Text], idx) => new TableRow({
    children: [
      new TableCell({
        borders,
        width: { size: c1, type: WidthType.DXA },
        shading: { fill: idx % 2 === 0 ? "F2F2F2" : "FFFFFF", type: ShadingType.CLEAR },
        margins: { top: 80, bottom: 80, left: 120, right: 120 },
        children: [new Paragraph({ children: [new TextRun({ text: c1Text, bold: true, size: 20 })] })]
      }),
      new TableCell({
        borders,
        width: { size: c2, type: WidthType.DXA },
        shading: { fill: idx % 2 === 0 ? "F2F2F2" : "FFFFFF", type: ShadingType.CLEAR },
        margins: { top: 80, bottom: 80, left: 120, right: 120 },
        children: [new Paragraph({ children: [new TextRun({ text: c2Text, size: 20 })] })]
      }),
    ]
  }));
  return new Table({
    width: { size: total, type: WidthType.DXA },
    columnWidths: [c1, c2],
    rows: [headerRow, ...dataRows]
  });
}
```

### Advantages vs Limitations Table (2 equal columns)

```javascript
// Use twoColTable with equal widths:
twoColTable(["Advantages ✅", "Limitations ❌"], rows, 4680, 4680)
```

---

## Document Config (copy into every script)

```javascript
const doc = new Document({
  numbering: {
    config: [
      {
        reference: "bullets",
        levels: [{ level: 0, format: LevelFormat.BULLET, text: "\u2022",
          alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }]
      },
      {
        reference: "numbers",
        levels: [{ level: 0, format: LevelFormat.DECIMAL, text: "%1.",
          alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }]
      },
    ]
  },
  styles: {
    default: { document: { run: { font: "Arial", size: 22 } } },
    paragraphStyles: [
      { id: "Heading1", name: "Heading 1", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 36, bold: true, font: "Arial", color: "1F3864" },
        paragraph: { spacing: { before: 320, after: 160 }, outlineLevel: 0 } },
      { id: "Heading2", name: "Heading 2", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 28, bold: true, font: "Arial", color: "2E75B6" },
        paragraph: { spacing: { before: 240, after: 120 }, outlineLevel: 1 } },
      { id: "Heading3", name: "Heading 3", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 24, bold: true, font: "Arial", color: "ED7D31" },
        paragraph: { spacing: { before: 160, after: 80 }, outlineLevel: 2 } },
    ]
  },
  sections: [{
    properties: {
      page: {
        size: { width: 12240, height: 15840 },        // US Letter
        margin: { top: 1080, right: 1080, bottom: 1080, left: 1080 }  // 0.75" margins
      }
    },
    children: [ /* content goes here */ ]
  }]
});

Packer.toBuffer(doc).then(buf => {
  fs.writeFileSync("/mnt/user-data/outputs/StudyNotes_TOPIC_Notes.docx", buf);
  console.log("Done");
});
```

---

## Content Guidelines

### Per Section Checklist

For every Level-1 topic in the source material:

1. **Overview paragraph** — 2–4 sentences, plain prose
2. **Key points table** — twoColTable with term → explanation
3. **Worked example box** — if the source has one; preserve it faithfully
4. **Mnemonic box** — always generate one; use acronym + story sentence
5. **Comparison table** — if the topic has advantages/limitations or A vs B content

### Mnemonic Generation Rules

- **Acronym**: take the first letter of each item, form a word or phrase
- **Story sentence**: a sentence where each word starts with the acronym's letters
- **Analogy**: map the concept to something universally familiar

**Example (7 Testing Principles → PEEDPCA):**
```
Mnemonic: "PEEDPCA"
Story: 'Professional Engineers Eagerly Debug Problems, Catching All issues'
Analogy: "Like a doctor — finding symptoms (defects) doesn't mean the patient is cured (bug-free)"
```

### Table Width Guidelines

Page content width = 9360 DXA (US Letter, 0.75" margins). Common splits:

| Use case | Col 1 | Col 2 |
|----------|-------|-------|
| Term + long explanation | 2500 | 6860 |
| Short label + medium text | 3000 | 6360 |
| Equal two-column | 4680 | 4680 |
| Three columns | 3120 | 3120 + 3120 |

---

## Validation

After generating the file, validate it:

```bash
python scripts/office/validate.py /mnt/user-data/outputs/StudyNotes_TOPIC_Notes.docx
```

If validation fails, check for: mismatched column widths that don't sum to table total, missing `type: ShadingType.CLEAR` on shading, or unicode bullets instead of `LevelFormat.BULLET`.
