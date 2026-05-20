# PPT Guide — Study Content Skill

Generates a clean, visual presentation deck from structured study content.
Requires `pptxgenjs`: `npm install -g pptxgenjs`

---

## Slide Architecture

Every deck follows this structure:

```
Slide 1:  Title slide
Slide 2:  Table of contents / overview
Slides 3–N:  One slide per Level-1 topic (section header slide)
             Followed by 2–4 content slides per topic
Last slide:  Master summary / cheat sheet
```

### Slide Types

| Type | When to Use | Layout |
|------|-------------|--------|
| **Title** | First slide only | Centered, large text, background color |
| **Section Header** | Start of each major topic | Full-color background, big topic name, slide count |
| **Two-Column** | Comparisons, pros/cons, side-by-side | Left: heading + bullets, Right: table or visual |
| **Card Grid** | Lists of 4–6 items (types, principles, steps) | 2×2 or 2×3 cards with colored headers |
| **Process / Steps** | Numbered sequences, workflows | Horizontal arrow flow or numbered vertical stack |
| **Definition + Example** | Key terms with worked examples | Top: definition box, Bottom: example in contrasting box |
| **Mnemonic Slide** | After any list of 5+ items | Large acronym/phrase, decoded list below |
| **Summary / Cheat Sheet** | Last slide | Compact table: topic → one-line summary |

---

## Design System

### Colors
Pick a palette that matches the subject domain. Default academic palette:

| Role | Hex | Usage |
|------|-----|-------|
| Primary (dark) | `1F3864` | Section headers, title slide background |
| Secondary | `2E75B6` | Card headers, accent shapes |
| Accent | `ED7D31` | Highlight boxes, mnemonic cards |
| Light BG | `F2F7FF` | Content slide backgrounds |
| White | `FFFFFF` | Text on dark backgrounds, card fills |
| Mnemonic gold | `FFC000` | Mnemonic/memory-aid boxes |
| Text dark | `1A1A1A` | Body text |
| Text muted | `595959` | Captions, labels |

### Typography

```javascript
// Title slide
{ fontSize: 44, bold: true, color: "FFFFFF", fontFace: "Calibri" }

// Section header
{ fontSize: 40, bold: true, color: "FFFFFF", fontFace: "Calibri" }

// Slide title
{ fontSize: 28, bold: true, color: "1F3864", fontFace: "Calibri" }

// Body / bullets
{ fontSize: 16, color: "1A1A1A", fontFace: "Calibri" }

// Card header
{ fontSize: 14, bold: true, color: "FFFFFF", fontFace: "Calibri" }

// Caption / label
{ fontSize: 11, color: "595959", italic: true, fontFace: "Calibri" }

// Mnemonic text
{ fontSize: 20, bold: true, color: "7B3F00", fontFace: "Calibri" }
```

### Layout Constants (16:9, 10" × 5.625")

```javascript
const SLIDE_W = 10, SLIDE_H = 5.625;
const MARGIN = 0.4;
const CONTENT_W = SLIDE_W - MARGIN * 2;  // 9.2"
const TITLE_Y = 0.25, TITLE_H = 0.6;
const BODY_Y = 1.0;
const BODY_H = SLIDE_H - BODY_Y - MARGIN;  // ~4.2"
```

---

## Slide Templates

### Title Slide

```javascript
slide.background = { color: "1F3864" };

// Main title
slide.addText(title, {
  x: 0.8, y: 1.6, w: 8.4, h: 1.2,
  fontSize: 44, bold: true, color: "FFFFFF", fontFace: "Calibri",
  align: "center", valign: "middle"
});

// Subtitle (e.g. "Unit 3 Study Notes")
slide.addText(subtitle, {
  x: 0.8, y: 3.0, w: 8.4, h: 0.6,
  fontSize: 20, color: "BDD7EE", fontFace: "Calibri", align: "center"
});

// Bottom accent bar
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 5.2, w: 10, h: 0.425,
  fill: { color: "ED7D31" }, line: { color: "ED7D31" }
});

// Doc count label
slide.addText("Document 1 of 3", {
  x: 0.4, y: 5.2, w: 9.2, h: 0.425,
  fontSize: 12, color: "FFFFFF", align: "right", margin: 0
});
```

