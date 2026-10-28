# Extension releases

Run `git-extensions.sh` inside the extension's Git checkout. The committed root `composer.json` must contain a safe `vendor/name` package name and a version.

For `name: phpbbmodders/example` and `version: 1.0.0-dev`, the output is `phpbbmodders-example-1.0.0-dev.zip`, containing `phpbbmodders/example/`. Metadata and content both come from HEAD.

```bash
cd /path/to/example
git status --short
git-extensions.sh --create
unzip -l ../git-exported/phpbbmodders-example-1.0.0-dev.zip
```

After testing and pushing the intended commit:

```bash
git-extensions.sh --gh-release --dry-run
```

The following command publishes or refreshes the rolling release:

```bash
git-extensions.sh --gh-release
```

## Every option

| Short | Long | Behavior |
|---|---|---|
| `-C` | `--create` | Build the ZIP locally. |
| `-g` | `--gh-release` | Build and publish a GitHub Release from HEAD. |
| `-n` | `--dry-run` | Preview with `--gh-release`; still builds a local ZIP. |
| `-h` | `--help` | Show usage. |

Choose exactly one of `--create` and `--gh-release`. `--dry-run` requires `--gh-release`. There is no output-directory option for this script. The default destination is `../git-exported` relative to the repository root. The finished archive replaces a same-named local archive; incomplete packaging uses a partial file.

[Publication rules and recovery](GitHub-releases-and-recovery) apply to GitHub mode. Packaging does not run the project's tests.
