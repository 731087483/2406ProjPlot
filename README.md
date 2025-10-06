
# Interactive Visualization Platform — README

## Overview
This interactive visualization platform is a browser-based front-end (HTML/CSS/JavaScript) designed to explore and analyze model features, time-series behavior, and multi-window LSTM prediction experiments for financial samples.  
It contains **7 main panels** arranged around a central bar chart and provides interactive controls for switching examples, zooming, clustering and inspecting model-derived scores.

> **Note:** This is a front-end project and requires a modern web browser and a static file host (for local testing you can use `python -m http.server` or any simple HTTP server). The platform uses standard web technologies (HTML, CSS, JavaScript). Optional JS libraries such as D3, Plotly, or ECharts may be used for richer visuals.

---

## Layout & Panels (summary)

**Center — Bar chart**  
- A horizontal/vertical bar chart that shows **30 samples** and their scores **across multiple dimensions**. This is the primary overview widget (click a bar to highlight the corresponding sample in other panels).

**Left column**
1. **Left‑1 — Feature Score (Word Cloud)**  
   - A word-cloud visualization where word sizes reflect feature importance scores produced by a Random Forest feature-importance calculation. Useful for quickly spotting top contributing features.
2. **Left‑2 — Custom Metric: Current Price Position**  
   - An interactive widget that maps a custom metric indicating the current stock price's position within a trend (e.g., percentile / relative level).  
   - Provides **two example trends** that can be switched by click, and supports **mouse-wheel zoom** for fine-grained inspection of time-series.
3. **Left‑3 — LSTM Window-size Selection (Early-stage Rationale)**  
   - A comparison tool to help evaluate different LSTM window sizes during early experiments. Users can define window candidates and compare derived scores (custom scoring metric) to justify a window-size choice.

**Right column**
4. **Right‑1 — Integrated Embedding + Multi‑window LSTM Predictions**  
   - Displays prediction outputs from multiple LSTM models trained on different window sizes or embedding inputs. Typically arranged as overlaid time-series or small multiples so results are comparable across windows.
5. **Right‑2 — Prediction Distribution Clustering (KMeans)**  
   - Applies **KMeans clustering** on sample-level predictions (or prediction features) to group similar predictive behaviors. Shows cluster labels and cluster centroids where appropriate.
6. **Right‑3 — Per-cluster / Per-class Score Profiles (FNS)**  
   - Visualizes how different clusters/classes perform across multiple **dimensions**. The platform uses **FNS** as a per-dimension score metric (e.g., Feature‑Normalized Score) to quantify modeling results per dimension.

---

## Key Interactions
- **Click a sample bar (center)** to highlight that sample across all panels (word cloud emphasis, predicted series highlighted, cluster membership indicated).
- **Click trend examples** in Left‑2 to switch between two predefined trend scenarios.
- **Mouse wheel** over Left‑2 trend to zoom in/out the time-series.
- **Select LSTM window sizes** in Left‑3 and trigger a re-computation (or compare precomputed results) to inspect how the scoring metric changes.
- **Hover** to reveal tooltips with exact numeric values for bars, words, and series points.
- **Cluster controls** in Right‑2: change `k` (number of clusters) and recompute KMeans (if running in the browser with precomputed embeddings) or toggle between precomputed cluster assignments.

---

## Expected Data Inputs / Schema (suggested)
The visualization expects structured JSON or CSV inputs. Below is a suggested JSON schema sketch:

```json
{
  "samples": [
    {
      "id": "sample_01",
      "features": {"featA": 0.12, "featB": -0.03, "...": 0.5},
      "feature_importances": {"featA": 0.34, "featB": 0.21, "...": 0.01},
      "time_series_examples": {
        "trendA": {"timestamps": [...], "values": [...]},
        "trendB": {"timestamps": [...], "values": [...]}
      },
      "lstm_predictions": {
        "window_10": [...],
        "window_20": [...],
        "window_30": [...]
      },
      "embedding": [0.12, 0.05, ...],
      "FNS_scores": {"dim1": 0.8, "dim2": 0.55, "...": 0.4}
    }
  ],
  "meta": {
    "dimension_names": ["dim1", "dim2", "..."],
    "sample_count": 30
  }
}
```

**Notes**
- `feature_importances` are used to generate the word cloud in Left‑1.
- `time_series_examples` provides the two example trends for Left‑2.
- `lstm_predictions` should include model outputs for each window variant to be shown in Right‑1.
- `embedding` vectors are used for downstream clustering (Right‑2).
- `FNS_scores` are per-dimension scores used in Right‑3 and central bar chart.

---

## How to Run Locally
1. Place `index.html`, CSS, JS and all resource files (data JSON/CSV, scripts) in a single directory (or organized subdirectories with correct relative paths).
2. Start a simple HTTP server from that directory:
   - Python 3:
     ```bash
     python -m http.server 8000
     ```
   - Then open `http://localhost:8000/index.html` (or `visualization.html`).
3. Alternatively, upload to any static host (GitHub Pages, Netlify, Vercel). If using GitHub Pages, ensure relative paths and data files are committed.

---

## Recommended Front-end Stack / Libraries (optional)
- Core: **HTML5**, **CSS3**, **Vanilla JavaScript** or modern frameworks (React / Vue / Svelte) for app structure.
- Visualization: **D3.js**, **Plotly**, **ECharts**, or **Chart.js**.
- UI: **Bootstrap**, **Tailwind CSS**, or custom CSS for layout.
- Clustering & simple ML logic: can be precomputed (Python) or use in-browser libs like **ml5.js** or **tensorflow.js** for light inference.
- Hosting: **GitHub Pages**, **Netlify**, **Vercel** for static deployment.

---

## Recommended UX & Engineering Notes
- Keep data files small or implement lazy-loading for large time-series. Precompute heavy ML steps (training, clustering) on the backend and ship only results to the front-end for responsive interactions.
- Use accessible colors and provide legends for dimensions and clusters.
- Provide an export/CSV download option for selected sample details and cluster assignments.
- Document the meaning of **FNS** and any custom scoring metric in a separate `METRICS.md` if used across projects.

---

## License & Attribution
Include a short license note (e.g., MIT) if you plan to open-source the front-end.

---

## Contact / Maintainer
- Author: <Your Name>
- Project: Interactive Visualization Platform for Multi-window LSTM Experiments
- Maintainer contact: <your-email@example.com>

---

**Environment note:** This interactive visualization platform requires a front-end environment based on **HTML, CSS and JavaScript** and a static file server or hosting service to serve the files. Heavy ML training and clustering are recommended to be done offline (e.g., in Python) and the resulting artifacts exported for front-end consumption.
