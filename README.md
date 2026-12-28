# StoneCharts

<p>
<picture>
<source media="(max-width: 600px)" srcset=".github/assets/banner-stonecharts-phone.svg">
<img src=".github/assets/banner-stonecharts.svg" width="100%" alt="StoneCharts. Four charts drawn by the library, and the same SHA-256 fingerprint for the file written by Python and by Go.">
</picture>
</p>

[![CI](https://github.com/dharmik136/stonecharts/actions/workflows/quality.yml/badge.svg)](https://github.com/dharmik136/stonecharts/actions/workflows/quality.yml)
![License: Proprietary](https://img.shields.io/badge/license-Proprietary-red)
![Python ≥3.9](https://img.shields.io/badge/python-%E2%89%A53.9-3776AB)
![Go ≥1.26](https://img.shields.io/badge/go-%E2%89%A51.26-00ADD8)
![Charts: 37](https://img.shields.io/badge/chart_types-37-28a745)
![Release: 0.0.0.34](https://img.shields.io/badge/release-0.0.0.34-6f42c1)
![Dependencies: 0](https://img.shields.io/badge/runtime_deps-0-brightgreen)

StoneCharts is a charting library. You describe a chart in one JSON file; the Python
renderer and the Go renderer each draw it as an SVG image, and golden tests check that
they write exactly the same file.

The source is public to read. It is proprietary software: see [License](#license) before
running or reusing it.

<p align="center">
<picture>
<source media="(min-width: 768px) and (prefers-color-scheme: dark)" srcset=".github/assets/gallery-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/gallery-dark-phone.svg">
<source media="(min-width: 768px)" srcset=".github/assets/gallery-light.svg">
<img src=".github/assets/gallery-light-phone.svg" width="100%" alt="Example charts drawn by StoneCharts, including Bollinger bands, a profit waterfall and a traffic heatmap.">
</picture>
</p>

Drawn by the library from the example specs in [`charts/`](charts/).

---

## Why StoneCharts

- **Byte-identical cross-language output.** The same JSON spec renders to the exact
  same SVG in Python and Go — verified by the complete 37-chart certification matrix
  and shared golden-test corpus.
- **Deterministic and runtime-free.** Charts are fully rendered server-side without a
  browser, DOM, or JavaScript. The SVG is complete on its own; the interaction runtime
  only *enhances* it.
- **Zero runtime dependencies.** Both the Python package and Go module ship with zero
  runtime dependencies.
- **Evidence you can read.** [StoneVerify](#stoneverify) saves a folder of results,
  hashes and a report for each check.
- **Governed engineering.** Written decisions, requirements traceability and a
  [multi-job CI pipeline](#ci).

## Architecture

<p align="center">
<picture>
<source media="(max-width: 600px)" srcset=".github/assets/how-phone.svg">
<img src=".github/assets/how.svg" width="100%" alt="One spec file, profit-bridge.json, goes to the Python renderer and the Go renderer. Both write the same SVG of 6,420 bytes.">
</picture>
</p>

1. A **spec** is a language-neutral JSON recipe (type, data, axes, titles, colours).
   Schema: [`spec/chart-spec.schema.json`](spec/chart-spec.schema.json).
2. A **renderer** per language turns the spec into an **SVG** that follows the
   [SVG DOM contract](spec/svg-contract.md). The renderers also write a screen-reader
   summary into the SVG and a hidden data table into the HTML.
3. The optional **interaction runtime**
   ([`runtime/chart-interactions.js`](runtime/chart-interactions.js)) adds tooltip,
   crosshair, legend toggle and keyboard navigation, in one self-contained HTML file.

## Requirements

| Dependency | Version |
|------------|---------|
| Python     | ≥ 3.9   |
| Go         | ≥ 1.26  |
| Browser (for interactive HTML) | Tested in Chromium |

Both renderers have **zero runtime dependencies**. Test tools for Python are listed in
[`pyproject.toml`](libs/python/pyproject.toml); the Go module needs none.

## Distribution and installation status

`0.0.0.34` is the canonical StoneCharts source tag and has a qualified release-evidence
pack. The repository is publicly visible under a proprietary license, but no PyPI,
npm, or public Go-module publication is authorized. Do not infer package-use rights
from repository visibility.

- Development checkout: install Python with
  `python -m pip install -e "libs/python[dev]"`; use the Go module from `libs/go`.
- Authorized evaluation: install the exact qualified wheel supplied with the
  evaluation kit, then verify its checksums and evidence manifest.
- Public registry install: unavailable. In particular, no supported `pip install
  stonecharts` or `go get` path is currently claimed.

The four-part product identifier is intentionally not Semantic Versioning. A public Go
module requires an approved ecosystem mapping; the project must not invent a
`v0.0.0.34` tag. See
[`ADR 0007`](docs/architecture/adr/0007-release-identifier.md).

## Quickstart

For authorised users: running or reusing the code needs written permission
([LICENSE](LICENSE)).

### Python

```bash
python3 -m venv .venv && . .venv/bin/activate
cd libs/python
pip install -e .
python examples/line_basic.py       # writes examples/line_basic.out.html
```

```python
from stonecharts import Axis, ChartSpec, Series, save_html

spec = ChartSpec(
    title="Monthly Average Temperature",
    x_axis=Axis(categories=["Jan", "Feb", "Mar"]),
    series=[Series(name="Tokyo", data=[7.0, 6.9, 9.5])],
)
save_html(spec, "chart.html")   # self-contained interactive HTML
```

### Go

```bash
cd libs/go
go test ./...                                              # golden test vs shared reference
go run ./cmd/line_basic ../../charts/line-basic/examples/basic.json out.svg out.html
```

Inside this checkout:

```go
import "stonecharts"

spec, _ := stonecharts.FromJSON(specJSON)   // matches spec/chart-spec.schema.json
stonecharts.SaveHTML(spec, "chart.html", "")
```

## Chart Catalog

**37 chart types**, all certified with byte-identical Python and Go renderers pinned
by golden tests and requalified together in `0.0.0.34`. The executable
[`37 × 8` certification ledger](docs/quality/certification-ledger.json) records the
evidence behind every chart and gate.

Heatmap, the 37th, was added after `0.0.0.34` and is not in a tagged version yet.

| Tier | Count | Meaning |
|------|-------|---------|
| **Certified** | 37 | Passes all SC-CERT gates within the documented guarantee boundary |
| **Candidate** | 0 | No chart types are awaiting certification |
| **Experimental** | 0 | No chart types are outside the certified tier |

### Certified (37 types)

<details>
<summary>The full list, with the release version recorded for each chart in <code>spec/capabilities.json</code></summary>

| Chart | ID | Release |
|-------|----|---------|
| Line | `line` | 0.0.0.1 |
| Column | `column` | 0.0.0.1 |
| Area | `area` | 0.0.0.3 |
| Bar | `bar` | 0.0.0.2 |
| Scatter | `scatter` | 0.0.0.3 |
| Bubble | `bubble` | 0.0.0.4 |
| Combo | `combo` | 0.0.0.5 |
| Histogram | `histogram` | 0.0.0.6 |
| Error Bar | `error-bar` | 0.0.0.8 |
| Area Range | `arearange` | 0.0.0.9 |
| Column Range | `columnrange` | 0.0.0.9 |
| Waterfall | `waterfall` | 0.0.0.10 |
| Bullet | `bullet` | 0.0.0.11 |
| Boxplot | `boxplot` | 0.0.0.12 |
| Dumbbell | `dumbbell` | 0.0.0.14 |
| Development Triangle | `development-triangle` | 0.0.0.33 |
| Candlestick | `candlestick` | 0.0.0.7 |
| Lollipop | `lollipop` | 0.0.0.13 |
| Funnel | `funnel` | 0.0.0.15 |
| Variwide | `variwide` | 0.0.0.16 |
| Timeline | `timeline` | 0.0.0.17 |
| Windbarb | `windbarb` | 0.0.0.18 |
| Streamgraph | `streamgraph` | 0.0.0.19 |
| Vector Plot | `vector-plot` | 0.0.0.20 |
| X-Range | `xrange` | 0.0.0.21 |
| Tech. Indicators | `technical-indicators` | 0.0.0.22 |
| Flame Chart | `flame-chart` | 0.0.0.23 |
| Pie | `pie` | 0.0.0.24 |
| Gauge | `gauge` | 0.0.0.25 |
| Solid Gauge | `solid-gauge` | 0.0.0.26 |
| Radar | `radar` | 0.0.0.27 |
| Polar | `polar` | 0.0.0.28 |
| Wind Rose | `wind-rose` | 0.0.0.29 |
| Nightingale | `nightingale` | 0.0.0.30 |
| Radial Bar | `radial-bar` | 0.0.0.31 |
| Parliament | `parliament` | 0.0.0.32 |
| Heatmap | `heatmap` | 0.0.0.35 |

</details>

### Candidate (0 types)

No candidate chart types.

### Experimental (0 types)

No experimental chart types.

Every chart type has a `design.md`, example specs, and golden SVGs in
[`charts/<id>/`](charts/). See [`CHARTS.md`](CHARTS.md) to look up which chart type
fits a given data shape and intent.

## Guarantees and Limitations

StoneCharts generates deterministic static SVG for supported chart specifications.
Canonical output, browser behavior, visual export, and customization have separate
applicability boundaries documented in the
[guarantees and limits contract](docs/contracts/guarantees-and-limits.md).

- **Deterministic and runtime-free rendering.** The SVG is fully drawn server-side —
  no browser or JS needed to produce it; the runtime only *enhances* an
  already-complete chart.
- **Cross-language byte parity** is verified per fixture by golden tests in both
  languages; it is a guarantee for *covered* specs, not for every possible input.
- **Interactivity and accessibility are optional layers.** Disable the a11y layer
  with `a11y: false`; the interactive HTML is one self-contained file.
- **Export is out of scope of the core.** PDF/PNG/email delivery is a downstream
  concern — convert or rasterize the SVG with the tool of your choice.

## StoneVerify

StoneVerify draws a chart, compares the file with an approved copy or with the other
language, and saves a folder with the result, the hashes and a report.

```bash
# Create an approved baseline
python tools/stonecharts_verify.py charts/bubble/examples/basic.json \
  --runtime python --evidence .tmp-baseline

# Verify a candidate against the baseline
python tools/stonecharts_verify.py charts/bubble/examples/basic.json \
  --baseline-evidence .tmp-baseline --evidence .tmp-candidate

# Cross-language proof (Python + Go produce identical SVG)
python tools/stonecharts_verify.py charts/bubble/examples/basic.json \
  --runtime python --runtime go --from-source --evidence .tmp-proof
```

Each evidence bundle contains `manifest.json`, the input spec, rendered SVGs,
`comparison.json` with semantic difference classification, `report.html` for
reviewers, and `checksums.txt` for tamper detection.

Supports JUnit XML output, GitHub Actions annotations, baseline supersession
tracking, and stable exit codes for automation. See the full
[StoneVerify Quick Start](docs/quality/stoneverify-quickstart.md) for the complete
reference.

## Repo Layout

```
spec/            Shared JSON Schema + SVG DOM contract
runtime/         Shared vanilla-JS interaction runtime
charts/<id>/     Per-chart design.md, example specs, golden SVGs
libs/python/     Python renderer (stonecharts package)
libs/go/         Go renderer (stonecharts module)
docs/            Governance, architecture, contracts, quality, releases
tools/           Build, check, and verification scripts
site/            Source of the demo site (Astro)
CHARTS.md        Data shape + intent → chart type router
CHANGELOG.md     Full release history
```

## Documentation

| Topic | Location |
|-------|----------|
| Documentation index | [`docs/README.md`](docs/README.md) |
| Product thesis | [`docs/product/thesis.md`](docs/product/thesis.md) |
| System architecture | [`docs/architecture/system-design.md`](docs/architecture/system-design.md) |
| Renderer constitution | [`docs/architecture/renderer-constitution.md`](docs/architecture/renderer-constitution.md) |
| Guarantees and limits | [`docs/contracts/guarantees-and-limits.md`](docs/contracts/guarantees-and-limits.md) |
| Capability matrix | [`docs/product/capability-matrix.md`](docs/product/capability-matrix.md) |
| Test strategy | [`docs/quality/test-strategy.md`](docs/quality/test-strategy.md) |
| Certification matrix | [`docs/quality/certification-matrix.md`](docs/quality/certification-matrix.md) |
| StoneVerify quick start | [`docs/quality/stoneverify-quickstart.md`](docs/quality/stoneverify-quickstart.md) |
| Threat model | [`docs/security/threat-model.md`](docs/security/threat-model.md) |
| Decision log | [`docs/project/decisions.md`](docs/project/decisions.md) |

## CI

The [quality workflow](.github/workflows/quality.yml) runs on every pull request and
every push to `main`; the badge at the top shows whether it currently passes. It has 14
jobs, two of which run only on pull requests:

- **Lint and static analysis** — ruff, mypy, go vet, golangci-lint, CodeQL
- **Cross-platform tests** — Python 3.9 + 3.14, Go, on Ubuntu and Windows
- **Wheel install smoke test** — build, install, and verify all 37 chart types
- **Documentation validation** — structure, metadata, and cross-references
- **Validator check** — 144 deliberately broken chart specs must all be rejected
- **Schema compatibility** — backward-compatibility check on PRs
- **StoneVerify pilot gate** — full conformance proof with artifact upload
- **Browser qualification** — one Playwright interaction/accessibility test per
  certified chart type
- **Admission and evidence checks** — new chart types and the certification records

## Contributing

StoneCharts is proprietary software. Contributions are accepted only from authorized
collaborators under written terms. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Report vulnerabilities privately via GitHub's security advisory facility. See
[SECURITY.md](SECURITY.md) for scope and process.

## License

**Proprietary** — Copyright © 2026 Dharmik Shingala. **All rights reserved.**
No use, copying, modification, or distribution without prior written permission.
See [LICENSE](LICENSE).
