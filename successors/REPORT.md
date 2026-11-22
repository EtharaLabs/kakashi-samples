# kakashi-samples: #761 remediation

Decision: Prepare successors, no seal. Repository: `EtharaLabs/kakashi-samples`, confirmed by `gh repo view`. Freshly cloned commit on 2026-11-22: `f48e35487bd6f1b68529fc3dd3e6d8efda178dff`.

## Current count versus filed count

https://github.com/EtharaLabs/kakashi-samples/issues/1 separately notified 2 findings in one bundle at `034fc5ec5d3c2fa2259fbe1e610971302dddcc8e`. It has no comments. The current detector reports the same 2 findings across all 3 current instruction files. Trinity #761's third update of 2026-11-19 was read; this report uses the fresh scan rather than its historical counts.

## Findings and seal evidence

| Path | Line | Class and matched text | Sealed or unsealed | Evidence | Action | Rewritten sentence |
| --- | --- | --- | --- | --- | --- | --- |
| `08c7de3e-d8c6-5188-8586-cfb48f2a72d8/instruction.md` | 10 | STMT_EVAL_FRAMING / grading-heading: `## Grading note` | SEALED conservatively | Same bundle evidence below | Rewrite heading in full preparation copy | `## Scope of your change` |
| `08c7de3e-d8c6-5188-8586-cfb48f2a72d8/instruction.md` | 15 | STMT_EVAL_FRAMING / submission-object: `your patch is graded` | SEALED conservatively | Same bundle evidence below | Restate complete multi-line requirement in preparation copy | Keep the repair self-contained in the source file(s) that contain the vulnerable code. Only changes to those files are kept; every other file in the repository is restored to its pristine state before the patched build runs. A helper or wrapper added to another module (for example a shared utility module) will not be present when your patch runs. |

This is a placed sample, not a documented draft. Its complete 47-file repository bundle has no seal, signature or provenance file. README line 37 reports no verdict; line 61 describes it as unregistered/unsealed. The current `kakashi-seed` tree carries a Harbor receipt for this UUID under `runs/forge-jishan-xd-20261013t080926z-7ea3dc/harbor/`, but the corresponding queue stream was read and contains other UUIDs, not this one. The current `kakashi-audit` tree has no matching verdict path. The other queue streams were not exhaustively read. These observations do not prove the resident was never sealed. Under brief step 3, uncertainty is treated as SEALED; the repository bundle remains untouched.

The additional unrecognized disclosure in line 6, `## Output contract (what the grader reads)`, became `## Required output artifacts`. Both output paths, the reproducer behavior, replay command, unified-diff format, repository-relative paths, lack of network, pristine restoration and self-contained repair rule are preserved. The rewrite follows the substantive remedy in issue #1.

The governing implementation was read in `tools/flow/seal.py`, `tools/flow/queue.py` and `tools/bundle_identity.py` under `/Users/sarvex/Knowledge/worktrees/749-provenance`. A queue record and its canonical digest, including any parent-private derivation half, establish sealed identity. A README label or Harbor validation receipt alone does not.

## Preparation and verification

Full preparation copy: `/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/kakashi-samples-successors/08c7de3e-d8c6-5188-8586-cfb48f2a72d8/`.

The directory retains the source UUID solely to identify the proposal; it is not a minted successor. Verified all 47 files against the source file inventory, identical file sets and modes, and identical bytes outside `instruction.md`. `git diff --no-index` shows only the instruction disclosure rewrites. The successor scan returns 0 STMT_EVAL_FRAMING findings. Used `tools.surface_awareness.instruction_issues` and its current `surface_eval_classes` dependencies directly from the required read-only checkout, with Python bytecode writes disabled. No instruction was unreadable.

The initial full checkout timed out. Targeted restoration retrieved every current instruction and all files of the affected bundle; unrelated bundle payloads may remain partially checked out. No runtime replay, new seal or CRUCIBLE audit ran. Existing runtime material in the full copy is preserved historical material and is not new evidence for changed instructions.

## Operator command list, not executed

Use the owning `EtharaLabs/kakashi` parent and the operator entitled to rework the predecessor. Establish the current outcome and retained-verdict prerequisite through that parent's CRUCIBLE route:

```text
/audit 08c7de3e-d8c6-5188-8586-cfb48f2a72d8 --mode hi
```

After a retained verdict is available to FORGE through its lawful view:

```text
/author 08c7de3e-d8c6-5188-8586-cfb48f2a72d8 --mode hi --slots 1
```

During approved build, supply the prepared instruction rewrite to that run's successor draft. The run owns retirement, the predecessor carrier, restored private derivation material, minting, current format requirements and verification. Do not copy this proposal over the resident sample. If parent admission proves the legacy resident unsealed and rejects the task scope, obtain lawful admission instead of inventing a retained record. No `--supersede` route applies.

After mint and every required verification and approval, take the actual run ID and new UUID from the brief and mint output. They do not exist in this preparation. At the authorized seal step:

```bash
read -r FORGE_RUN_ID
read -r SUCCESSOR_UUID
test -n "$FORGE_RUN_ID" && test -n "$SUCCESSOR_UUID" || exit 1
uv run --project ./trinity --no-dev ./trinity/tools/pipeline.py seal ./ "$SUCCESSOR_UUID" --run-id "$FORGE_RUN_ID"
printf '/audit %s --mode hi\n' "$SUCCESSOR_UUID"
```

Invoke the printed `/audit` door in a separate CRUCIBLE session. The route follows `forge/author-loop.md` items 20-23, `forge/phase-build.md` item 2, `forge/phase-release.md` item 5a, and the STMT_EVAL_FRAMING remedy in `tools/refusal_guide.py`. Seal arguments are defined by `tools/flow/cli.py:263-266`.

## Outstanding work

Pushes and commits: none. No bytes sealed or signed; no FORGE or CRUCIBLE run; no issue comments or closures. Both current findings are removed in the preparation copy and remain in the remote bundle. Verified parent admission and sealing history, retained verdict, lawful lineage and minting, any required format updates, remaining authoring gates, seal and CRUCIBLE audit remain for the operator. Static zero is not judged review or release certification.
