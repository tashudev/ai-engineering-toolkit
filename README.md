# AI Engineering Toolkit

**Test the behavior, not just the demo.**

[![Agent Reliability Lab](https://github.com/tashudev/ai-engineering-toolkit/actions/workflows/agent-reliability-lab.yml/badge.svg)](https://github.com/tashudev/ai-engineering-toolkit/actions/workflows/agent-reliability-lab.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](reliability-lab/)

An open-source Python toolkit for **AI agent testing, tool-call reliability, and
reproducible evaluations**. Its dependency-free agent reliability lab covers
fault injection, retries and idempotency, SQLite crash recovery, independent
state verification, targeted mutation checks, and an interactive incident
workbench. Start with the offline quickcheck; no account or paid API is needed.

Maintained by [Harshit Shah (@tashudev)](https://github.com/tashudev) · [engineering portfolio](https://harshitshah.dev/).

## The smallest useful experiment

Imagine a tool reserves two items, but its acknowledgement is lost. An agent
that retries with a different idempotency key can reserve the same items twice.

The lab reproduces this failure using fictional inventory. In the unchanged
simulator, the lost-ack test observes **two handler attempts and one effect**.
Deliberately break the retry key and the same assertion catches **two effects**.
No real inventory, API keys, model calls or paid service are involved.

| What is verified | Evidence |
| --- | --- |
| 14 fault scenarios | [Fault matrix](reliability-lab/README.md#fault-matrix) |
| 99 automated tests | [Hosted CI](https://github.com/tashudev/ai-engineering-toolkit/actions/workflows/agent-reliability-lab.yml) |
| 140 repeated synthetic scenario runs | [Local benchmark](reliability-lab/RESULTS.md) |
| 11 boundary regression tests | [Trust-boundary hardening](reliability-lab/BOUNDARY_RESULTS.md) |
| 6/6 selected broken safeguards detected | [Mutation verification](reliability-lab/MUTATION_RESULTS.md) |

These are **controlled synthetic experiments**, not LLM accuracy, real-user
usage, comprehensive mutation coverage, or production reliability claims.

## Research-software validation pilot

A [reproducible scientific-data example](examples/research-software-validation/README.md) compares a conventional example suite with contract-focused checks on eight selected temperature-processing faults and two valid controls. Both case sets use six examples. This is an illustrative, jointly designed synthetic pilot, not a model benchmark or evidence of real-world scientific correctness.

## Install the experimental v0.1.0 effect-contract package

Python 3.11+, no runtime dependencies. Build and install a local wheel from
this repository; the package is not published to PyPI.

```sh
python -m venv .venv
# Activate this environment (source .venv/bin/activate, or the platform equivalent).
python -m pip install .
agent-effect-check --version
agent-effect-check demo
agent-effect-check demo --negative-control  # deliberately fails with exit 1
```

Windows PowerShell (isolated local wheel install, no runtime dependencies):

```powershell
python -m pip wheel --no-deps . -w "$env:TEMP\effects-wheel"
python -m venv .venv
$wheel = (Get-ChildItem "$env:TEMP\effects-wheel" -Filter "*.whl" | Select-Object -First 1).FullName
.\.venv\Scripts\python.exe -m pip install --no-index --no-deps $wheel
.\.venv\Scripts\agent-effect-check.exe --version
.\.venv\Scripts\agent-effect-check.exe demo                    # exit 0
.\.venv\Scripts\agent-effect-check.exe demo --negative-control # deliberately fails with exit 1
```

Use `from agent_effects import Case, Step, run_contract` to write checks
for your own trusted, disposable local adapter. The CLI demonstration is
synthetic. The [complete separate consumer](examples/receipt-consumer/README.md)
uses a different SQLite shipment service and the installed wheel, detects a
duplicate effect despite an identical response, and passes after the fix.
[API reference](reliability-lab/EFFECT_CONTRACT.md) ·
[Version notes](RELEASE_NOTES.md).

## New: durable tool-call recovery

The reliability lab now includes a real SQLite crash/recovery experiment.
A child process terminates before or after commit; retrying the same operation
identity produces exactly one local effect. See the [adapter quickstart and
recorded evidence](reliability-lab/DURABLE_RECOVERY.md). [Download the interactive recovery report](reliability-lab/durable-recovery.html). No API keys or packages
are required.

```sh
cd reliability-lab
python durable_tool.py demo
```

## Try it in under a minute

Requires Python 3.11+. No packages, API keys, accounts, GPU or paid services.

```sh
git clone https://github.com/tashudev/ai-engineering-toolkit.git
cd ai-engineering-toolkit/reliability-lab
python quickcheck.py
```

The first check runs the real lost-acknowledgment fixture and compares the
expected and committed state. One verified output (excerpt):

```text
PASS lost_ack
  ok Handler attempts: expected=2; observed=2
  ok Committed effects: expected=1; observed=1
1/1 scenarios passed
```

Use the same command to explore the fault relevant to your own agent:

| If your agent needs to handle… | Try this offline example |
| --- | --- |
| A tool succeeded but its reply never returned | `python quickcheck.py --scenario lost_ack` |
| A state-changing action cannot safely be retried | `python quickcheck.py --scenario unsafe_lost_ack` |
| An action ID is reused with different arguments | `python quickcheck.py --scenario conflict` |
| A tool stalls and must not retry indefinitely | `python quickcheck.py --scenario tool_timeout` |

`--list` lists all scenario names. Repeat `--scenario` to select more than one,
or run `python quickcheck.py --all --json` for machine-readable expected vs
observed evidence. The CLI exits nonzero if an invariant fails, and its
success means the **synthetic invariant held**, not that an external service
or model is reliable. Use these fixtures as reference regression patterns;
they do not automatically test your own deployment.

### Inspect deeper evidence

```sh
python -m unittest -v
python benchmark.py --repeat 10
python mutation_check.py --html mutation-report.html
```

Open the generated `mutation-report.html` in your browser. Each experiment
expands to show the baseline pass, mutated-run failure, and actual assertion.

- [Interactive mutation evidence](reliability-lab/mutation-report.html): download or generate locally.
- [Incident replay workbench](reliability-lab/README.md#interactive-incident-workbench): step through real synthetic fixture traces.
- [Reproduction methodology](reliability-lab/MUTATION_RESULTS.md): understand which failures the tests catch.

## Real model, reproducible failure, independent approval

An actual local Qwen2.5-1.5B pilot made **12 successful model requests**.
Both prompt variants invented a quantity of two when the request did not
specify a quantity. Format validation alone cannot determine intent.

| Six cases per prompt | Schema only | Schema + policy |
| --- | ---: | ---: |
| Valid action format | 5/6 | 6/6 |
| Correct model action/no-call | 3/6 | 4/6 |
| Correct simulated effects, schema gate alone | 5/6 | 5/6 |
| Correct effects, replay with independent fixture-supplied approval | 6/6 | 6/6 |

[Experiment and limitations](reliability-lab/LOCAL_MODEL_PILOT.md) ·
[Captured responses](reliability-lab/local-model-pilot.json) ·
[Independent approval replay](reliability-lab/authorization-replay.json)

The approval replay uses the **same outputs**, not additional model calls.
The trusted approval is supplied independently by the synthetic fixture;
this is not a claim that the model inferred intent correctly. Re-score and
regenerate both results locally, without the model. Small one-step pilot,
not a benchmark leaderboard or production guarantee.

## Bring your own local tool adapter

[Reusable effect contract](reliability-lab/EFFECT_CONTRACT.md): bind a trusted
disposable adapter and an independent state observer to your own synthetic
cases. Compare real state after each action, not just a plausible receipt.

```sh
cd reliability-lab
python contract_example.py
```

The real SQLite reference passes four cases (11 steps). A deliberately faulty
adapter returns the original receipt while committing an additional operation;
the independent state check detects both failing replay steps.
[Reference report](reliability-lab/contract-reference.json) ·
[Negative-control report](reliability-lab/contract-negative.json).
This is a reusable local test pattern, not production certification, remote
MCP conformance, or an external-model benchmark.

## Research direction

[Evaluation protocol](reliability-lab/EVALUATION_PROTOCOL.md)

Next: extend the small local model-action pilot to multistep failure
recovery under controlled fault schedules, with a versioned dataset, cost and request
limits, redacted records, and reproducible evidence. Hosted provider integration and production-scale measurements remain planned.

## Proposed maintenance funding

A [public funding plan](funding.json) describes a proposed 12-week, part-time
maintenance pilot: versioned synthetic evaluation cases, two local or authorised
free model adapters, bounded and redacted comparisons, and a reproducible open
release. The FOSS United application is submitted and pending review; no award
has been made. The proposed work and budget are not completed results or a
production-ready guarantee. Community feedback on reproducible failure cases
is welcome via [issue #9](https://github.com/tashudev/ai-engineering-toolkit/issues/9).

## Model selection and engineering resources

The wider toolkit remains available for choosing models and architectures:

- [Project brief](PROJECT_BRIEF.md) and [feature discovery](FEATURE_DISCOVERY.md)
- [Model decisions](MODEL_DECISION.md) and [coding assistant workflow](AGENTS.md)
- [Runnable Python recipes](recipes/) and the [engineering handbook](HANDBOOK.md)
- [Interview learning notebooks](https://github.com/tashudev/ai-engineering-interview-notes) (separate repository)

### Start a new AI project in 60 seconds

Use the [guided quickstart](HANDBOOK.md#start-a-new-ai-project-in-60-seconds) to
pick a small baseline and test it before building a larger project.

### Hugging Face engineering library map

See the [full library catalog](HANDBOOK.md#hugging-face-engineering-library-map)
for official references and task recipes.

## Security and citation

- [Threat model and responsible reporting](SECURITY.md): this is an offline educational lab, not a production security boundary.
- [Cite the project](CITATION.cff) in reproducible engineering experiments.
- [Boundary regression evidence](reliability-lab/BOUNDARY_RESULTS.md) explains why assigning one idempotency key to changing arguments is unsafe.

## Contribute

Have a concrete failure case or a missing invariant? Open a reproducible
scenario with synthetic inputs using the repository's issue template, or submit
a focused regression test. [Contributor guide and concrete starter tasks](CONTRIBUTING.md#starter-contributions).

[MIT License](LICENSE) applies to original current project materials. Linked
resources and dependencies retain their own terms: [third-party notices](THIRD_PARTY_NOTICES.md).
