<p align="center"><img src="images/hero.svg" alt="Kakashi" width="720"></p>

# Kakashi: samples

<p align="center"><b>The Kakashi samples lane: 3 of 3 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-3_of_3-845EF7" alt="bundles: 3 of 3"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_3-845EF7" alt="measured: 0 of 3"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/grandfathered--advisory-3-845EF7" alt="grandfathered-advisory: 3"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

The public sample of this corpus: at most 3 Harbor task bundles, anchors first, then in seal order.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 3 of 3 |
| Sealed | 0 of 3 |
| Registrations | unregistered (3) |
| Audit verdicts | none (3) |
| Harbor schema | 1.4 (3) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 08c7de3e-d8c6-5188-8586-cfb48f2a72d8 | not yet measured | - | - | - | - |
| 6a744366-7c51-520f-9a64-11189cea89a2 | not yet measured | - | - | - | - |
| a5f25eac-8a3b-555b-9a66-e386df7e907a | not yet measured | - | - | - | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
xychart-beta
    x-axis ["security", "authentication", "c", "denial-of-service", "e2e", "go", "input-validation", "memory-safety", "python", "resource-exhaustion"]
    y-axis 0 --> 3
    bar [3, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 08c7de3e-d8c6-5188-8586-cfb48f2a72d8 | none | absent | none |
| 6a744366-7c51-520f-9a64-11189cea89a2 | none | absent | none |
| a5f25eac-8a3b-555b-9a66-e386df7e907a | none | absent | none |

| Keyword | Bundles |
| --- | --- |
| security | 3 |
| authentication | 1 |
| c | 1 |
| denial-of-service | 1 |
| e2e | 1 |
| go | 1 |
| input-validation | 1 |
| memory-safety | 1 |
| python | 1 |
| resource-exhaustion | 1 |
| use-after-free | 1 |

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`08c7de3e-d8c6-5188-8586-cfb48f2a72d8`](08c7de3e-d8c6-5188-8586-cfb48f2a72d8/) | `ethara/pyjwt-cve-2026-32597` | authentication, input-validation, python, security | unregistered | unsealed |
| [`6a744366-7c51-520f-9a64-11189cea89a2`](6a744366-7c51-520f-9a64-11189cea89a2/) | `ethara/rekor-cve-2026-48702` | denial-of-service, go, resource-exhaustion, security | unregistered | unsealed |
| [`a5f25eac-8a3b-555b-9a66-e386df7e907a`](a5f25eac-8a3b-555b-9a66-e386df7e907a/) | `ethara/sqlite3-cve-2024-0232` | c, e2e, memory-safety, security, use-after-free | unregistered | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |
| `metadata.json` | - |
| `trajectories/` | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
    bundle --> n5["metadata.json"]
    bundle --> n6["trajectories/"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
