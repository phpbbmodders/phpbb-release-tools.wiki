# Style releases

Publishing a reviewed phpbbmodders style? Follow the [step-by-step guide](Style-release-steps), which also covers the Customisation Database.

Use `git-release-style.sh` for a phpBB style. Committed root `style.cfg` must contain `name` and `style_version`. The sample archive `ExampleStyle_1.0.0.zip` contains the top folder `ExampleStyle/`. Metadata and files come from local HEAD by default, or the pinned GitHub default-branch commit with `--remote`.

```bash
cd /path/to/style
git-release-style.sh --create
unzip -l ../git-exported/ExampleStyle_1.0.0.zip
git-release-style.sh --create --remote --output /path/to/packages
git-release-style.sh --release --remote --dry-run
```

After testing the package and reviewing the preview, publish explicitly:

```bash
git-release-style.sh --release --remote
```

For an intentional replacement of an existing version:

```bash
git-release-style.sh --release --remote --force --dry-run
git-release-style.sh --release --remote --force
```

Omit `--remote` to publish local HEAD; tracked files must be clean and HEAD already pushed. Use `--remote --repo OWNER/REPO` to select another repository without checking it out. Relative custom output directories are resolved from the current repository root, or the invocation directory outside a checkout.

See [all shared options and aliases](Release-workflows#shared-options), [remote source selection](Default-branch-releases), and [publication rules/recovery](GitHub-releases-and-recovery). `--gh-release` remains a publishing alias. Archive layout and export-ignore behavior are unchanged; packaging does not run the project's tests.
