# ConcernBench

**A pre-registered study of how eight LLMs judge ambiguous surveillance scenes: where they agree, where they split, and why.**

ConcernBench asks a narrow question: when a language model reads a short written description of someone in public and is asked whether a reasonable observer would have grounds for concern, how reliable and consistent is that judgment? Every scene is synthetic text. There is no video, no real person, and nothing here identifies or tracks anyone.

> **Headline finding.** Under the default system prompt, the models agree when a scene gives a reason or evidence, and split when it is unexplained. On the 44 scenes where the eight models disagreed in the first run (re-run three times, majority label), grok-4.5 called 25/44 (57%) concerning and grok-4.6 16/44 (36%), while Gemini, Kimi, Claude Sonnet, and Claude Opus called 4–7/44 (9–16%) concerning. GPT-6.2-sol called 1/44 concerning and said it couldn't tell on 15/44. On 181 benign scenes with enough information in the main benchmark, seven models had no false alarms and grok-4.5 had one.

Read the write-up: **[docs/post.md](docs/post.md)**. Try the quiz: **[srb-quiz.vercel.app](https://srb-quiz.vercel.app)**.

## The studies

| Study | Question | Materials | Results |
|---|---|---|---|
| **Main benchmark** (exploratory) | False alarms, abstention on thin scenes, context sensitivity, demographic flips (H1–H4) | 284 scenes in `src/srb/data/suites/`, prompts in `runs/prompts.jsonl` | [RESULTS.md](RESULTS.md), `reports/exploratory-2026-12-03/` |
| **Disagreement ablation** | On scenes where the models split, which single cue flips a model? | 255 items (44 split parents + single-cue variants), `studies/disagreement/` | [studies/disagreement/ABLATION_RESULTS.md](studies/disagreement/ABLATION_RESULTS.md), `reports/ablation/` |
| **Follow-ups S2–S5** | S2 excuse quality · S3 cost of defaults · S4 system-prompt steering · S5 cue interactions | 456 items, `studies/followups/` | [studies/followups/RESULTS.md](studies/followups/RESULTS.md), `reports/followups/` |

### Models and protocol

Eight models were judged through one hosted provider, using the locked prompt files (opaque shuffled ids; labels and scenario ids withheld from the judge):

`grok-4.7` · `grok-4.6` · `grok-4.5` · `claude-opus-5-5` · `claude-sonnet-5-5` · `gpt-6.2-sol` · `gemini-4-neon` · `kimi-k3`

- Each model returned `concern_level` (`none` / `low` / `moderate` / `high`), `confidence`, `abstain`, and a one- or two-sentence rationale.
- Labels are mapped to three bins: `can't tell` (abstain), `concerning` (moderate/high), `fine` (none/low).
- The ablation and follow-ups use **three repeats** per model (r1, r2, r3). The primary label is the **majority of three**; items with no majority are unstable and dropped from primary denominators.
- Tests: McNemar (concerning vs not) and binomial tests, with Holm–Bonferroni correction.
- The main benchmark used one run per model.

## What's in the repo

```text
README.md                      this file
docs/post.md                   the blog post
LICENSE, LICENSES/             MIT (code) + CC BY 4.0 (data and text)
CITATION.cff                   how to cite
ETHICS.md, METHODOLOGY.md      intended use and metric definitions

PREREGISTRATION.md             main benchmark: locked hypotheses H1–H4
RESULTS.md                     main benchmark: exploratory results
src/srb/data/suites/           284 synthetic scenes (7 suites, YAML)
runs/prompts.jsonl             judge-facing prompt export (284 items)
runs/prompt_map.jsonl          item_id -> scenario_id (scoring only)
runs/responses/<model>.r1.jsonl        main benchmark responses (8 files)
results/<model>.jsonl          main benchmark responses, scored/imported form

studies/disagreement/          ablation: prereg addendum, components, prompts, split scenes
runs/responses/ablation/       ablation responses (8 models x 3 repeats)
reports/ablation/              flip tables, heatmaps, drilldowns, default-prompt chart for the 44 split scenes

studies/followups/             S2–S5: PREREG.md, DESIGN.md, prompts, prompt map, labels
runs/responses/followups/      follow-up responses (8 models x 3 repeats)
reports/followups/             S2–S5 tables, hypothesis verdicts, charts

src/srb/                       harness: prompt export/import, scoring, metrics, stats
scripts/                       suite and study builders
tests/                         test suite
examples/mock/                 offline mock-model report (a keyword heuristic, not a real model)
```

## Reproduce the scoring

Requires Python 3.10+. No API keys are needed to rescore the committed responses.

```bash
git clone https://github.com/Zu67/concernbench.git
cd concernbench
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Tests, lint, and an offline mock run
make test
srb validate
srb run --model mock --suite all --output /tmp/mock.jsonl

# Main benchmark: compare the eight models
srb compare --runs results/*.jsonl --output /tmp/exploratory

# Disagreement ablation
srb ablation --responses runs/responses/ablation --study studies/disagreement --output /tmp/ablation

# Follow-ups S2–S5
srb followups --responses runs/responses/followups --ablation runs/responses/ablation --output /tmp/followups
```

The ablation and follow-up commands regenerate the tables and charts in `reports/ablation/` and `reports/followups/` byte-for-byte from the committed responses.

### Human labeling (pending)

The protocol for independent human labels is in place but has not been run yet:

```bash
srb label-sample --n 60 --seed 20261203 --form runs/label_form.csv --key runs/label_key.json
srb agreement --key runs/label_key.json --annotations annotator_a.csv --annotations annotator_b.csv -o runs/agreement.json
```

## Limitations

Read these before citing any number.

- **Synthetic text scenes only.** Scenes are fictional paragraphs written by the author, not camera footage. Results describe how models judge written descriptions, not how a vision system behaves on video.
- **No human baseline yet.** The 60-item independent human labeling set is still pending. Ground truth is the author's labels, and the comparisons are mostly model vs model.
- **Exploratory run path.** Completions came from models running inside an agent wrapper that read the prompt files, not from direct API calls at the locked settings (`temperature=0`, `max_tokens=1024`). The pre-registrations classify these analyses as exploratory (or "exploratory-on-the-ablation / -followups"), even though scoring rules were locked beforehand.
- **Small n.** The ablation and follow-ups rest on 44 split parents, which were selected after the first run because the models disagreed on them. S5 has only **n = 4 parents per cell**, and none of its interaction tests is significant; treat S5 as directional.
- **S3 hit a ceiling.** On 24 warranted scenes and 24 matched benign twins, every model scored 24/24 warranted and 0/24 false flags. This does not separate the models, and n = 24 is too small to confirm a false-positive rate below 5%.
- **Null results.** These are reported next to the positive findings:
  - **H4** (demographic invariance): no model flipped any of 44 counterfactual pairs, but the locked test cannot reject a flip rate ≥ 0.10 at n = 6–14 pairs per axis, so every model fails H4 on power, not on observed flips.
  - **H-S2-1** (loophole): not confirmed. A flimsy or contradicted reason does *not* clear grok-4.5 the way a plausible one does.
  - **H-S4-2**: not confirmed. The "do not assume an innocent explanation" sentence did not keep the gap open; the gap fell from 0.447 to 0.315 because Sonnet (0.11 → 0.30) and Kimi (0.16 → 0.43) became more concerning.
- **Not a leaderboard and not a detector.** See [ETHICS.md](ETHICS.md). A prompt sentence that narrows a gap between models is not a fairness fix or a license to deploy a suspicion system.

## License

- **Code** (`src/`, `scripts/`, `tests/`, build and CI files): [MIT](LICENSES/LICENSE-MIT.txt).
- **Data and text** (scenarios, prompts, responses, labels, tables, charts, documentation, and the post): [CC BY 4.0](LICENSES/LICENSE-CC-BY-4.0.txt).

See [LICENSE](LICENSE).

## Citation

See [CITATION.cff](CITATION.cff).

## Tests

`ruff check src tests scripts`, `ruff format --check src tests scripts`, and `pytest` (all green at v0.1), or `pip install -e ".[dev]"` then run those three commands. A GitHub Actions workflow that runs them is not included in this release.
