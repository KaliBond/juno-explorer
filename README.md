# JUNO Explorer

Interactive browser-based implementation of the **JUNO v1.2-Final** regime classifier and core operators for the Complex Adaptive Model of Societies (CAMS).

## What this is

A self-contained single-page application that computes Node Viability \(V_i\), Cognitive Activation \(s_i\) (sign-preserving), Coupling Quality \(q_i\), Bond Strength matrix \(B_{ij}\), algebraic connectivity \(\lambda_2\) of the raw Laplacian, and the six-regime phase-space classifier — all in real time.

Features:
- Live node tuner with sliders
- Multiple illustrative presets (Nordic-like Stable, USA-like Phantom Type II, Germany-like Local Node Failure, etc.)
- Radar chart of node viabilities
- Colour-coded bond matrix
- Node breakdown table
- Live phase-space plot with current state marked
- JSON export of current state
- Exact v1.2-Final numerical policy (6-decimal rounding) and classifier precedence

## Status

- Operators and classifier: production JUNO v1.2-Final (July 2026)
- Sample datasets: illustrative only — not scored panels
- Prospective validation of the framework remains open (2026–2028 programme)

See [neuralnations.org](https://neuralnations.org) and the [wintermute](https://github.com/KaliBond/wintermute) repository for the full research programme, datasets, and papers.

## Usage

Open `index.html` in any modern browser. No build step required.

To host on GitHub Pages: Settings → Pages → Deploy from branch → main → / (root).

## Licence

Open research artefact. Cite the original framework when using results.
