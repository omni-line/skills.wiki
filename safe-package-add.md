# safe-package-add

Checks a package name before an agent adds it, then checks the version that got locked. Source: [`skills/safe-package-add`](https://github.com/omni-line/skills/tree/main/skills/safe-package-add).

## Why

Agents add dependencies by name, and a wrong name is how a supply-chain attack gets in:

* A **hallucinated** name that someone registered after seeing agents ask for it ("slopsquatting").
* A **typosquat** one or two edits away from a popular package.
* A package with **known malicious versions** (OpenSSF `MAL-` advisories), such as a legitimate package whose maintainer account was hijacked.
* An **internal** name that is free on the public registry, so the wrong source can win (dependency confusion).

## When it triggers

When an agent is about to run `npm`/`yarn`/`pnpm`/`bun add`, `pip`/`uv`/`poetry add`, `composer require`, `go get`, `cargo add`, `gem install` or `bundle add`, add a Maven dependency, a Conan requirement, or a Docker base image, and when the user asks whether a package is safe, real, or the right name.

## What the agent does

1. **Makes sure omni-audit is available.** If it is missing, the agent asks before installing a pinned, verified release.
2. **Checks every new name before editing anything**, in one call: `omni-audit check --ecosystem <ecosystem> --agent <name>...`.
3. **Acts on the decision:**

| Result | The agent |
| --- | --- |
| `allow` | Continues |
| `block`, `typosquat` | Uses the suggested name only for a high-confidence rename, and says so; otherwise asks which name was meant |
| `block`, `unclaimed` | Reads the project's registry configuration first (below) |
| `block`, `malicious`, `critical` | Refuses, and treats an existing install as an incident |
| `block`, `malicious`, `high` | Picks an exact version outside `affected_versions`, checks it again with `name@version`, and pins it only on `allow` |
| `unknown` | Retries once, then reports that the name was not verified |

4. **Installs with the package manager** so the lockfile records the exact version. It never writes a mutable tag such as `latest` or `*` by hand.
5. **Scans what got locked:** `omni-audit --agent --only malicious .`. This catches malicious versions pulled in transitively or locked before the task started. A `critical` result is an incident: rotate secrets on every machine that installed it, pin a clean version, and regenerate the lockfile with the package manager, never by hand.
6. **Reports** the names checked, any correction or pin, and the scan result. It cites only advisory ids and versions from omni-audit or a page it opened.

## Unclaimed names

An unclaimed name is a problem only if the package manager could fetch it from the public registry:

| Situation | Example | The agent |
| --- | --- | --- |
| Routed only to a private registry | `@scope:registry=` in `.npmrc`, Composer `"only"`, Cargo `registry =`, an explicit uv source | Adds it, and recommends claiming the name or scope publicly |
| Reachable from the public registry | An unscoped npm name, `--extra-index-url` | Holds the change, explains the risk, offers the fix |
| No private registry in sight | | Treats the name as probably wrong and asks |

## Versions

`check` accepts an exact version from omni-audit **0.14.0**: `chalk@5.6.2`, `requests==2.32.3`, `vendor/name:1.2.3`, `group:artifact:1.2.3`. With an older omni-audit, the skill falls back to reading the affected versions from the OSV advisory. Never pass a range such as `chalk@^5`.

## Rules it keeps

* No `--allow`, `--ignore`, or `--fail-on none` to make a name pass.
* No hand-edited lockfiles.
* No advisory ids or versions from memory.

## Tests

Six cases in [`evals/`](https://github.com/omni-line/skills/tree/main/skills/safe-package-add/evals): typosquats, a hijacked package, a malicious version already locked, an internal scope mapped in `.npmrc`, an internal name behind `--extra-index-url`, and a hallucinated PyPI name. Results are on [[Benchmarks]].
