# Extension release steps

How to publish a reviewed phpbbmodders extension, from its release pull request to the phpBB.com Customisation Database. For every option, see [Extension releases](Extension-releases).

In the examples, replace `EXTENSION` with the repository name, such as `nationalflags`, and `VERSION` with the version being released, such as `2.5.1`.

## Before you start

You need Linux with `git`, `jq`, `zip` and the GitHub CLI (`gh`). Sign in once:

```bash
gh auth login
```

You can sign in through the browser or with a personal access token. Tokens are on GitHub under **Settings → Developer settings → Personal access tokens**. See [Sign in to GitHub](Installation#sign-in-to-github).

## Steps

1. Review and approve the release pull request, then squash-merge it. Wait for the checks on the default branch to pass.

2. Get the release tools:

   ```bash
   git clone https://github.com/phpbbmodders/phpbb-release-tools.git
   cd phpbb-release-tools
   ```

   If you already have them, run `git pull --ff-only` in that folder instead.

3. Preview the release. This changes nothing on GitHub:

   ```bash
   ./git-extensions.sh --release --remote --dry-run --repo phpbbmodders/EXTENSION
   ```

   Check that it shows the right tag, `prerelease: false` for a stable version, and the commit you just merged.

4. Publish it:

   ```bash
   ./git-extensions.sh --release --remote --repo phpbbmodders/EXTENSION
   ```

   If it stops with an error, look at the repository's releases page before you try again. Do not use `--force`: it replaces a version that is already published. See [GitHub releases and recovery](GitHub-releases-and-recovery).

5. Download `phpbbmodders-EXTENSION-VERSION.zip` from the new release. On the extension's Customisation Database page, choose **New revision** and upload that file as it is.

6. On the same page, choose **Manage Contribution** and check the description:
   - The phpBB and PHP requirements match the extension's `composer.json`.
   - The GitHub link goes to the phpbbmodders repository.
   - There are no donation links, such as PayPal or "buy me a beer".

If a problem is found after a version is published, fix it in a new version. Do not replace the published one.
