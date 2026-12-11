# Network and privacy

## What leaves the machine

| Step | Sent | To |
| --- | --- | --- |
| Name check (`omni-audit check`, default scan) | Package **names** | The public registry of each ecosystem |
| Typosquat, malicious-package, registry-config, lockfile checks | Nothing | Offline, against data embedded in the omni-audit binary |
| Installing omni-audit | A download request | GitHub releases |
| `omniline-connect` | Package requests, with your token | Your Omni Line instance |

No skill sends your code, manifests, lockfiles, or tokens to Omni Line or to any third party. What your agent already sends to its model provider is unchanged. To run the omni-audit checks with no network at all, use `--only malicious,typosquat,registry_config`.

## Secrets

* `registry-config-hardening` never prints, copies, or moves a secret value. It refers to tokens by file and line, and its fix for a committed token is to rotate it.
* `omniline-connect` keeps the token out of committed files and out of the commands it shows.
* omni-audit never copies a secret into a finding, and redacts credentials in URLs.

## Approval

The skills that change configuration show a diff and wait for a yes. `safe-package-add` asks before installing omni-audit. None of them commits or pushes unless asked.
