# phpbb-release-tools Wiki

Build phpBB extension, style and language-pack ZIPs, publish GitHub Releases, test extensions on a disposable local board, capture documentation screenshots, and wait for pull request checks.

## Start here

1. [Install and configure the tools](Installation).
2. Choose a [release workflow](Release-workflows).
3. Follow the guide for [extensions](Extension-releases), [styles](Style-releases), [language packs](Language-pack-releases), or [the remote default branch](Default-branch-releases).
4. Review [GitHub publication and recovery](GitHub-releases-and-recovery) before publishing.

## Testing and documentation

- [Local test boards](Test-board-setup): requirements, setup, reset behavior and shared options.
- [Smoke and feature checks](Smoke-and-feature-checks): runtime coverage, dependencies and supported extensions.
- [PHPUnit and PHP syntax](Unit-tests-and-PHP-lint): branch selection, caches and Docker linting.
- [Screenshots](Screenshots): supported projects, fixtures and output.
- [Vendor rename upgrades](Rename-upgrade-checks): migration and configuration preservation.
- [Template accessibility](Template-accessibility): icon labels and scanner limits.
- [Forum update drafts](Forum-update-posts): BBCode and dated screenshot galleries.
- [Pull request checks](Waiting-for-PR-checks): every option and exit status.
- [Troubleshooting](Troubleshooting) and [maintainer checks](Maintainer-checks).

These instructions describe the repository at [d1fba93](https://github.com/phpbbmodders/phpbb-release-tools/commit/d1fba9360e0dfefa57de28684a1a82bf78509ed0), reviewed on 10/28/2026. Consult each command's `--help` after updating the tools. Examples use placeholder project paths; replace them with your own checkouts. Commands that publish are identified explicitly.

[Source repository](https://github.com/phpbbmodders/phpbb-release-tools) · [Report a bug](https://github.com/phpbbmodders/phpbb-release-tools/issues) · [Questions and ideas](https://github.com/phpbbmodders/phpbb-release-tools/discussions)
