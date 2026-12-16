# Development

Build tooling requires Node.js 22 or newer, npm, PHP, and WP-CLI 2.12 with the bundled i18n commands. WP-CLI 3 rewrites `PO-Revision-Date` in every PO file on each build, so the release workflow pins 2.12.0. Install WP-CLI using the [official instructions](https://make.wordpress.org/cli/handbook/guides/installing/). No WordPress installation or database is needed for these build commands. The plugin's runtime requirements are unchanged.

Run `bash bin/install-deps.sh` to check WP-CLI and run `npm ci`. There are no npm dependencies or global npm packages to install.

Run `npm run build` to regenerate translations and `readme.md`, create the plugin directory, and check its required files. The output is `proteusthemes-mailchimp-widget/`, the directory expected by the existing SVN deployment script. Building does not deploy or contact WordPress.org.

Individual commands:

- `npm run i18n`: extract PHP strings into the tracked POT, update existing PO translations, and compile MO files with WP-CLI. POT timestamps are blank to avoid changes from running the build again. Keep human-edited PO files tracked; compiled MO files are ignored and included in the package when present.
- `npm run readme`: regenerate `readme.md` from `readme.txt`. Edit `readme.txt` rather than the generated Markdown.
- `npm run package`: replace the output directory using root PHP files, `readme.txt`, `assets/`, `inc/`, and `languages/`. Hidden files and development tooling are excluded. Run the full build before preparing a release.
- `npm test`: run build-tool regression tests.
- `npm run lint`: check build-script syntax.
- `npm run test:package`: check the packaged plugin's required files.

This follows the themes' direct-script and WP-CLI approach. Asset compilation is unnecessary: this plugin ships its CSS and JavaScript as authored. Translation extraction uses the explicit `proteusthemes-mailchimp-widget` slug so worktree names cannot change the text domain. New PHP translation calls must include that domain; builds no longer rewrite PHP source to add or replace domains.

The POT is tracked. The release workflow regenerates it during the build, and the package check requires it. Source extraction is limited to root PHP files and `inc/` so generated packages and test fixtures cannot add duplicate or unrelated messages. WP-CLI's `*.php` include also matches nested paths, so the extraction script explicitly excludes every root directory except `inc/`.

## Release

Pushing a `v` tag publishes the plugin to wordpress.org. The release workflow (`.github/workflows/release.yml`) runs `npm run build`, `npm test` and `npm run lint`, checks that the tag matches the plugin version, and runs `bin/deploy-plugin.sh`, which commits the package to the plugin's SVN repository as `trunk` and `tags/<version>`. Don't run the deployment script by hand.

1. In a pull request, set the new version in the `Version` header and `PT_MCW_VERSION` in `proteusthemes-mailchimp-widget.php` and in `Stable tag` in `readme.txt`, add a changelog entry to `readme.txt`, and run `npm run build` to regenerate `readme.md` and the POT. The workflow runs on pull requests too, up to the package checks, tests and lint.
2. Test the package from `npm run build` on a WordPress site.
3. After the merge, tag master and push the tag:

   ```bash
   git tag -a v1.2.3 -m "Release v1.2.3"
   git push origin v1.2.3
   ```

4. Watch the workflow run, then confirm that the [plugin page](https://wordpress.org/plugins/proteusthemes-mailchimp-widget/) shows the new version. It can take a few minutes.

The workflow signs in to SVN as `proteusthemes` with the `SVN_PASSWORD` repository secret. wordpress.org rejects the account password there; it needs the separate SVN password generated in the wordpress.org profile. To replace the secret, pipe the new password to `gh secret set SVN_PASSWORD`.
