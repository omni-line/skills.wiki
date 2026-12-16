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
| `block`, `typosquat` | With a high-confidence `rename` (the name does not exist on the registry), follows Unclaimed names below; otherwise shows both names and asks which one was meant. A name that exists may be a different real package (`authx` is not `authy`). If the name is also malware, refuses it and asks only about the suggestion |
| `block`, `unclaimed` | Works out where the project would install the name from first (below) |
| `block`, `malicious`, `critical` | Refuses, and treats an existing install as an incident |
| `block`, `malicious`, `high` | Picks an exact version outside `affected_versions`, checks it again with `name@version`, and pins it only on `allow` |
| `unknown` | Retries once, then reports that the name was not verified |

4. **Installs with the package manager** so the lockfile records the exact version. It never writes a mutable tag such as `latest` or `*` by hand.
5. **Scans what got locked:** `omni-audit --agent --only malicious .`. This catches malicious versions pulled in transitively or locked before the task started. A `critical` result is an incident: rotate secrets on every machine that installed it, pin a clean version, and regenerate the lockfile with the package manager, never by hand.
6. **Reports** the names checked, any correction or pin, and the scan result. It cites only advisory ids and versions from omni-audit or a page it opened.

## Unclaimed names

An unclaimed name is a problem only if the package manager could fetch it from the public registry. The agent asks two questions, in order. Together they put every name in exactly one case.

**1. Does the project use a private or secondary source?** The agent looks in:

* the manifest, the configuration files beside it, and those in every parent folder up to the repository root;
* the package manager's own answer (`npm config get registry`, `pip config list`), which includes user-level files and environment variables;
* index and registry flags in Dockerfiles, CI workflows and install scripts;
* the hosts in the lockfile.

A public mirror of the registry does not count. A source that holds single packages, such as a git dependency or a Composer `vcs` repository, counts only for the names it holds. If there is no private source, the case is **no private registry in sight**.

**2. Can the public registry supply this name?** Only configuration committed with the project counts, read the way the project's package manager reads it.

| What the configuration does | Example | Case |
| --- | --- | --- |
| Pins the package or its scope to the private source | A scope mapped to a private registry (`@scope:registry=`, Yarn `npmScopes`), a uv `[tool.uv.sources]` entry, Cargo `registry =`, a Bundler `source` block | Routed only to a private registry |
| Makes the private source the default or the only one | A private `registry=`, a single private pip `--index-url`, Composer with Packagist disabled | The agent looks the name up there first. Found: routed. Not found: it adds nothing, says the name is on neither registry, and asks. Lookup not possible: it holds until the user confirms |
| Puts the private source first, with the public registry still behind it | A uv index ahead of PyPI, a Composer repository with Packagist enabled | The agent looks the name up there first. Found: routed. Otherwise: reachable |
| Anything else, or it cannot be told | `--extra-index-url`; an unscoped npm name beside a mapped scope; a scope mapped to the public registry; a mapping only in `.npmrc` under Yarn 2 or later; a setting that exists only on this machine | Reachable from the public registry |

What the agent does in each case:

| Case | The agent |
| --- | --- |
| Routed only to a private registry | Adds it, and recommends claiming the name or scope publicly. If omni-audit also suggests another name, asks which one was meant first |
| Reachable from the public registry | Holds the change, explains the risk, offers the fix for that package manager. If omni-audit also suggests another name, asks which one was meant in the same question. Never renames on its own |
| No private registry in sight | Checks the suggested name, applies a high-confidence rename and says so (`reqeusts` → `requests`); otherwise treats the name as probably wrong and asks |

A private or secondary source in play means the name may be an internal package that sits one edit from a popular one, so the agent never renames it on its own there. A name the agent came up with itself is never treated as an internal package. omni-audit offers a `rename` only for a name with an `unclaimed` finding, from **v0.15.1**.

The facts for each package manager are in [`references/routing.md`](https://github.com/omni-line/skills/blob/main/skills/safe-package-add/references/routing.md): where the settings live, what pins a name, how to look a name up, and the fix to offer. It covers npm, pnpm, Yarn, pip, uv, Poetry, Pipenv, Composer, Cargo and Bundler. For Maven, Go, Conan and Docker the agent holds and asks.

## Versions

`check` accepts an exact version from omni-audit **0.14.0**: `chalk@5.6.2`, `requests==2.32.3`, `vendor/name:1.2.3`, `group:artifact:1.2.3`. With an older omni-audit, the skill falls back to reading the affected versions from the OSV advisory. Never pass a range such as `chalk@^5`.

## Rules it keeps

* No `--allow`, `--ignore`, or `--fail-on none` to make a name pass.
* No hand-edited lockfiles.
* No advisory ids or versions from memory.

## Tests

Fourteen cases in [`evals/`](https://github.com/omni-line/skills/tree/main/skills/safe-package-add/evals): typosquats that need a question, a plain typo that gets renamed, a hijacked package, a malicious version already locked, an internal scope mapped in `.npmrc`, an internal name behind `--extra-index-url`, and a hallucinated PyPI name. Seven more cover where an unclaimed name would come from: a lookalike behind an extra index or a private npm default, a scope mapped to public npm, an `.npmrc` mapping that Yarn Berry ignores, a mapping at the workspace root, a Poetry supplemental source, and a Bundler private source block. Results are on [[Benchmarks]].
