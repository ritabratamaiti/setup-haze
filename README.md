# Set up Haze in GitHub Actions

`setup-haze` is a GitHub Action for checking reliability requirements on a pull request. It installs the [Haze checker](https://github.com/ritabratamaiti/haze-lang/releases/tag/v0.1.0) on the runner and verifies the archive against the release's `SHA256SUMS`. Give it your model files and a rejected requirement fails the workflow.

## Check models on a pull request

Keep the `.hz` files alongside the code whose behavior they describe. This workflow checks every model in `models/` on pushes and pull requests:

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

`uses` selects the action release; `version` selects the checker release. To inspect results in a separate step, omit `files`, then run `haze --json models/delivery.hz`. Set `args` to pass additional checker flags.

The action downloads with the workflow's GitHub token; `contents: read` is sufficient. Haze v0.1.0 supplies binaries for hosted Linux x64, Windows x64 and macOS ARM64. The runner needs Bash, `gh`, an archive extractor and SHA-256 tooling. Workflows using the original `ritabratamaiti/haze-lang` action can keep their existing configuration.

[Haze in CI](https://haze-lang.pages.dev/docs/ci/) · [Made with Haze](https://haze-lang.pages.dev/made-with-haze/) · [License](LICENSE.md)
