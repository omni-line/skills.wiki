# omniline-connect

Points a project's package managers and CI at an [Omni Line](https://omniline.app) registry, with the access token kept out of the repository. Source: [`skills/omniline-connect`](https://github.com/omni-line/skills/tree/main/skills/omniline-connect).

## When it triggers

The user has an Omni Line instance (a URL like `https://registry.example.com/<org>/<registry>/`, or an `omni_` token) and wants npm, Yarn, pnpm, pip, Poetry, Composer, Docker, Go, Cargo, Maven, RubyGems/Bundler, or Conan to install or publish through it; moves a project or CI pipeline from the public registries to Omni Line; or gets 401/403 errors from a package manager talking to Omni Line.

## Rules

1. **The token never goes into a committed file.** Committed config holds the URL. The token goes in user-level config, an ignored file, or a CI secret named `OMNI_LINE_TOKEN`, and the agent never echoes it.
2. **Ask for what cannot be read.** Base URL, org slug, registry slug per ecosystem, and whether the user publishes. The user creates the personal access token in the UI and enters it themselves.
3. **Show the diff before editing** committed config. No commit or push unless asked.

## Steps

1. **Inventory** the package managers, current registry settings, and CI files. A virtual registry is preferred when one exists: one URL serves internal and proxied public packages, so nothing falls back to the public registry.
2. **Configure each ecosystem** from [`references/clients.md`](https://github.com/omni-line/skills/blob/main/skills/omniline-connect/references/clients.md): project config, token setup, publish command, CI snippet.
3. **Handle existing lockfiles**, which keep the URL each package came from: `replace-registry-host=always` for npm, a version-preserving URL rewrite for Composer, regeneration for the rest. Every environment that installs needs the token before the new lockfile is merged.
4. **Verify** one package resolves from the Omni Line host, then run `omni-audit --agent --only shadow_registry,registry_config --expected-host <omni-line-host> .`.

The commands follow the public docs: [omniline.app/llms.txt](https://omniline.app/llms.txt), with one page per ecosystem under `https://omniline.app/docs/registries/<ecosystem>.md`.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| 401 | Missing or wrong token for that host, or a config key that does not match the URL exactly |
| 403 | No access to that registry, publishing without "Allow publishing", or a version blocked by policy |
| 404 on install | Wrong org or registry slug |
| Packages still come from the public registry | Lockfile URLs, or an extra index or repository left in config |

## Tests

Two cases in [`evals/`](https://github.com/omni-line/skills/tree/main/skills/omniline-connect/evals): switching npm, pip, and CI with an existing lockfile, and pointing a Laravel app at a Composer registry without bumping versions. Results are on [[Benchmarks]].
