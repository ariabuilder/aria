# Working on a fork

Development of Aria Builder has ended. The original project no longer reviews issues or pull requests. You’re welcome to continue the work in your own repository.

If you distribute a modified version, give it its own name and branding. Keep the [license](LICENSE) and [third-party notices](acknowledgements.md) with your copy. See [TRADEMARKS.md](TRADEMARKS.md) for the project’s naming and attribution guidelines.

## Local development

From the root of your copy, with Node.js 22.18.0 or later and npm installed, run

```sh
npm ci
npm run dev
```

Open [Studio](http://localhost:4321/admin) and follow the prompts to create your first administrator. This uses Node and SQLite.

For the local Cloudflare runtime, use `npm run dev:edge`. It applies migrations to local D1 before starting Astro. See [Edge development](https://ariabuilder.io/docs/getting-started/edge-dev/) for details.

## Finding your way around

| Directory | Purpose |
| --- | --- |
| [aria/admin](aria/admin/) | Studio and Composer |
| [aria/actions](aria/actions/) | Astro Actions and server-side permission checks |
| [aria/lib/storage](aria/lib/storage/) | Storage adapters for SQLite and Cloudflare |
| [aria/migrations](aria/migrations/) | Database schema changes |
| [aria/lib/export](aria/lib/export/) | Astro files, CMS data, media, and the ZIP manifest |
| [src](src/) | Public routes and site integration |
| [aria/tests](aria/tests/) | Tests and fixtures |

The [architecture notes](https://ariabuilder.io/docs/contributors/) and [project boundaries](https://ariabuilder.io/docs/contributors/project-boundaries/) describe how these pieces fit together.

## Changes worth testing in both runtimes

- Route server mutations through Astro Actions. Validate inputs and preserve capability checks across Studio, Agent, MCP, and the Site API.
- Use the shared `StorageAdapter` for reads and writes. Add forward-numbered migrations for schema changes and test them against copies of existing data. Leave the baseline migration intact.
- When changing rendering or design tokens, compare the same page in Composer, on the published site, and in an export.
- Before sharing a fork, review its [security settings](SECURITY.md), credentials, package name, and deployment configuration. Use your own accounts and contact details.

## Checks

```sh
npm run check:push-guards
npm run check:type-safety
npm test -- --run
npm run check
npm run smoke:runtime
npm run build
npm run pack:smoke
```

The [CI workflow](.github/workflows/ci.yml) runs the full suite on Ubuntu and selected compatibility tests on Windows. Use `npm run build:node` to check the Node build separately.

The original npm publishing and Discord release workflows have been retired. Fork maintainers decide how to distribute their own builds.
