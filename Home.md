# phpbb-release-tools Wiki

Build phpBB extension, style and language-pack ZIPs, publish GitHub Releases, test extensions on a disposable local board, capture documentation screenshots, and wait for pull request checks.

## Start here

1. [Install and configure the tools](Installation).
2. Choose a [release workflow](Release-workflows).
3. Follow the guide for [extensions](Extension-releases) ([step by step](Extension-release-steps)), [styles](Style-releases) ([step by step](Style-release-steps)), [language packs](Language-pack-releases) ([step by step](Language-pack-release-steps)), with [optional remote sources](Default-branch-releases).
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

Release guides use the shared three-script interface, with local HEAD by default and optional remote sources and forced replacement. They describe [779c648](https://github.com/phpbbmodders/phpbb-release-tools/commit/779c648027a2f3e904ca9c29d3f3ae07e725b82d), merged on 10/28/2026. Other tool guides retain their existing scope. Consult each command's `--help` after updating the tools. Examples use placeholder project paths; replace them with your own checkouts. Commands that publish are identified explicitly.

[Source repository](https://github.com/phpbbmodders/phpbb-release-tools) · [Report a bug](https://github.com/phpbbmodders/phpbb-release-tools/issues) · [Questions and ideas](https://github.com/phpbbmodders/phpbb-release-tools/discussions)
