# Contributing

Bug reports, documentation corrections, tests, and focused implementation improvements are welcome. Acceptance is at the maintainer's discretion, particularly when a change would alter the frozen evaluation or data artifacts.

ClickLess Charge began as a five-person team project. This repository is the maintained portfolio fork; the [upstream Issues](https://github.com/aaryapendharkar/G9---P4-ClickLess-AI----Conversational-Agent/issues) and [Pull Requests](https://github.com/aaryapendharkar/G9---P4-ClickLess-AI----Conversational-Agent/pulls) preserve the original collaborative record.

## Getting started

Follow the root [Quick start](README.md#quick-start) to create an environment and run the fixture demonstration. For development, install the test, NLU, and knowledge-graph extras:

```bash
python -m pip install -e ".[dev,nlp,kg]"
```

Direct Python commands are canonical and work on Windows, macOS, and Linux. GNU Make targets are optional conveniences.

## Contribution workflow

1. Open an Issue before a substantial behavioral, architectural, data, or evaluation change. Small documentation and test corrections can go directly to a Pull Request.
2. Create a focused branch such as `fix/verifier-boundary`, `docs/snapshot-setup`, or `feature/retrieval-filter`.
3. Keep each Pull Request to one coherent concern. Explain the problem, approach, verification, and any effect on evaluated behavior.
4. Use imperative, module-prefixed commit messages, for example `planning: reject discontinuous route legs`.
5. Rebase or merge the latest `main` before final review, resolve conflicts deliberately, and ensure the required checks pass.

Avoid broad mechanical rewrites in the same Pull Request as behavioral changes. They obscure review and make the frozen evaluation boundary harder to audit.

## Required checks

Run these for every code change:

```bash
python -m ruff check src tests
python -m pytest -m "not network"
python -m clickless plan --config A --no-input "From Phoenix to Flagstaff in my Spark LR, I have 65% battery, lunch stop"
```

The same core checks run in GitHub Actions. Windows and macOS jobs additionally exercise the CLI, pipeline, benchmark loader, and fixture demonstration.

Run the relevant additional checks when a change affects:

| Area | Additional verification |
|---|---|
| Benchmark files or schema | Load every raw, DEV, and TEST file and run the evaluation tests |
| Snapshot or data loaders | Verify the snapshot manifest and run the data tests |
| Configs B/C or NLU | Run the focused NLU tests and the smoke test in [VOYAGER_LOCAL.md](docs/VOYAGER_LOCAL.md) |
| Knowledge graph | Run KG, competency-query, grounding, and evidence integration tests |
| Planning or ranking | Run the focused planning/ranking tests plus the fixture demonstration |
| Evaluation code | Rebuild a report from copied saved outputs; never modify the preserved final artifacts in place |

Network tests, live AFDC/OSM access, the frozen snapshot, and the pinned local model are intentionally outside ordinary CI. Document any manual verification in the Pull Request.

## Frozen evaluation boundary

The published final results describe the frozen evaluation recorded under `evaluations/final/`; they do not automatically apply to later code changes.

- Do not edit the stored final reports or machine-readable summaries to make a new implementation appear evaluated.
- Label post-evaluation improvements explicitly.
- If a change affects request understanding, retrieval, planning, ranking, evidence, metrics, benchmark data, or configuration, state which prior results may no longer apply.
- New headline claims require a new versioned evaluation with its own commit, snapshot ID, model metadata, outputs, and limitations.
- Synthetic fixtures are for tests and demonstrations; never report their outcomes as real-data evaluation results.

## Data, snapshots, secrets, and generated results

- Never commit `.env`, credentials, API keys, `data/raw/`, `data/cache/`, generated snapshot files, or `results/`.
- The committed `data/snapshot/MANIFEST.json` is the integrity boundary for the released snapshot.
- The frozen `snapshot-v1` release is immutable. Changed source data requires a new snapshot version, manifest, validation report, checksum, and release.
- Keep the frozen TEST split unchanged. Benchmark corrections require documented rationale and a new evaluation boundary.
- Preserve per-field provenance when adding or changing curated vehicle or station data.
- Do not call public AFDC, OSM, geocoding, routing, or model endpoints from ordinary tests.

See the [snapshot guide](data/snapshot/README.md), [annotation guide](docs/ANNOTATION_GUIDE.md), and [evaluation guide](evaluations/README.md) for their canonical procedures.

## Contracts and architecture

Shared contracts under `src/clickless/contracts/` define the boundaries between pipeline stages. A contract change should:

1. Remain backward-compatible where practical.
2. Update `CONTRACTS_VERSION` when the serialized or public contract changes.
3. Include contract, integration, and migration/regression tests.
4. Update the architecture documentation and affected configuration or evaluation code.
5. Add or revise an architecture decision record when the change establishes a lasting policy.

Keep dependency directions consistent with [ARCHITECTURE.md](docs/ARCHITECTURE.md). Avoid bypassing contracts by importing another stage's private implementation.

## Architecture decisions

Use `docs/decisions/0000-template.md` for decisions that materially change:

- public contracts or stage boundaries;
- safety, feasibility, or relaxation policy;
- ranking units or trade-off semantics;
- data-source, snapshot, or provenance policy;
- benchmark, evaluation, or statistical methodology;
- model/provider requirements; or
- externally visible interaction and approval behavior.

An ADR should record the context, decision, consequences, affected artifacts, and validation plan. Historical ADR dates, approvals, and upstream discussion links are evidence and should not be rewritten merely to match the portfolio fork.

## Pull Request checklist

- [ ] The change has a focused scope and clear rationale.
- [ ] Ruff and the non-network tests pass.
- [ ] Relevant focused and manual checks are documented.
- [ ] New behavior has tests.
- [ ] Documentation and configuration are updated without duplicating canonical guides.
- [ ] Frozen artifacts and historical evaluation claims remain unchanged or are explicitly versioned.
- [ ] Generated data, secrets, caches, and results are not committed.
- [ ] Material policy or architecture changes include an ADR.
