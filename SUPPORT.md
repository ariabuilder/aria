# Existing Aria sites

Aria is no longer maintained. Development has ended, and there is no ongoing support or issue triage. If you host your own site, it stays on your infrastructure.

## Before you shut down an installation

1. **Back up your database and media.** Keep a copy outside the installation you plan to retire. The site ZIP excludes accounts, sessions, provider secrets, revision history, and previous exports.
2. **[Export your site](https://ariabuilder.io/docs/tutorials/settings/import-export/).** In Studio, go to **Settings → Import & Export → Export**, select **Full site**, and download the ZIP when it’s ready.
3. **Check what came through.** Open `export/aria-export.json` in the ZIP and compare the page, collection, entry, and media counts with your site. Check drafts and translations separately. By default, individual JSON entry files use the source language and exclude drafts. The Markdown files and combined `export/content/cms.json` can include drafts and scheduled entries. Review both before sharing the ZIP or publishing any of its contents.
4. **Test the site elsewhere.** Check your key pages, images, links, and redirects before taking the original offline. If your site relies on Aria for logins, forms, or other server features, verify those workflows independently.

## Useful references

- [Archived documentation](https://ariabuilder.io/docs/)
- [Storage and runtimes](https://ariabuilder.io/docs/concepts/storage-and-runtimes/)
- [Release history](CHANGELOG.md)
- [Security policy](SECURITY.md)

For a fork or a site managed by someone else, contact its maintainer or operator.
