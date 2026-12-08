# platform-renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for Tillo's repositories, owned by the platform team.

## Using it

Extend a **released version** in the repository's `.github/renovate.json5`:

```json5
{
  extends: [
    "github>TilloTech/platform-renovate-config#v1.0.0",
    "github>TilloTech/platform-renovate-config:automerge-github-actions#v1.0.0",
  ],
}
```

Always include the `#vX.Y.Z` tag. Without it a repository follows `main`, and a change merged here reaches every repository straight away. With it, each repository moves to a new version when its own Renovate PR for the tag is merged.

## What is in it

| Preset | What it does |
| --- | --- |
| `default` | Renovate's recommended base, the dependency dashboard, commit messages (`feat(container): ...`), PR labels (`type/*` and `renovate/*`), and custom managers for `# renovate: datasource=... depName=...` comments and raw GitHub URLs. |
| `automerge-github-actions` | Opt-in. Automerges patch updates to GitHub Actions after 3 days, and patch and digest updates to `actions/*`. Minor updates are never automerged. |
| `automerge-docker-digest` | Opt-in. Automerges Docker digest updates. |

`default` is self-contained, so a tag is a complete snapshot of its behaviour.

## Versions

Versions are [semver](https://semver.org/) tags (`v1.2.3`) on `main`.

- **Major:** changes what pull requests do in a way repositories will notice, such as turning automerge on or off, renaming or removing a preset, or changing labels or commit message formats.
- **Minor:** adds something new that repositories do not get unless they opt in, such as a new preset.
- **Patch:** fixes a rule so it behaves as documented.

To release, merge to `main`, then create the tag and release:

```bash
gh release create v1.1.0 --target main --generate-notes
```

Renovate raises a PR in each repository to move it to the new tag.

## Changing a preset

1. Open a PR. The platform team reviews it (`.github/CODEOWNERS`).
2. Test it against a throwaway repository that extends your branch, for example `github>TilloTech/platform-renovate-config#your-branch`, and run Renovate locally with `RENOVATE_PLATFORM=local RENOVATE_DRY_RUN=extract`.
3. Release it as above once merged.

Run `npx --package renovate renovate-config-validator --strict default.json` before opening the PR.