### Section Header Slide

```javascript
slide.background = { color: "2E75B6" };

// Large section number
slide.addText(String(sectionNum).padStart(2, "0"), {
  x: 0.5, y: 0.5, w: 2, h: 3,
  fontSize: 96, bold: true, color: "FFFFFF", transparency: 30,
  fontFace: "Calibri", valign: "middle"
});

// Section title
slide.addText(sectionTitle, {
  x: 2.8, y: 1.8, w: 6.8, h: 1.5,
  fontSize: 36, bold: true, color: "FFFFFF", fontFace: "Calibri", valign: "middle"
});

// Subtitle / description
slide.addText(sectionSubtitle, {
  x: 2.8, y: 3.4, w: 6.8, h: 0.8,
  fontSize: 16, color: "BDD7EE", fontFace: "Calibri"
});
```

### Card Grid Slide (2×2 or 2×3)

```javascript
// For 4 items in a 2x2 grid
const cards = [
  { title: "Card 1", body: "Description text here" },
  { title: "Card 2", body: "Description text here" },
  { title: "Card 3", body: "Description text here" },
  { title: "Card 4", body: "Description text here" },
];

const colW = 4.3, rowH = 1.8, gapX = 0.2, gapY = 0.2;
const startX = 0.4, startY = 1.0;

cards.forEach((card, i) => {
  const col = i % 2, row = Math.floor(i / 2);
  const x = startX + col * (colW + gapX);
  const y = startY + row * (rowH + gapY);

  // Card background
  slide.addShape(pres.shapes.RECTANGLE, {
    x, y, w: colW, h: rowH,
    fill: { color: "FFFFFF" },
    line: { color: "D0E4F5", width: 1 },
    shadow: { type: "outer", color: "000000", blur: 4, offset: 2, angle: 135, opacity: 0.10 }
  });

  // Colored header bar
  slide.addShape(pres.shapes.RECTANGLE, {
    x, y, w: colW, h: 0.38,
    fill: { color: "2E75B6" }, line: { color: "2E75B6" }
  });

  // Card title
  slide.addText(card.title, {
    x: x + 0.12, y, w: colW - 0.12, h: 0.38,
    fontSize: 13, bold: true, color: "FFFFFF", margin: 0, valign: "middle"
  });

  // Card body
  slide.addText(card.body, {
    x: x + 0.15, y: y + 0.42, w: colW - 0.3, h: rowH - 0.52,
    fontSize: 13, color: "1A1A1A", valign: "top"
  });
});
```

### Mnemonic / Memory Aid Slide

```javascript
// Gold background box
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0.4, y: 0.9, w: 9.2, h: 3.8,
  fill: { color: "FFF8E1" }, line: { color: "FFC000", width: 2 }
});

// Brain emoji label
slide.addText("🧠  Memory Aid", {
  x: 0.6, y: 1.0, w: 8.8, h: 0.5,
  fontSize: 16, bold: true, color: "7B3F00"
});

// Acronym (large)
slide.addText(acronym, {
  x: 0.6, y: 1.6, w: 3.5, h: 1.8,
  fontSize: 64, bold: true, color: "ED7D31", align: "center", valign: "middle"
});

// Decoded list (right side)
slide.addText(decodedLines, {  // array of { text, options: { breakLine: true } }
  x: 4.4, y: 1.55, w: 5.0, h: 1.9,
  fontSize: 15, color: "7B3F00", valign: "top"
});

// Story/phrase below
slide.addText(`"${storyPhrase}"`, {
  x: 0.6, y: 3.5, w: 8.8, h: 0.9,
  fontSize: 14, italic: true, color: "5D4037", align: "center"
});
```

