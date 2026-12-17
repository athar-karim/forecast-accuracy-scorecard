# Forecast Accuracy Scorecard

Separate absolute forecast error from directional over- and underestimation.

[Try the live demo](https://athar-karim.github.io/forecast-accuracy-scorecard/) · [Athar Karim’s portfolio](https://athar-karim.github.io/) · [Methodology](docs/methodology.md)

## Get Started

1. Download or clone this repository.
2. From its folder, run:

   ```sh
   python3 -m http.server 8000
   ```

3. Open http://localhost:8000/. Compare an account owner's aggregate accuracy and directional miss with the underlying periods.

No build step is required. Keep the contents and relative paths together.

## What’s Included

- **index.html**: standalone browser demo; sample data is embedded or provided in an adjacent fixture.
- **docs/methodology.md**: decision, walkthrough, technical notes, and limitations.
- **LICENSE**: MIT terms for the materials included in this distribution.

No separate runtime files are needed.

## Scope

This is a browser demonstration on sample data, not a production application or a release of any private workbook or service. A low net error can hide large offsetting misses; compare both measures.

Built by Athar Karim. See the [portfolio](https://athar-karim.github.io/) for the broader project.
