# Econ Interactive Viz

Interactive ML & statistics visualizations for **Econ 5200 / 3916** (Lectures 12-21).

Students access these in their browser — zero installation required.

## Live Site

**[https://RyanPiao.github.io/econ-interactive-viz/](https://RyanPiao.github.io/econ-interactive-viz/)**

## What's Here

### Plotly Interactive Charts (`docs/`)
Static HTML files served via GitHub Pages. Students rotate, zoom, hover, and use sliders.

| Visualization | Lecture | Link |
|--------------|---------|------|
| Decision Tree: 3D Feature Space Splits | L19 | [tree_splits.html](https://RyanPiao.github.io/econ-interactive-viz/tree_splits.html) |
| Random Forest: Variance Reduction Surface | L19 | [forest_avg.html](https://RyanPiao.github.io/econ-interactive-viz/forest_avg.html) |

### Streamlit Apps (`apps/`)
Interactive dashboards deployed to Streamlit Community Cloud.

| App | Lecture | Description |
|-----|---------|-------------|
| Tree Explorer | L19 | Sidebar: depth, B trees, max_features. 3D scatter + surface + metrics. |

## Canvas Embedding

Paste in Canvas page HTML editor:
```html
<iframe src="https://RyanPiao.github.io/econ-interactive-viz/tree_splits.html"
        width="100%" height="700" frameborder="0"></iframe>
```

## Adding New Visualizations

```bash
# 1. Generate HTML from a template
cd ~/.claude/skills/ml-visualize/templates
python tree_splits_3d.py    # → tree_splits_3d.html

# 2. Copy to docs/
cp tree_splits_3d.html ~/econ-interactive-viz/docs/

# 3. Push
cd ~/econ-interactive-viz
git add docs/ && git commit -m "Add tree splits viz" && git push
```

GitHub Pages auto-deploys in ~1 minute.