### Two-Column Comparison Slide

```javascript
const midX = 5.1;

// Left column header
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0.4, y: 1.0, w: 4.3, h: 0.5,
  fill: { color: "2E75B6" }, line: { color: "2E75B6" }
});
slide.addText(leftHeader, {
  x: 0.4, y: 1.0, w: 4.3, h: 0.5,
  fontSize: 14, bold: true, color: "FFFFFF", align: "center", margin: 0
});

// Right column header
slide.addShape(pres.shapes.RECTANGLE, {
  x: 5.3, y: 1.0, w: 4.3, h: 0.5,
  fill: { color: "ED7D31" }, line: { color: "ED7D31" }
});
slide.addText(rightHeader, {
  x: 5.3, y: 1.0, w: 4.3, h: 0.5,
  fontSize: 14, bold: true, color: "FFFFFF", align: "center", margin: 0
});

// Left content (bullets)
slide.addText(leftItems.map((t, i) => ({
  text: t, options: { bullet: true, breakLine: i < leftItems.length - 1 }
})), {
  x: 0.5, y: 1.6, w: 4.1, h: 3.6,
  fontSize: 14, color: "1A1A1A", valign: "top"
});

// Right content (bullets)
slide.addText(rightItems.map((t, i) => ({
  text: t, options: { bullet: true, breakLine: i < rightItems.length - 1 }
})), {
  x: 5.4, y: 1.6, w: 4.1, h: 3.6,
  fontSize: 14, color: "1A1A1A", valign: "top"
});
```

### Definition + Example Slide

```javascript
// Definition box (top half)
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0.4, y: 1.0, w: 9.2, h: 1.7,
  fill: { color: "EBF3FB" }, line: { color: "2E75B6", width: 1.5 }
});
slide.addText("📖  Definition", {
  x: 0.6, y: 1.05, w: 8.8, h: 0.35,
  fontSize: 12, bold: true, color: "2E75B6"
});
slide.addText(definitionText, {
  x: 0.6, y: 1.4, w: 8.8, h: 1.2,
  fontSize: 15, color: "1A1A1A"
});

// Example box (bottom half)
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0.4, y: 2.9, w: 9.2, h: 2.3,
  fill: { color: "FFF8E1" }, line: { color: "FFC000", width: 1.5 }
});
slide.addText("💡  Example", {
  x: 0.6, y: 2.95, w: 8.8, h: 0.35,
  fontSize: 12, bold: true, color: "7B3F00"
});
slide.addText(exampleText, {
  x: 0.6, y: 3.3, w: 8.8, h: 1.7,
  fontSize: 14, color: "1A1A1A"
});
```

---

## Slide Title Bar (used on all content slides)

```javascript
// White background (already set)
slide.background = { color: "F2F7FF" };

// Title bar at top
slide.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 10, h: 0.75,
  fill: { color: "1F3864" }, line: { color: "1F3864" }
});
slide.addText(slideTitle, {
  x: 0.4, y: 0, w: 9.2, h: 0.75,
  fontSize: 22, bold: true, color: "FFFFFF", margin: 0, valign: "middle"
});

// Slide number (top right)
slide.addText(`${currentSlide} / ${totalSlides}`, {
  x: 8.5, y: 0, w: 1.1, h: 0.75,
  fontSize: 11, color: "BDD7EE", align: "right", margin: 0, valign: "middle"
});
```

---

## QA Steps

After generating all slides:

```bash
# Convert to images for visual inspection
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

Check each slide for:
- Text overflow (most common issue — shorten text or reduce font size)
- Elements outside slide bounds (x+w must be ≤ 10, y+h must be ≤ 5.625)
- Card grids: cards must not overlap — recalculate x/y if needed
- Mnemonic slides: acronym box and decoded list must not collide
