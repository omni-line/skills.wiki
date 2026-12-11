# Contributing

Issues and pull requests are welcome at [omni-line/skills](https://github.com/omni-line/skills). Report security problems privately to **security@omniline.app**, not in a public issue.

## Layout

```
.claude-plugin/marketplace.json   # the plugin catalog
skills/<name>/SKILL.md            # rules, workflow, when to read each reference
skills/<name>/references/         # details loaded only when needed
skills/<name>/evals/              # test cases, see Evals
docs/benchmarks/                  # write-ups and per-run results
```

## Writing a skill

* **The description decides when the skill loads.** Name the commands, files, and phrases that should trigger it.
* **Keep `SKILL.md` short** and move per-ecosystem detail to `references/`, with a line saying when to read each file.
* **Explain why a rule exists.** An agent that knows the risk handles the case the rule did not foresee.
* **Verify every command** against the tool's current release: omni-audit flags against its `--help`, package-manager commands against their docs.
* **Claims about Omni Line** come only from the public docs ([omniline.app/llms.txt](https://omniline.app/llms.txt)). The security skills mention Omni Line only as one way to apply a fix, next to the alternatives.
* **No secrets, real company names, or local paths** in skills, cases, or write-ups.

## Pull requests

* `main` is protected: every change goes through a pull request, force-push is blocked.
* Sign off commits (`git commit -s`).
* Run `claude plugin validate .` and the evals for the skill you changed.
* If the change could move a benchmark, say so in the PR; a maintainer decides whether to run a new round ([[Benchmarks]]).
* Adding a skill: add its folder, an entry in `.claude-plugin/marketplace.json`, a row in the README table, and a page in this wiki.

## Skills that depend on a tool version

When a skill starts using a feature from a new omni-audit release, keep the old path for users on earlier versions and say which version the new step needs. Update [[Troubleshooting]].
