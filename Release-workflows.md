# Release workflows

| Goal | Command | Source | Output |
|---|---|---|---|
| Extension ZIP | `git-extensions.sh --create` | Local HEAD | `../git-exported/vendor-name-version.zip` |
| Style ZIP | `git-release-style.sh --create` | Local HEAD | `../git-exported/Stylename_version.zip` |
| Language ZIP | `git-release-langpack.sh --create --check` | Local HEAD | `../git-exported/languagename_version.zip` |
| Extension from GitHub | `git-release-api.sh --dry-run --repo OWNER/REPO` | Remote default branch | ZIP plus publication preview |

For the three local scripts, run inside the package's Git repository. `../git-exported` is relative to that repository's root. Uncommitted and untracked content is excluded. `.gitattributes` `export-ignore` rules apply. A ZIP build is packaging, not proof of extension correctness or approval by phpBB's Customisation Database.

## Local HEAD publication

1. Commit the intended package files and version metadata.
2. Run the project's relevant validation and tests.
3. Build with `--create` and inspect the archive.
4. Push the intended commit before using `--gh-release`.
5. Preview with `--gh-release --dry-run`.
6. Publish with `--gh-release` when ready.

The preview builds a local ZIP and contacts GitHub for checks and generated notes. It does not write to GitHub. Tracked changes block GitHub-release mode, including its preview; local packaging warns and packages committed HEAD.

## Remote default branch publication

Use [git-release-api.sh](Default-branch-releases) when the remote default branch is the source of truth. Local changes, local branch selection and unpushed commits do not become part of its ZIP.

All four packaging scripts print help with no arguments. Invalid usage exits 2; operational failure exits 1; success exits 0. Review [release recovery](GitHub-releases-and-recovery) before retrying a failed publication.
