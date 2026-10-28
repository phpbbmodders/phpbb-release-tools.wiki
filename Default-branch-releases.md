# Releases from the remote default branch

Uses the GitHub API to resolve the latest commit on the repository's default branch, generate release notes, create a draft release, upload the package, and publish the release. An isolated Git fetch supplies that exact commit for `git archive`, preserving the extension folder layout and exclusions. The local checkout is not changed, so nothing needs to be checked out or pushed locally.

Run from the extension repository, or supply `--repo OWNER/REPO`:

```bash
git-release-api.sh --dry-run --repo phpbbmodders/phpbb-ext-wiki
git-release-api.sh --release --repo phpbbmodders/phpbb-ext-wiki
```

`--dry-run` builds the local ZIP and previews GitHub-generated release notes without creating a tag, release, or asset. `--release` publishes it. With no arguments the script prints help. Use `--output DIR` to change the ZIP destination from `../git-exported`. Packaging replaces a same-named local ZIP only after the archive is complete.

## Every option

| Short | Long | Behavior |
|---|---|---|
| `-n` | `--dry-run` | Build ZIP and preview generated notes. |
| `-r` | `--release` | Publish, or update a rolling dev release. |
| `-R` | `--repo OWNER/REPO` | Select repository; default is current repository. |
| `-o` | `--output DIR` | ZIP destination; default `../git-exported`. |
| `-h` | `--help` | Show usage. |

Choose exactly one operation. With explicit `--repo`, run from a working directory where the default relative output destination is suitable, or supply an absolute `--output`.

The script pins the remote commit, reads its committed composer metadata and fetches it into an isolated Git repository for archiving. It does not switch the caller's checkout. A default-branch change after resolution does not silently change the pinned archive. Preview and actual publication are separate invocations, so review the printed commit each time.

```bash
git-release-api.sh --dry-run --repo OWNER/REPO --output /path/to/packages
```

To publish that repository's current default branch:

```bash
git-release-api.sh --release --repo OWNER/REPO --output /path/to/packages
```

[Shared publication and recovery rules](GitHub-releases-and-recovery) apply. Exit statuses: 0 success, 1 operational failure, 2 invalid arguments.
