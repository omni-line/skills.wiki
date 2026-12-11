# Skills in other repositories

Two skills in the `omni-line` marketplace live next to the tool they install, so a release and its skill change in the same pull request. The marketplace fetches them from there; `npx skills add` needs their own repository.

## omni-audit

Installs a pinned, checksum-verified [omni-audit](https://github.com/omni-line/omni-audit) release, runs a first dependency audit with flags inferred from the repository, and proposes a CI step (GitHub Actions or GitLab CI). It also covers the `check` command before adding a package.

* Source: [`omni-line/omni-audit/skills/omni-audit`](https://github.com/omni-line/omni-audit/tree/main/skills/omni-audit)
* Install: `claude plugin install omni-audit@omni-line`, or `npx skills add omni-line/omni-audit`
* Tool docs: [omni-audit wiki](https://github.com/omni-line/omni-audit/wiki)

Use it on its own for audits and CI. [[safe-package-add]] and [[registry-config-hardening]] point at its install steps when omni-audit is missing.

## omniline

Installs, upgrades, licenses, or troubleshoots a self-hosted [Omni Line](https://omniline.app) instance with Docker Compose and the public `install.sh`. It detects an existing install before acting and never reinstalls over data.

* Source: [`omni-line/releases/skills/omniline`](https://github.com/omni-line/releases/tree/main/skills/omniline)
* Install: `claude plugin install omniline@omni-line`, or `npx skills add omni-line/releases`

Once an instance is running, [[omniline-connect]] points projects at it.
