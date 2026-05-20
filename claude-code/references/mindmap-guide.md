# Mind Map Guide — Study Content Skill

Generates a fully interactive HTML mind map — no external libraries needed, runs in any browser.

---

## Architecture

Single self-contained `.html` file using:
- **D3.js v7** (loaded from CDN) — force-directed graph layout
- **SVG rendering** — zoom, pan, drag nodes, click to expand/collapse
- **Color-coded depth levels** — instant visual hierarchy
- **Inline CSS + JS** — zero dependencies, works offline after first load

---

## Mind Map Rules

### Node Depth & Labels

| Level | Role | Max label length | Node size |
|-------|------|-----------------|-----------|
| 0 (root) | Subject/unit name | 30 chars | Large circle, 52px |
| 1 | Major topic | 25 chars | Medium circle, 36px |
| 2 | Subtopic | 20 chars | Small circle, 26px |
| 3 | Detail / key term | 15 chars | Tiny circle, 18px |

If a label is too long: abbreviate, use title-case, drop articles (a, the, an).

### Color Palette (by depth)

```javascript
const depthColors = {
  0: "#1F3864",   // Root — deep navy
  1: "#2E75B6",   // Level 1 — blue
  2: "#ED7D31",   // Level 2 — orange
  3: "#70AD47",   // Level 3 — green
};

const textColors = {
  0: "#FFFFFF",
  1: "#FFFFFF",
  2: "#FFFFFF",
  3: "#FFFFFF",
};
```

---

## Full HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TOPIC — Mind Map</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.8.5/d3.min.js"></script>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: #0F1923; font-family: 'Segoe UI', Arial, sans-serif; overflow: hidden; }

  #toolbar {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: #1A2A3A; padding: 10px 20px;
    display: flex; align-items: center; gap: 16px; border-bottom: 2px solid #2E75B6;
  }
  #toolbar h1 { color: #FFFFFF; font-size: 15px; font-weight: 600; flex: 1; }
  #toolbar button {
    background: #2E75B6; color: white; border: none; padding: 6px 14px;
    border-radius: 5px; cursor: pointer; font-size: 12px;
  }
  #toolbar button:hover { background: #1F5A9B; }
  #toolbar .legend { display: flex; gap: 12px; align-items: center; }
  .legend-item { display: flex; align-items: center; gap: 5px; color: #AAB; font-size: 11px; }
  .legend-dot { width: 10px; height: 10px; border-radius: 50%; }

  #svg-container { position: fixed; top: 48px; left: 0; right: 0; bottom: 0; }
  svg { width: 100%; height: 100%; cursor: grab; }
  svg:active { cursor: grabbing; }

  .node circle {
    stroke-width: 2.5;
    transition: r 0.2s, filter 0.2s;
    cursor: pointer;
  }
  .node circle:hover { filter: brightness(1.2); }
  .node.collapsed circle { opacity: 0.85; stroke-dasharray: 4 2; }
  .node text {
    pointer-events: none;
    dominant-baseline: middle;
    text-anchor: middle;
    font-weight: 600;
    user-select: none;
  }
  .link { fill: none; stroke-opacity: 0.5; }

  #tooltip {
    position: fixed; background: #1A2A3A; color: #EEE; border: 1px solid #2E75B6;
    padding: 8px 12px; border-radius: 6px; font-size: 12px; pointer-events: none;
    opacity: 0; transition: opacity 0.15s; max-width: 240px; z-index: 200;
  }

  #hint {
    position: fixed; bottom: 14px; right: 16px;
    color: #556; font-size: 11px; text-align: right; line-height: 1.6;
  }
</style>
</head>
<body>

<div id="toolbar">
  <h1>TOPIC NAME — Mind Map</h1>
  <div class="legend">
    <div class="legend-item"><div class="legend-dot" style="background:#1F3864"></div>Root</div>
    <div class="legend-item"><div class="legend-dot" style="background:#2E75B6"></div>Topic</div>
    <div class="legend-item"><div class="legend-dot" style="background:#ED7D31"></div>Subtopic</div>
    <div class="legend-item"><div class="legend-dot" style="background:#70AD47"></div>Detail</div>
  </div>
  <button onclick="expandAll()">Expand All</button>
  <button onclick="collapseAll()">Collapse All</button>
  <button onclick="resetView()">Reset View</button>
</div>
<div id="svg-container">
  <svg id="map"></svg>
</div>
<div id="tooltip"></div>
<div id="hint">🖱 Drag to pan &nbsp;·&nbsp; Scroll to zoom &nbsp;·&nbsp; Click node to expand/collapse</div>

