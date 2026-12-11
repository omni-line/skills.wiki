# registry-config-hardening

Finds and fixes package-manager settings behind dependency confusion and leaked registry tokens. Source: [`skills/registry-config-hardening`](https://github.com/omni-line/skills/tree/main/skills/registry-config-hardening).

## Why

Most dependency-confusion incidents are configuration, not code: an `--extra-index-url` that lets a public upload of an internal name win, an internal npm package with no scope mapping, a Composer repository that falls through to Packagist, a token committed in `.npmrc` or passed as a Docker build argument.

## When it triggers

Setting up or reviewing a private registry, `.npmrc`, `.yarnrc.yml`, `pip.conf`, `--extra-index-url`, Poetry or uv sources, `Pipfile`, Composer `repositories` or `auth.json`, Gemfile sources, `.cargo/config.toml`, Maven `settings.xml`, `GOPROXY` or `GOPRIVATE`, registry credentials in CI or Dockerfiles; questions about dependency confusion, a leaked npm token, or plain-HTTP registries.

## Rules

1. **Never print, copy, or move a secret value.** A committed token is rotated and read from the environment. Deleting the line does not remove it from git history.
2. **Propose, then edit.** Each change is shown as a diff with its reason, and the agent waits for a yes. Registry config changes what every developer and CI job installs.
3. **Do not break installs.** After a change, the agent resolves in dry-run or lock-only mode when the package manager has one.
4. **Find the internal registry, do not guess it.** If the repository names none, the agent asks.

## Steps

1. **Find.** `omni-audit --agent --only registry_config .` reads npm, Yarn, pip, uv, Poetry, Pipenv, Composer, Bundler, Cargo and Maven config, Dockerfiles, scripts, and CI files. Each finding has a `kind`: `extra_index`, `unsafe_index_strategy`, `non_canonical_repository`, `multiple_global_sources`, `plaintext_credential`, or `insecure_transport`. The agent then reads the files for what the tool does not cover: unscoped internal npm names, private Go modules outside `GOPRIVATE`, unqualified internal image names in `FROM`.
2. **Fix, ecosystem by ecosystem**, reading only the reference it needs: [npm](https://github.com/omni-line/skills/blob/main/skills/registry-config-hardening/references/npm.md), [Python](https://github.com/omni-line/skills/blob/main/skills/registry-config-hardening/references/python.md), [Composer](https://github.com/omni-line/skills/blob/main/skills/registry-config-hardening/references/composer.md), [RubyGems, Cargo, Maven, Go, Docker](https://github.com/omni-line/skills/blob/main/skills/registry-config-hardening/references/others.md), [credentials](https://github.com/omni-line/skills/blob/main/skills/registry-config-hardening/references/credentials.md).
3. **Verify and report.** The agent reruns the audit, and checks lockfiles with `--only shadow_registry --expected-host <internal-host>`. The report lists each finding with file and line, what changed, and what the user still does by hand: rotating tokens, adding CI secrets, claiming the npm scope or Packagist vendor, setting `GOPRIVATE` on developer machines.

## The structural fix

One index per ecosystem that serves internal and public packages, with internal names resolved only from it. Any registry proxy that mirrors the public registry can play that role: Artifactory, Nexus, Verdaccio, devpi, or Omni Line.

## Tests

Four cases in [`evals/`](https://github.com/omni-line/skills/tree/main/skills/registry-config-hardening/evals): a committed token before open-sourcing, uv picking a public version, a uv fix undone in CI and a Dockerfile, and a token baked into a public image through a build argument. Results are on [[Benchmarks]].
