# ClickLess Charge

[![CI](https://github.com/hridaypradhan/clickless-charge/actions/workflows/ci.yml/badge.svg)](https://github.com/hridaypradhan/clickless-charge/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Project status: research prototype](https://img.shields.io/badge/status-research%20prototype-6f42c1)](#project-status-and-limitations)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-0A8CCF)](https://deepwiki.com/hridaypradhan/clickless-charge)

ClickLess Charge is a provenance-aware conversational agent for verified EV charging plans. It combines natural-language request understanding, deterministic itinerary planning, independent feasibility verification, knowledge-graph evidence, and a local language model.

One request becomes a connector-compatible, battery-feasible itinerary with sourced evidence and explicit trade-offs. A Google Maps handoff is created only after the driver approves an option.

## How it works

1. **Understand the trip.** Extract the origin, destination, vehicle, battery state, arrival target, connector constraints, detour limit, amenity preferences, and trade-off profile. Config C asks for missing safety-critical information instead of guessing.
2. **Retrieve grounded candidates.** Find charging stations along the route from a versioned AFDC and OpenStreetMap snapshot. Config C enriches displayed evidence through a knowledge graph.
3. **Plan and verify.** Build itineraries with deterministic energy and charging-time models, then independently replay each result against authoritative data and hard constraints.
4. **Rank and explain.** Compare feasible plans using a minutes-equivalent cost model and present alternatives such as the least-detour or best-amenity option.
5. **Hand off with approval.** Generate a Google Maps route only after the driver selects and approves an itinerary.

See the checked-in [architecture guide](docs/ARCHITECTURE.md) or the generated, source-linked [interactive DeepWiki](https://deepwiki.com/hridaypradhan/clickless-charge) for a deeper system walkthrough.

## Example

```powershell
python -m clickless plan --config C `
  "From Downtown Los Angeles to Santa Monica in my Model 3 Long Range, `
  I have 25% battery and want to arrive with at least 20%, `
  and I'd like a coffee shop while I charge"
```

Abbreviated output:

```text
Stop at Los Angeles, CA - Industrial Street - Tesla Supercharger
  Charge 24% -> 28% in about 4 min (estimate)
  Connector: NACS, 250 kW
  Source: AFDC cached snapshot (source updated 2026-06-18)
  Nearby: Daily Dose, Cafe Dulce Dos, Go Get Em Tiger

Arrive in Santa Monica with about 22% after ~33 min total.
Why this ranks first: driving 29 min + charging 4 min + detour penalty + ...
Alternative: a lower-detour option that takes about 11 min longer and loses coffee.

Open this route in Google Maps? (approval required)
```

Six end-to-end scenarios, including clarification, accessibility, infeasibility, multi-stop routing, and preference trade-offs, are documented in the [demo guide](docs/DEMO_SCRIPT.md).

## Technical highlights

- **Deterministic itinerary search:** routed-leg energy simulation and label-setting search construct feasible single- and multi-stop plans.
- **Independent verification:** a separate verifier replays complete itineraries and reports structured violations rather than trusting planner output.
- **Comparable language stacks:** rules and TF-IDF provide a classical baseline; local Qwen and Sentence-BERT provide the modern language stack.
- **Grounded evidence:** Config C adds knowledge-graph facts, source identifiers, and freshness labels to displayed evidence.
- **Explicit trade-offs:** a minutes-equivalent cost model ranks feasible plans while preserving understandable alternatives.
- **Safe interaction boundaries:** incomplete critical requests can trigger clarification, infeasible requests return grounded reasons, and external handoff requires approval.
- **Frozen evaluation:** the repository includes the benchmark, annotations, aggregate reports, analyses, and run metadata used for the final comparison.

## Evaluation highlights

All four evaluated configurations completed the frozen 100-item held-out TEST split without failed configurations, evaluation errors, or LLM fallbacks.

| Outcome | Config A | Configs B/C | Scope |
|---|---:|---:|---|
| Exact request match | 0.380 | **0.720** | 100 held-out requests |
| Oracle-feasible planning | 0.386 | **0.571** | Cases for which the independent oracle found a feasible plan |
| nDCG@3 | 0.699 | **0.956** | 17 scoreable requests from a 21-item relevance subset |

B, C, and the C-noKG ablation produced identical request-understanding and planning outcomes in the final run. Config C's measured distinction was complete KG source coverage for its displayed evidence—not a change in the selected plans. The nDCG subset is small and its confidence intervals are wide.

Evidence and caveats:

- [Final TEST analysis](evaluations/final/ANALYSIS.md)
- [Recomputed final report](evaluations/final/20261128T100314Z_recomputed/report.md)
- [Ranking relevance and nDCG analysis](evaluations/final/ndcg.md)
- [Double-annotation agreement](evaluations/final/double_annotation_agreement.md)
- [Evaluation methodology and reproduction](evaluations/README.md)

## Quick start

Python 3.10 or newer is required. The shortest path uses Config A and the bundled fixture data, so it needs no snapshot, language model, API key, or network service.

### 1. Create an environment and install

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev,nlp,kg]"
```

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev,nlp,kg]"
```

### 2. Run the fixture demo

```bash
python -m clickless plan --config A --no-input "From Phoenix to Flagstaff in my Spark LR, I have 65% battery and want to arrive with at least 20%, lunch stop and a wheelchair accessible restroom please"
```

### 3. Enable Configs B and C

Configs B and C replace the classical request-understanding stack with local Qwen and Sentence-BERT. Config C also enables knowledge-graph evidence and clarification.

1. Install and run Ollama with the pinned `qwen3:8b` model described in the [local Qwen guide](docs/VOYAGER_LOCAL.md). Using another model changes the evaluated configuration.
2. Download and verify the frozen real-data snapshot by following the [snapshot guide](data/snapshot/README.md).
3. Point the application at both services:

   Windows PowerShell:

   ```powershell
   $env:CLICKLESS_DATA_SOURCE = "snapshot"
   $env:VOYAGER_BASE_URL = "http://localhost:11434/v1"
   Remove-Item Env:VOYAGER_API_KEY -ErrorAction SilentlyContinue
   python -m clickless.data.snapshot_report --verify-only
   python -m clickless plan --config C "<your request>"
   ```

   macOS or Linux:

   ```bash
   export CLICKLESS_DATA_SOURCE=snapshot
   export VOYAGER_BASE_URL=http://localhost:11434/v1
   unset VOYAGER_API_KEY
   python -m clickless.data.snapshot_report --verify-only
   python -m clickless plan --config C "<your request>"
   ```

The verification command must report `verify_manifest() -> [] (intact)`. The detailed guide covers the pinned model digest, Ollama warm-up, hosted-provider compatibility, and smoke tests.

## Configurations

Every configuration uses the same planner and verifier. The variations isolate changes in request understanding, candidate matching, evidence, and explanation.

| Configuration | Request understanding | Matching and evidence | Interaction and explanation |
|---|---|---|---|
| **A — classical baseline** | Rules | Category-gated TF-IDF | Rejects incomplete requests; template explanation |
| **B — modern language stack** | Local Qwen 3 8B | Sentence-BERT | Rejects incomplete requests; template explanation |
| **C — hybrid** | Local Qwen 3 8B | Sentence-BERT + KG evidence | Clarification, source/freshness labels, grounded explanation |
| **C-noKG — ablation** | Local Qwen 3 8B | Sentence-BERT without KG evidence | Config C behavior without the KG contribution |

The profiles are wired in [`configs/config_a.yaml`](configs/config_a.yaml), [`config_b.yaml`](configs/config_b.yaml), [`config_c.yaml`](configs/config_c.yaml), and [`config_c_nokg.yaml`](configs/config_c_nokg.yaml).

## Usage

| Task | Command |
|---|---|
| Interactive grounded plan | `python -m clickless plan --config C "<request>"` |
| Noninteractive JSON result | `python -m clickless plan --config A --no-input --json "<request>"` |
| Fixture demonstration | `python -m clickless plan --config A --no-input "From Phoenix to Flagstaff in my Spark LR, I have 65% battery, lunch stop"` |
| Run the non-network tests | `python -m pytest -m "not network"` |

GNU Make is optional; the direct Python commands work on Windows, macOS, and Linux. Real-data planning is limited to routes available in the frozen snapshot's route cache.

## Data and reproducibility

The frozen snapshot contains versioned AFDC charging stations, OpenStreetMap amenities, cached route measurements, and curated vehicle information. Its large generated files are distributed separately rather than committed to Git. The repository retains the integrity manifest, build and validation code, benchmark, annotations, and evaluation artifacts.

- [Download the frozen `snapshot-v1` release](https://github.com/hridaypradhan/clickless-charge/releases/tag/snapshot-v1)
- [Snapshot download, verification, and build process](data/snapshot/README.md)
- [Data layout and provenance](data/README.md)
- [Frozen benchmark](benchmark/README.md)
- [Annotation guide](docs/ANNOTATION_GUIDE.md)
- [Evaluation reproduction](evaluations/README.md)

## Repository map

| Path | Purpose |
|---|---|
| [`src/clickless/`](src/clickless) | Runtime pipeline: contracts, data, NLU, retrieval, KG, planning, ranking, explanation, and handoff |
| [`src/evaluation/`](src/evaluation) | Benchmark harness, independent oracle, metrics, statistics, and reporting |
| [`configs/`](configs) | Configuration wiring and energy, retrieval, relaxation, and trade-off policies |
| [`benchmark/`](benchmark) | Frozen requests, DEV/TEST split, relevance labels, and double annotations |
| [`evaluations/`](evaluations) | Methodology, stored reports, machine-readable summaries, and final analyses |
| [`tests/`](tests) | Unit, integration, contract, property, and smoke tests |
| [`docs/`](docs) | Architecture, operational guides, competency questions, and decision records |

## Project status and limitations

ClickLess Charge is a research prototype, not a production navigation or charging-availability service.

- Station, amenity, vehicle, and route data come from a frozen snapshot; live charger occupancy and outages are not represented.
- Only trips covered by the snapshot's route cache can be planned without building additional routes.
- Energy use, arrival battery state, and charging duration are model estimates, not guarantees.
- Configs B and C require the pinned local language model for evaluated behavior.
- Google Maps is a handoff target, not an integrated routing authority, and the link is created only after approval.
- The final aggregate reports and analyses are preserved. The original per-item JSON outputs from the 100-item final run were not retained in Git.
- The system has not been deployed as a public or production service.

## Origins and contributions

ClickLess Charge was originally developed by a five-person Arizona State University team for CSE 573 Semantic Web Mining in Fall 2026. This repository is Hriday Pradhan's maintained portfolio fork; the [upstream repository](https://github.com/aaryapendharkar/G9---P4-ClickLess-AI----Conversational-Agent), [Issues](https://github.com/aaryapendharkar/G9---P4-ClickLess-AI----Conversational-Agent/issues), and [Pull Requests](https://github.com/aaryapendharkar/G9---P4-ClickLess-AI----Conversational-Agent/pulls) preserve the collaborative development record.

| Contributor | Primary ownership and significant merged work |
|---|---|
| **Hriday Pradhan** | Routing and cached OSRM integration; energy, charging-time, vehicle AC-acceptance, and accessibility constraints; multi-stop itinerary search, verification, and minimum-cost relaxation; ranking and trade-off presentation; real TF-IDF amenity matching and credit-policy analysis; Config C evidence integration; CLI clarification flow; benchmark requests and blind annotations; cross-platform setup and CI |
| **Aarya Balkrishna Pendharkar** | AFDC/OSM ingestion, normalization, provenance, curated vehicles, place geocoding, snapshot construction and release automation, route-cache workflows, Google Maps URLs and approval gate, KG competency-query coverage, benchmark annotations, and repository governance |
| **Deepti Ravi Kumar** | Rules and local-Qwen extraction, prompt and Voyager-client integration, connector/place/SoC/model-year parsing, multi-turn clarification, priority phrases, LLM fallback diagnostics, grounded explanations, local-model setup, benchmark annotations, and handoff metrics |
| **Manas Tole** | Corridor and indexed retrieval, shared preference-category gating, Sentence-BERT matching, ontology, knowledge graph, and competency queries |
| **Ian Mello** | Benchmark schema, splits, relevance packets, and agreement analysis; distributed candidate retrieval; independent planning oracle; request, planning, trade-off, grounding, handoff, latency, provenance, and nDCG metrics; final-run safeguards, statistical analysis, and stored reports |

Shared contracts required team review, and pipeline integration rotated among team members. The ownership table describes primary responsibility rather than exclusive authorship; the commit, Issue, and Pull Request history provides the detailed record.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — pipeline structure, configuration wiring, and dependency boundaries
- [Interactive DeepWiki](https://deepwiki.com/hridaypradhan/clickless-charge) — generated, source-linked architecture documentation and repository Q&A
- [Demo guide](docs/DEMO_SCRIPT.md) — six prepared end-to-end scenarios
- [Snapshot guide](data/snapshot/README.md) — download, verification, construction, and publishing
- [Local Qwen setup](docs/VOYAGER_LOCAL.md) — Ollama, pinned model, provider compatibility, and smoke tests
- [Evaluation methodology](evaluations/README.md) — benchmark, metrics, oracle, and reproduction
- [Final evaluation artifacts](evaluations/final/README.md) — reports, supplementary analyses, and artifact boundaries
- [Trade-off model](docs/TRADEOFFS.md) — feasibility-first ranking and minutes-equivalent costs
- [Independent oracle](docs/EVALUATION_ORACLE.md) — evaluation-only feasibility model and disagreement handling
- [Architecture decisions](docs/decisions) — rationale, consequences, and approval history
- [Contributing](CONTRIBUTING.md) — development workflow, tests, data handling, and ADR process
