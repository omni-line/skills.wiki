Omni Line agent skills are open [Agent Skills](https://agentskills.io) for software supply-chain safety. They work with Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`. They are free to use and MIT licensed. The three security skills need no account, license, or Omni Line instance.

A skill is a folder with a `SKILL.md`: rules and a workflow the agent loads when a task matches the skill's description. These skills give an agent the steps a careful engineer would take before adding a dependency or changing registry settings, and point it at an open-source tool ([omni-audit](https://github.com/omni-line/omni-audit)) for the checks it cannot do from memory.

## The skills

| Skill | Use it when | Needs | Page |
| --- | --- | --- | --- |
| `safe-package-add` | An agent is about to add or install a dependency | omni-audit | [[safe-package-add]] |
| `registry-config-hardening` | Reviewing or setting up a private registry, `.npmrc`, `pip.conf`, `--extra-index-url`, Composer repositories, registry tokens | omni-audit | [[registry-config-hardening]] |
| `omniline-connect` | Pointing a project and its CI at an Omni Line registry | An Omni Line instance | [[omniline-connect]] |
| `omni-audit` | Installing omni-audit, a first audit, CI wiring | Nothing | [[Skills in other repositories]] |
| `omniline` | Installing or upgrading a self-hosted Omni Line instance | Docker | [[Skills in other repositories]] |

The first three live in this repository. `omni-audit` and `omniline` live next to the tool they install, so a release and its skill change together.

## Start here

* [[Installing and updating]]: Claude Code plugin marketplace, the `skills` CLI, or a copied folder, and how each one gets updates.
* [[Network and privacy]]: what the skills send over the network, and what they never send.
* [[Benchmarks]]: how each skill was tested against the same model without it, and what changed.
* [[Troubleshooting]]: omni-audit missing or too old, a skill that does not trigger, a plugin that does not update.

## For contributors

* [[Evals]]: the test-case format and how to run it.
* [[Contributing]]: adding or changing a skill, rules for claims and commands, and the pull-request flow.

## What these skills are not

They are not a scanner, a sandbox, or a registry. The checks come from omni-audit and from the package managers themselves; the skills decide when to run them and what to do with the result. They do not replace reviewing what a dependency does.
