# WordPress staging and backups

Use a private WordPress staging site on SpeedyPage as the working copy. Open the same WordPress dashboard from either laptop. The SpeedyPage account, new site, backups, and restore still need to be verified.

## Remove the old staging site

- [ ] In Hostinger hPanel, identify the existing staging entry and confirm its files and database are separate from the live site. Stop if the deletion scope is unclear.
- [ ] Delete only the old staging site after reviewing the deletion screen. The old staging content is disposable; do not select **Publish**, delete the live site, or remove its email service.
- [ ] Verify the old staging installation is gone. Review the existing staging DNS record separately before reusing the hostname.

## Set up SpeedyPage staging

- [ ] Confirm the SpeedyPage plan and cPanel access. The website migration notes last recorded hosting as not yet purchased; check its current status first.
- [ ] In SpeedyPage cPanel, create `staging.mrdemonwolf.com` with its own document root. Install WordPress there with a separate database and check the domain and path in the installer.
- [ ] Update only the staging DNS record in the existing Cloudflare Terraform configuration, using the address SpeedyPage supplies. Keep the apex, `www`, and mail records unchanged.
- [ ] Enable HTTPS for the new site and confirm the certificate is valid before signing in. If the record is proxied through Cloudflare, confirm the origin certificate and the existing SSL mode support Full (strict) without changing production settings. Use DNS-only while resolving any certificate mismatch.
- [ ] Use cPanel **Directory Privacy** on the new document root, create an authorized user, and check in a private browser window that the site prompts for credentials.
- [ ] In WordPress **Settings > Reading**, discourage search engines. This is an extra indexing request; the directory password is the access control.
- [ ] Install Divi and the existing MrDemonWolf child theme, or restore a chosen existing working copy after taking a complete backup. Verify the staging URL before building.

Keep the public production site at its current host until a separately planned launch. Review the earlier website migration notes before deciding whether staging is temporary or stays after launch.

## Work from either laptop

1. Open the protected staging address in a browser and enter the directory credentials.
2. Sign in to WordPress and build with Divi. Both laptops use this same site and database.
3. Save the Divi builder changes and the WordPress page or post. Make a backup after a work session and before updates or major edits.

## Make an independent backup

Keep a separate backup you control, in addition to any host backups. One portable option is the free [WPvivid Backup & Migration plugin](https://wordpress.org/plugins/wpvivid-backuprestore/).

- [ ] In staging WordPress, install WPvivid. Open **WPvivid Backup > Backup & Restore** and select **Database + Files (WordPress Files)**.
- [ ] Choose **Save Backups to Local** and create the backup. Here, **Local** means the web server, not your laptop.
- [ ] Download every backup file or part to the laptop. Upload the complete set to a private Google Drive folder using the browser. Keep dated copies outside this public repository.
- [ ] Keep any required custom `wp-config.php` and `.htaccess` settings separately in secure storage. WPvivid does not restore those files; do not copy old database credentials over a new installation's configuration.
- [ ] Check that the complete backup set exists off the host. Host snapshots and WPvivid scheduled backups are useful extras; WP-Cron schedules on a quiet staging site can run late.

Backups can contain site data, user records, and secrets. Limit access to the Drive folder and keep passwords out of this repository.

## Test a restore

- [ ] Create a separate, private scratch WordPress install with its own directory and database. Preserve the working staging site.
- [ ] Before restoring, disable scheduled jobs and arrange a verified block on outbound email and third-party integrations for the scratch site. Ask the host how to isolate it if needed.
- [ ] Install WPvivid on the scratch site. In **Backup & Restore > Upload**, upload all parts of one downloaded backup together.
- [ ] Confirm the destination is the scratch site, then restore. A restore replaces its existing files, database, and users; sign in afterward with the source site's WordPress credentials.
- [ ] Check the scratch site's URL, login, Divi editor, child theme, pages, and images. Confirm it does not redirect to the source or send unwanted email. If URLs or assets still point to the source, stop and follow the plugin's migration guidance before relying on the copy.
- [ ] Record the backup date and whether this restore passed. Do not call the backup recoverable until this check succeeds.

Either laptop can run these browser steps. If the staging dashboard is unavailable, use the host's recovery tools or ask SpeedyPage support; choose the specific site's files and matching database, not an unreviewed full-account restore.

## Optional Local copy

Local can run a separate offline copy on a supported computer. Its official Linux packages target Debian-based and RPM-based distributions; compatibility with this EndeavourOS laptop has not been verified. This repository does not install local server or development environments on the target laptop.

Local 10 or newer supports manual cloud snapshots across computers, but both Local apps must connect to the same cloud provider. These are separate copies, not live synchronization. Connecting Local to Google Drive on this Linux laptop conflicts with this repository's browser-only Drive rule. Restoring a snapshot overwrites the chosen local site.

For a browser-only transfer between computers where Local is already working, start the site in Local, choose **Export**, and upload the resulting ZIP to private Drive in a browser. Download it on the other computer and import it into Local as a new site. Verify the imported copy before making it your working copy. This does not establish that Local works on the EndeavourOS laptop.

A Local export and a WPvivid backup are different formats. Restore WPvivid backup parts through WPvivid on a fresh WordPress install; do not assume Local can import those parts directly. Test a copy before depending on it.

## References

- [SpeedyPage WordPress hosting](https://speedypage.com/wordpress-hosting)
- [Hostinger staging management](https://www.hostinger.com/support/5720286-how-to-create-a-wordpress-staging-environment-in-hostinger/)
- [cPanel Directory Privacy](https://docs.cpanel.net/cpanel/files/directory-privacy/)
- [WPvivid manual backup](https://docs.wpvivid.com/create-a-manual-backup-free.html) and [manual transfer and restore](https://docs.wpvivid.com/migration-site-a-to-site-b-via-local.html)
- [Local installation](https://localwp.com/help-docs/getting-started/installing-local/), [site export and import](https://localwp.com/help-docs/getting-started/how-to-import-a-wordpress-site-into-local/), and [Local Cloud Backups](https://localwp.com/help-docs/local-features/local-cloud-backups/)
