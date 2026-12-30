<p align="center">
  <img src=".github/aria-header.webp" alt="Aria Builder" width="100%">
</p>

> [!IMPORTANT]
> **Development ended in December 2026.** Aria is no longer maintained. There will be no further releases, bug fixes, or security updates.

## Thank you.

I’ve decided to stop working on Aria.

If you tried an early build, reported a bug, or took the time to tell me what worked and what didn’t, I really appreciate it. I’m glad I got to share Aria with you.

I’m leaving the code here for anyone who wants to see how it worked or take it in a different direction.

**Andy Camara**

## Taking your site with you

Aria doesn’t lock you in. [Export your Astro site →](https://ariabuilder.io/docs/tutorials/settings/import-export/)

In Studio, open **Settings → Import & Export → Export**, choose **Full site**, create the export, and download the ZIP. Keep a separate backup of your database and media. The ZIP leaves out user accounts and revision history. [What to check before switching off Aria](SUPPORT.md).

## Inside Aria

Aria was a self-hosted website platform built on Astro. Studio managed pages, collections, media, and publishing. Composer let you edit a page visually using the same components and styles that appeared on the published site.

- [Studio and Composer](aria/admin/) · The Vue interface
- [Astro Actions](aria/actions/) · Server operations and permissions
- [Storage](aria/lib/storage/) · Local SQLite and Cloudflare storage
- [Site export](aria/lib/export/) · How Aria turns a site into Astro files

[Project archive](https://ariabuilder.io/) · [Documentation](https://ariabuilder.io/docs/) · [Architecture](https://ariabuilder.io/docs/contributors/architecture/platform/)

## Running a local copy

For a local copy of the final source, use Node.js 22.18.0 or later and npm.

```sh
git clone https://github.com/ariabuilder/aria.git
cd aria
npm ci
npm run dev
```

Open [Studio](http://localhost:4321/admin) and follow the setup prompts. See [Working on a fork](CONTRIBUTING.md) for the Cloudflare runtime and test commands.

The last GitHub release was [v0.5.9](https://github.com/ariabuilder/aria/releases/tag/v0.5.9). The source on `main` includes [later work](CHANGELOG.md) that never shipped in a release.

## License

[Apache 2.0](LICENSE) · [Trademarks](TRADEMARKS.md) · [Acknowledgements](acknowledgements.md) · [Security policy](SECURITY.md)
