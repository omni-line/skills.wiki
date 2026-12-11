# Installing and updating

## Claude Code, as a plugin marketplace

```bash
claude plugin marketplace add omni-line/skills
claude plugin install safe-package-add@omni-line
claude plugin install registry-config-hardening@omni-line
claude plugin install omniline-connect@omni-line
claude plugin install omni-audit@omni-line
claude plugin install omniline@omni-line
```

Install only the ones you need. `omni-audit` and `omniline` are listed in this marketplace but fetched from their own repositories ([[Skills in other repositories]]).

## Any agent, with the `skills` CLI

```bash
npx skills add omni-line/skills          # safe-package-add, registry-config-hardening, omniline-connect
npx skills add omni-line/omni-audit      # omni-audit
npx skills add omni-line/releases        # omniline
```

See [vercel-labs/skills](https://github.com/vercel-labs/skills) for the agents it supports and where it puts the files.

## By hand

Copy a skill folder (for example `skills/safe-package-add/`) into your agent's skills directory. For Claude Code that is `.claude/skills/<name>/` in a project, or `~/.claude/skills/<name>/` for every project. Copy the whole folder: `SKILL.md` points at files in `references/`.

## Updating

The plugins carry no version number. An update is the latest commit on `main`, and no tags or releases are needed. Updates do not arrive on their own.

| Installed with | To update |
| --- | --- |
| Claude Code marketplace | `claude plugin marketplace update omni-line`, then `claude plugin update <skill>@omni-line` for each installed skill |
| Claude Code, automatically | Turn on auto-update for `omni-line` under **Marketplaces** in `/plugin`. It is off by default for third-party marketplaces |
| `skills` CLI | Run the same `npx skills add` command again |
| A copied folder | Copy it again |

To stay on a fixed revision instead, add the marketplace with a ref: `claude plugin marketplace add omni-line/skills#<ref>`.

## Getting omni-audit

`safe-package-add` and `registry-config-hardening` run [omni-audit](https://github.com/omni-line/omni-audit). If it is missing, the skill tells the agent to install a pinned, checksum-verified release and to ask before installing a binary. You can install it yourself first; see the [omni-audit Installing page](https://github.com/omni-line/omni-audit/wiki/Installing).

Keep omni-audit current. The skills follow its latest release, and some steps need a minimum version; [[Troubleshooting]] lists them.
