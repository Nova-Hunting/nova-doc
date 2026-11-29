# NOVA documentation

Source for the [NOVA](https://github.com/Nova-Hunting/nova-framework) documentation site, published at **[docs.novahunting.ai](https://docs.novahunting.ai)**.

NOVA is an open-source prompt pattern matching engine for detecting and hunting prompts.

## Preview locally

```bash
pip install mkdocs mkdocs-material
mkdocs serve
```

Then open http://localhost:8000. The page reloads when you save a file.

## Build

```bash
mkdocs build --strict
```

The site is written to `site/`. `--strict` fails the build on a broken link or anchor.

## Layout

| Path | Content |
|---|---|
| `docs/index.md` | Home page |
| `docs/quickstarts/` | Quickstart, installation and the command-line guide |
| `docs/home/` | Rule guide and "Why NOVA" |
| `docs/rules/` | Typed questions, rule cookbook and syntax reference |
| `docs/SDK.md`, `docs/reference/sdk.md` | Python SDK guide and reference |
| `docs/usecases/` | Hunting in exported logs and provider guides |
| `docs/reference/` | Providers, configuration, troubleshooting and upgrade notes |
| `mkdocs.yml` | Site configuration and navigation |

## Writing conventions

- Fence NOVA rules as `yara` for syntax highlighting.
- Show real command output, trimmed where it is long.
- When behaviour changes in a release, update `docs/reference/upgrading.md`.
- Do not create two paths that differ only by letter case, such as `SDK.md` and `sdk/`. The site is hosted on a case-sensitive server.

## Links

- [NOVA framework](https://github.com/Nova-Hunting/nova-framework)
- [nova-rules](https://github.com/Nova-Hunting/nova-rules)

## License

[MIT](LICENSE)
