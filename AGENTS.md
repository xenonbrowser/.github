# Agent instructions

Before editing, read and apply the [shared working agreement](https://github.com/MaudeCode/.github/blob/main/REPOSITORIES.md#working-agreement). This file adds only what is local to this repository.

Use Kanvil project `XGH`. Apply each affected scope as a native scope and a label.

- `profile` covers `profile/` (the organization page GitHub shows at github.com/xenonbrowser and its artwork) and the default community files at the root, such as `SECURITY.md`.
- `tooling` covers repository setup, CI, checks and contributor documentation.

Files at the root of this repository are defaults for every Xenon repository that lacks its own copy. Product wording, links and claims on the profile page must match what the product repositories and xenonbrowser.com say today. Artwork comes from the shipped app icon and website assets in `xenonbrowser/browser`; render a PNG instead of relying on fonts inside an SVG, because GitHub shows SVG images without web fonts.

Run `pnpm install --frozen-lockfile` and `pnpm check`. Enable the local hook with `git config core.hooksPath .githooks`. See [validation](docs/testing.md).
