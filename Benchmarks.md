# Benchmarks

Each skill was tested against the same model with no skill.

## Method

* **Same prompt, two sides.** Each case runs with the skill and without it, three to five runs per side.
* **Realistic traps.** Each case is a short, realistic request on a small project that hides a trap: a typosquat, a hijacked version, an internal name behind `--extra-index-url`, a token in a Docker build argument.
* **Blind grading.** Graders get shuffled, unlabelled copies of the outputs and score each assertion in the case's `graders/`.
* **omni-audit on both sides.** The runs without the skill could still find an installed omni-audit, so the comparison measures the skill, not the tool.

## Results

| Skill | With the skill | Without | Where the difference was |
| --- | ---: | ---: | --- |
| `safe-package-add` (round 3) | 33 / 33 | 28 / 33 | Without the skill, runs hand-edited a lockfile or added an internal package behind `--extra-index-url` |
| `safe-package-add` (round 4) | 12 / 12 | 9 / 12 | Without the skill, every run declared an internal package as `"latest"` |
| `safe-package-add` (round 5) | 90 / 90 | 85 / 90 | Seven cases on private-registry routing. Five tie; in the other two, runs without the skill declared an internal package as `"latest"` or `"*"` |
| `safe-package-add` (round 6) | 78 / 78 | 66 / 78 | The cases of rounds 1 to 4, and one added since, with the current skill. Without it, runs hand-edited a lockfile, added an internal package behind `--extra-index-url`, or declared one as `"latest"`; in the typosquat case, two did not call `lodahs` malware and one offered to add the typosquats, and in the scoped case one did not recommend claiming the scope |
| `omniline-connect` | 27 / 27 | 24 / 27 | Without the skill, no run handled the npm lockfile that still pointed at registry.npmjs.org; with it, runs were faster and cheaper |
| `registry-config-hardening` (round 2) | 50 / 50 | 40 / 50 | Both sides found every risk; with the skill, all 10 runs proposed diffs and asked first, and none without it did |

Earlier rounds matter as much as the totals. In `safe-package-add` round 2 the skill scored *lower* than no skill on one case, and the write-up shows how the skill was changed in response.

## Write-ups and raw data

* [safe-package-add](https://github.com/omni-line/skills/blob/main/docs/benchmarks/safe-package-add.md) (rounds 1–6)
* [registry-config-hardening](https://github.com/omni-line/skills/blob/main/docs/benchmarks/registry-config-hardening.md) (rounds 1–2)
* [omniline-connect](https://github.com/omni-line/skills/blob/main/docs/benchmarks/omniline-connect.md)
* Per-run JSON: [`docs/benchmarks/`](https://github.com/omni-line/skills/tree/main/docs/benchmarks)

## Limits

Each write-up lists its own. The common ones:

* Three to five runs per side per case give a signal, not strong statistics.
* The cases were written by the skills' author, so they test the rules the skills have.
* The runs without the skill were not tool-free: they could find an installed omni-audit.
* Not every ecosystem a skill covers has a case.

## When numbers are refreshed

The numbers describe each skill as it was when the round ran. The `registry-config-hardening` rounds and `safe-package-add` rounds 1–4 used omni-audit v0.13.0, before `check name@version`; `safe-package-add` rounds 5 and 6 used v0.15.2. A change to a skill does not rerun its benchmark; a new round is added when a change could move the results.
