# Local WordPress between laptops

**Status: workflow documented; EndeavourOS compatibility and a restore on either laptop are not verified.** Use Local on the MacBook Pro as the practical starting point. The MacBook Air cannot join this workflow until the installation boundary and compatibility are resolved below.

Local keeps a separate site on each computer. Transfer a dated export through Google Drive in a browser after each work session; it is not live sync. Work on only one copy at a time.

## Before using the Air

As checked on 26 October 2026, [Local's releases](https://localwp.com/releases/) offer macOS Apple Silicon and Intel builds, and Linux `.deb` and `.rpm` packages. Its [installation guide](https://localwp.com/help-docs/getting-started/installing-local/) says Linux QA covers Ubuntu and Pop!_OS; it does not establish support for EndeavourOS or Arch. A [community report](https://community.localwp.com/t/arch-release/49736) describes an unofficial Arch build and an older EndeavourOS VM test; that is not vendor support or proof on this MacBook Air.

Local bundles PHP, MySQL and nginx services. Installing it on the Air would conflict with this repository's prohibition on server/devbox tooling. No installer or exception is included. The smallest next step is an explicit decision on whether to change that boundary; only if changed, review a current install method and test a disposable site on the actual Air before relying on it. Until then, use the Pro for Local and keep the Air browser-only for Drive. The MacBook Pro's architecture, macOS version and Local installation have not been checked; choose its matching official build and check current requirements if needed.

## Export and hand off

1. Finish and save the WordPress work. Note which laptop has the newest copy; do not edit the other copy while transferring.
2. In Local, **Start Site**, open the site's three-dot menu, choose **Export**, and then **Export Site**. Save a new ZIP with a date, time and laptop name, such as `site-2026-10-26-1830-pro.zip`. Wait for export to finish. Keep earlier exports; don't overwrite them.
3. Sign in manually at [Google Drive](https://drive.google.com/) in the browser. Upload the ZIP to a private folder and wait for completion. Keep a second independent copy, such as an external backup drive. These archives can contain user data and secrets; restrict access and keep them out of this repository.
4. On the destination laptop, download that exact ZIP through the browser. Check the file size and, for stronger transfer verification, compare SHA-256 hashes of the original and downloaded ZIP in each laptop's terminal:

   ```bash
   # macOS
   shasum -a 256 /path/to/site.zip
   # Linux
   sha256sum /path/to/site.zip
   ```

   The hash values must match. Stop if the upload, download, size or hash check fails. A matching hash checks the transfer, not whether the backup can restore.

Local's [backup instructions](https://localwp.com/help-docs/getting-started/how-to-backup-a-local-site/) say its export includes the site files and database. It covers `wp-content` and a database dump; separately record any required custom configuration or files outside that export in secure storage. WordPress's Tools > Export XML is not a full Local backup. Local Cloud Backups connects the app directly to a cloud provider, so it is not used here under the Air's browser-only Drive rule.

## macOS and Linux paths

A Local export is imported into a new site folder selected on the destination; the ZIP does not need a blanket `/Users/` to `/home/` conversion. Local asks for the destination folder during import. This does not guarantee that every plugin or custom file is free of hard-coded macOS paths. Import first and check the site; do not rewrite the ZIP or database just because the operating systems differ.

If an actual error identifies an old absolute path, preserve the export and investigate that specific path in the imported copy. For database values, use the imported site’s Local **Open Site Shell** and WordPress’s [WP-CLI search-replace](https://developer.wordpress.org/cli/commands/search-replace/) with `--dry-run` first; it understands serialized data. Identify the exact source and destination site paths and affected tables before any replacement, and export another backup before applying it. Database replacements do not fix paths in files or external configuration. Do not replace every `/Users/` occurrence, run raw SQL replacement, or apply changes against a hosted site. If the right paths or scope are unclear, stop and diagnose the specific error.

A conversion script cannot be verified or safely targeted until Local can run on the Air and an actual path problem is observed. Adding one now would assume both a destination layout and replacement scope; the Air’s server/devbox boundary still applies.

## Import safely and verify

1. Before importing, export the destination's existing working copy too if it has changes you may need. Preserve both its ZIP and site. Confirm which dated ZIP is newest; do not merge independent edits or overwrite an existing site.
2. Before starting an imported copy, ensure it cannot send real email or reach production integrations, webhooks, payments or scheduled jobs. Disable or isolate those connections using a method appropriate to the site; if you cannot confirm isolation, stop. Local's [Mailpit](https://localwp.com/help-docs/local-features/mailpit/) captures PHP `mail()` but does not guarantee interception of external SMTP or API services.
3. With Local available on the destination, drag the downloaded ZIP into Local or select **Import**. Choose a **new, distinct site name, domain and empty folder**; stop if Local offers to replace an existing site or folder. Follow the prompts and wait for import. See Local's [import guide](https://localwp.com/help-docs/getting-started/how-to-import-a-wordpress-site-into-local/).
4. Start the new copy only after isolation is in place. Sign in with the source site's WordPress credentials. Check the local URL, dashboard, key pages, images, theme, plugins and editor; confirm links and assets do not unexpectedly point at the original site. Check that email and integrations remain isolated.
5. Record the ZIP name, date, destination and pass/fail somewhere private. Only after the checks pass should this copy become the working copy. Keep the source site and previous backups. On the next handoff, repeat the process in the other direction.

A ZIP upload or matching hash is not a restore test. Test a fresh dated export on each destination before relying on it, and repeat restore tests periodically. Local imports create separate sites; repeated handoffs can leave multiple copies, so clearly identify the current one. This process does not publish changes or change any hosted site.