<script>
// ─────────────────────────────────────────────
// DATA — replace this with actual content tree
// ─────────────────────────────────────────────
const treeData = {
  id: "root",
  label: "Unit 3: SE",
  depth: 0,
  children: [
    {
      id: "t1", label: "UI Design", depth: 1,
      children: [
        { id: "t1a", label: "Types", depth: 2,
          children: [
            { id: "t1a1", label: "CLI", depth: 3 },
            { id: "t1a2", label: "GUI", depth: 3 }
          ]
        },
        { id: "t1b", label: "Principles", depth: 2,
          children: [
            { id: "t1b1", label: "Structure", depth: 3 },
            { id: "t1b2", label: "Simplicity", depth: 3 },
            { id: "t1b3", label: "Visibility", depth: 3 },
            { id: "t1b4", label: "Feedback", depth: 3 },
            { id: "t1b5", label: "Tolerance", depth: 3 }
          ]
        }
      ]
    }
    // ... more topics
  ]
};
// ─────────────────────────────────────────────

const depthColors  = { 0:"#1F3864", 1:"#2E75B6", 2:"#ED7D31", 3:"#70AD47" };
const depthRadius  = { 0:52, 1:36, 2:26, 3:18 };
const depthFont    = { 0:13, 1:12, 2:11, 3:9 };
const linkColors   = { 0:"#2E75B6", 1:"#ED7D31", 2:"#70AD47", 3:"#AAB" };
const linkWidth    = { 0:3, 1:2, 2:1.5, 3:1 };

let svg, g, simulation, nodes, links;
let nodeData = [], linkData = [];
let collapsed = new Set();

const tooltip = document.getElementById("tooltip");

function flattenTree(node, parent = null) {
  nodeData.push({ ...node, parent: parent ? parent.id : null, _children: node.children || [] });
  if (node.children) node.children.forEach(c => flattenTree(c, node));
}

function buildLinks() {
  linkData = nodeData
    .filter(n => n.parent !== null)
    .map(n => ({ source: n.parent, target: n.id, depth: n.depth - 1 }));
}

function visibleNodes() {
  return nodeData.filter(n => {
    if (n.parent === null) return true;
    return !isAncestorCollapsed(n);
  });
}

function isAncestorCollapsed(node) {
  let pid = node.parent;
  while (pid !== null) {
    if (collapsed.has(pid)) return true;
    const p = nodeData.find(n => n.id === pid);
    pid = p ? p.parent : null;
  }
  return false;
}

function visibleLinks() {
  const vIds = new Set(visibleNodes().map(n => n.id));
  return linkData.filter(l => vIds.has(l.source) && vIds.has(l.target));
}

function init() {
  flattenTree(treeData);
  buildLinks();

  const container = document.getElementById("svg-container");
  const W = container.clientWidth, H = container.clientHeight;

  svg = d3.select("#map");
  const zoom = d3.zoom().scaleExtent([0.2, 3]).on("zoom", e => g.attr("transform", e.transform));
  svg.call(zoom);
  g = svg.append("g");
  svg.call(zoom.transform, d3.zoomIdentity.translate(W/2, H/2));

  simulation = d3.forceSimulation()
    .force("link", d3.forceLink().id(d => d.id).distance(d => [120, 100, 80, 60][d.depth] || 70).strength(0.8))
    .force("charge", d3.forceManyBody().strength(d => [-500, -400, -300, -200][d.depth] || -250))
    .force("collision", d3.forceCollide().radius(d => depthRadius[d.depth] + 14))
    .force("center", d3.forceCenter(0, 0))
    .on("tick", ticked);

  render();
}

