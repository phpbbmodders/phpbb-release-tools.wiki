# Style release steps

How to publish a reviewed phpbbmodders style, from its release pull request to the phpBB.com Customisation Database. For every option, see [Style releases](Style-releases).

In the examples, replace `STYLE` with the repository name, such as `ProMinoDeux`.

## Before you start

You need Linux with `git`, `jq`, `zip` and the GitHub CLI (`gh`). Sign in once:

```bash
gh auth login
```

You can sign in through the browser or with a personal access token. Tokens are on GitHub under **Settings → Developer settings → Personal access tokens**. See [Sign in to GitHub](Installation#sign-in-to-github).

## Steps

1. Check the release pull request:
   - `style_version` in `style.cfg` is the version being released. It is the version of the style, not of phpBB.
   - The style follows phpBB's [Styles Submission Policy](https://www.phpbb.com/styles/rules-and-policies/submission-policy/3.3/).

   Then approve it and squash-merge it. Wait for the checks on the default branch to pass.

2. Get the release tools:

   ```bash
   git clone https://github.com/phpbbmodders/phpbb-release-tools.git
   cd phpbb-release-tools
   ```

   If you already have them, run `git pull --ff-only` in that folder instead.

3. Preview the release. This changes nothing on GitHub:

   ```bash
   ./git-release-style.sh --release --remote --dry-run --repo phpbbmodders/STYLE
   ```

   Check that it shows the right tag, `prerelease: false` for a stable version, and the commit you just merged.

4. Open the ZIP that the preview made; the output shows where it is. It should have one folder, named after the style, with:
   - `style.cfg` and the `theme/` and `template/` folders the style uses.
   - `license.txt`. The Customisation Database rejects a style without it.
   - No development files, such as `.editorconfig` or tests. If there are any, add them to `.gitattributes` as `export-ignore` in a new pull request, then start again from step 1.

5. Publish it:

   ```bash
   ./git-release-style.sh --release --remote --repo phpbbmodders/STYLE
   ```

   If it stops with an error, look at the repository's releases page before you try again. Do not use `--force`: it replaces a version that is already published. See [GitHub releases and recovery](GitHub-releases-and-recovery).

6. Download the ZIP from the new release. Its name is the style's name and version, such as `ProMinoDeux_1.0.0.zip`. On the style's Customisation Database page, choose **New Revision** and upload that file as it is:
   - **Revision Version** is the version of the style, not of phpBB.
   - **phpBB Branch** is the branch the style is made for.
   - **License** is GPL v2.0.

   For a style that is not in the database yet, choose **New Contribution** in the [Styles Database](https://www.phpbb.com/customise/db/styles-2) instead.

7. On the same page, choose **Manage Contribution** and check the description:
   - The phpBB version is right.
   - The GitHub link goes to the phpbbmodders repository.
   - There are no donation links, such as PayPal or "buy me a beer".

If a problem is found after a version is published, fix it in a new version. Do not replace the published one.
