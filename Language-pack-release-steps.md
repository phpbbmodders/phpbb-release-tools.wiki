# Language pack release steps

How to publish a reviewed phpBB language pack, from its release pull request to the phpBB.com Customisation Database. For every option, see [Language pack releases](Language-pack-releases).

These steps are for phpBB 3.3. In the examples, replace `OWNER/LANGUAGE` with the language pack's repository.

## Before you start

You need Linux with `git`, `curl`, `jq`, `unzip`, `zip`, `php`, `composer` and the GitHub CLI (`gh`). You also need write access to the repository, even for the preview. Sign in once:

```bash
gh auth login
```

You can sign in through the browser or with a personal access token. Tokens are on GitHub under **Settings → Developer settings → Personal access tokens**. See [Sign in to GitHub](Installation#sign-in-to-github).

## Steps

1. Check that the pack follows phpBB's [Language Pack Submission Policy](https://area51.phpbb.com/docs/dev/3.3.x/language/guidelines.html). It must be a complete translation for the latest phpBB version. Then approve the release pull request and squash-merge it. Wait for the checks on the default branch to pass.

2. Get the release tools:

   ```bash
   git clone https://github.com/phpbbmodders/phpbb-release-tools.git
   cd phpbb-release-tools
   ```

   If you already have them, run `git pull --ff-only` in that folder instead.

3. Validate the pack and preview the release. This changes nothing on GitHub:

   ```bash
   ./git-release-langpack.sh --release --remote --check --dry-run --repo OWNER/LANGUAGE
   ```

   Check that it shows:
   - `Validation passed.` Read the warnings too: they do not stop the release, but some may need fixing.
   - The right tag. It is the phpBB version the pack is for, by default the current stable version.
   - The commit you just merged.

   The first run takes longer, because it downloads phpBB and the validator.

4. If validation fails, fix the pack in a new pull request and start again from step 1. Do not publish without `--check`: the Customisation Database checks the pack as well, and refuses one with missing keys.

5. Publish it:

   ```bash
   ./git-release-langpack.sh --release --remote --check --repo OWNER/LANGUAGE
   ```

   If it stops with an error, look at the repository's releases page before you try again. See [GitHub releases and recovery](GitHub-releases-and-recovery).

6. Download the ZIP from the new release. Its name is the language and the phpBB version, such as `czech_3.3.20.zip`. On the language pack's Customisation Database page, choose **New Revision** and upload that file as it is. Leave the revision name empty, or use the phpBB version.

   For a language that is not in the database yet, choose **New Contribution** in the [Language Packs Database](https://www.phpbb.com/customise/db/language_packs-25) instead.

7. On the same page, choose **Manage Contribution** and check that:
   - The description is in English as well as in the pack's own language.
   - The only screenshot is the flag of the country where the language is mainly spoken.
   - The demo URL is empty, or links to an international phpBB community for that language.
   - There are no donation links, such as PayPal or "buy me a beer".

## Correcting a published pack

The version is the phpBB version, so a corrected pack for the same phpBB version has the same tag, and the tool stops because it already exists. To replace the published pack on purpose, preview it with `--force` first:

```bash
./git-release-langpack.sh --release --remote --check --force --dry-run --repo OWNER/LANGUAGE
```

Then run the same command without `--dry-run`, and upload the new ZIP as a new revision.
