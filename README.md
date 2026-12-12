# Xenon organization files

This repository holds the [Xenon organization page](https://github.com/xenonbrowser) and the default community files GitHub applies to every Xenon repository that has none of its own.

- [`profile/README.md`](profile/README.md) is the organization page, and `profile/banner.png` its header.
- [`SECURITY.md`](SECURITY.md) is the default security policy.

## Contributing

Use the Node version in `.node-version` and the pnpm version in `package.json`.

```sh
pnpm install --frozen-lockfile
git config core.hooksPath .githooks
pnpm check
```

See [validation](docs/testing.md) and the [working agreement](AGENTS.md).
