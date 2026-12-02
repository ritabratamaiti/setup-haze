# Set up Haze in GitHub Actions

Keep the reliability target an agent wrote in the same CI run as the code. This composite action installs the [released checker](https://github.com/ritabratamaiti/haze-lang/releases/tag/v0.1.0), verifies its archive against that release's `SHA256SUMS`, and optionally checks your `.hz` files.

```yaml
name: Reliability models
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ritabratamaiti/setup-haze@v0.1.0
        with:
          version: v0.1.0
          files: models/*.hz
```

`uses` pins the action; `version` pins the language. Omit `files` to install only, then run `haze --json models/delivery.hz` in your own step. A rejected claim fails the check. `args` accepts additional checker flags. The default token is the workflow's read-only GitHub token. The runner needs Bash, `gh`, an archive extractor and SHA-256 tooling; hosted Linux x64, Windows x64 and macOS ARM64 are supported by the Haze v0.1.0 binary release.

This is the standalone release of the composite action originally shipped in `ritabratamaiti/haze-lang`. Existing workflows using that action still work. [Haze in CI](https://haze-lang.pages.dev/docs/ci/) · [Made with Haze](https://haze-lang.pages.dev/made-with-haze/) · [License](LICENSE.md)
