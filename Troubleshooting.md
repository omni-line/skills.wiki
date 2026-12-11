# Troubleshooting

## omni-audit is missing

The security skills ask before installing a pinned, checksum-verified release. If you decline, the agent says the name or configuration was not checked; a manual look-up is not equivalent. To install it yourself, see the [omni-audit Installing page](https://github.com/omni-line/omni-audit/wiki/Installing).

## omni-audit is too old

| Step | Needs omni-audit |
| --- | --- |
| `check name@version`, and `affected_versions` in findings ([[safe-package-add]]) | 0.14.0 |

With an older release, `check chalk@5.6.2` is a usage error. Upgrade omni-audit; the skill falls back to the OSV advisory until you do.

## The skill does not trigger

Skills load when the request matches their description. Name the action ("add chalk to the dependencies", "check our .npmrc before we open-source this") rather than asking a general question, or name the skill. In Claude Code, `/plugin` shows whether the plugin is installed and enabled.

## The skill seems out of date

Plugins do not update on their own. See [[Installing and updating]]: `claude plugin marketplace update omni-line`, then `claude plugin update <skill>@omni-line`.

## A finding looks wrong

Report it against the tool, with the omni-audit version and a minimal file, at [omni-line/omni-audit issues](https://github.com/omni-line/omni-audit/issues). Report the skill's behaviour (what the agent did with the finding) at [omni-line/skills issues](https://github.com/omni-line/skills/issues). Leave out tokens and internal names.