function render() {
  const vNodes = visibleNodes();
  const vLinks = visibleLinks();

  // Links
  const linkSel = g.selectAll(".link").data(vLinks, d => d.source + "-" + d.target);
  linkSel.exit().remove();
  links = linkSel.enter().append("line").attr("class", "link")
    .attr("stroke", d => linkColors[d.depth] || "#AAB")
    .attr("stroke-width", d => linkWidth[d.depth] || 1)
    .merge(linkSel);

  // Nodes
  const nodeSel = g.selectAll(".node").data(vNodes, d => d.id);
  nodeSel.exit().remove();

  const nodeEnter = nodeSel.enter().append("g")
    .attr("class", "node")
    .call(d3.drag()
      .on("start", (e, d) => { if (!e.active) simulation.alphaTarget(0.3).restart(); d.fx = d.x; d.fy = d.y; })
      .on("drag",  (e, d) => { d.fx = e.x; d.fy = e.y; })
      .on("end",   (e, d) => { if (!e.active) simulation.alphaTarget(0); d.fx = null; d.fy = null; }))
    .on("click", (e, d) => {
      e.stopPropagation();
      if (d._children && d._children.length > 0) {
        collapsed.has(d.id) ? collapsed.delete(d.id) : collapsed.add(d.id);
        d3.select(e.currentTarget).classed("collapsed", collapsed.has(d.id));
        render();
        simulation.alpha(0.3).restart();
      }
    })
    .on("mouseover", (e, d) => {
      tooltip.style.opacity = 1;
      tooltip.innerHTML = `<strong>${d.label}</strong>${d._children?.length ? `<br><span style='color:#AAB'>${d._children.length} child node${d._children.length>1?'s':''}</span>` : ""}`;
    })
    .on("mousemove", e => {
      tooltip.style.left = (e.clientX + 14) + "px";
      tooltip.style.top  = (e.clientY - 10) + "px";
    })
    .on("mouseout", () => { tooltip.style.opacity = 0; });

  nodeEnter.append("circle")
    .attr("r", d => depthRadius[d.depth] || 20)
    .attr("fill", d => depthColors[d.depth] || "#888")
    .attr("stroke", d => d3.color(depthColors[d.depth] || "#888").brighter(0.5).formatHex())
    .classed("collapsed", d => collapsed.has(d.id));

  nodeEnter.append("text")
    .attr("fill", "#FFFFFF")
    .style("font-size", d => depthFont[d.depth] + "px");

  nodes = nodeEnter.merge(nodeSel);
  nodes.select("text").text(d => {
    const r = depthRadius[d.depth] || 20;
    const maxChars = Math.floor(r * 0.55);
    return d.label.length > maxChars ? d.label.slice(0, maxChars - 1) + "…" : d.label;
  });
  nodes.classed("collapsed", d => collapsed.has(d.id));

  simulation.nodes(vNodes);
  simulation.force("link").links(vLinks);
  simulation.alpha(0.5).restart();
}

function ticked() {
  links
    .attr("x1", d => nodeData.find(n => n.id === (d.source.id || d.source))?.x || 0)
    .attr("y1", d => nodeData.find(n => n.id === (d.source.id || d.source))?.y || 0)
    .attr("x2", d => nodeData.find(n => n.id === (d.target.id || d.target))?.x || 0)
    .attr("y2", d => nodeData.find(n => n.id === (d.target.id || d.target))?.y || 0);
  nodes.attr("transform", d => `translate(${d.x || 0},${d.y || 0})`);
}

function expandAll()  { collapsed.clear(); render(); simulation.alpha(0.4).restart(); }
function collapseAll() {
  nodeData.filter(n => n._children?.length).forEach(n => collapsed.add(n.id));
  render(); simulation.alpha(0.4).restart();
}
function resetView() {
  const W = document.getElementById("svg-container").clientWidth;
  const H = document.getElementById("svg-container").clientHeight;
  d3.select("#map").transition().duration(600)
    .call(d3.zoom().transform, d3.zoomIdentity.translate(W/2, H/2).scale(1));
}

window.addEventListener("resize", () => {
  const W = document.getElementById("svg-container").clientWidth;
  const H = document.getElementById("svg-container").clientHeight;
  simulation.force("center", d3.forceCenter(0, 0)).alpha(0.2).restart();
});

init();
</script>
</body>
</html>
```

---

## How to Populate the Data Tree

Replace the `treeData` object with the actual course content. Follow this pattern:

```javascript
const treeData = {
  id: "root",
  label: "Subject Name",  // e.g. "SE Unit 3"
  depth: 0,
  children: [
    {
      id: "t1", label: "Major Topic 1", depth: 1,
      children: [
        {
          id: "t1a", label: "Subtopic A", depth: 2,
          children: [
            { id: "t1a1", label: "Detail 1", depth: 3 },
            { id: "t1a2", label: "Detail 2", depth: 3 },
          ]
        },
        { id: "t1b", label: "Subtopic B", depth: 2 }  // leaf node — no children needed
      ]
    },
    {
      id: "t2", label: "Major Topic 2", depth: 1,
      children: [ /* ... */ ]
    }
  ]
};
```

### ID Rules
- IDs must be unique strings — no spaces, no special chars
- Use a simple scheme: `t1`, `t1a`, `t1a1`, `t2`, `t2a`, etc.

### Label Truncation
Labels are auto-truncated in the circle — keep them short. Full label shows in the hover tooltip.

---

## Customisation

### Change Colors
Edit the `depthColors` object at the top of the `<script>` block.

### Add More Depth Levels
Add entries to `depthColors`, `depthRadius`, `depthFont`, `linkColors`, `linkWidth`.

### Initial State (collapsed)
To start with Level-1 nodes collapsed (less overwhelming for large maps):
```javascript
// Add after flattenTree(treeData):
nodeData.filter(n => n.depth === 1 && n._children?.length).forEach(n => collapsed.add(n.id));
```
