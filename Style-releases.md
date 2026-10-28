# Style releases

Run `git-release-style.sh` inside the style's Git repository. Committed root `style.cfg` must contain `name` and `style_version`. For `name = ExampleStyle` and `style_version = 1.0.0`, the archive is `ExampleStyle_1.0.0.zip` with an `ExampleStyle/` top folder.

```bash
cd /path/to/style
git-release-style.sh --create
unzip -l ../git-exported/ExampleStyle_1.0.0.zip
git-release-style.sh --gh-release --dry-run
```

After checking the package and preview, publish explicitly:

```bash
git-release-style.sh --gh-release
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
