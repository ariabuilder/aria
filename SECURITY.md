# Security policy

**No version of Aria Builder receives security updates.** This includes the final source on `main`, all GitHub releases, and the npm package.

## Existing installations

If you run Aria, you control the installation and its data. Review who has administrative access, keep backups of the database and media, and plan how you’ll maintain or [move your site](SUPPORT.md). Revoke credentials for services you stop using.

## Reporting a concern

If an issue affects a particular deployment or fork, contact its operator or maintainer privately. For concerns about the original code, the project’s security contact is `security@ariabuilder.io`. There is no active triage, response deadline, or commitment to issue a fix.

Keep sensitive details out of public issues and discussions. Omit credentials, personal information, and production data from reports.

## Safe Harbor

Good-faith research is welcome. Stay in safe harbor by:

- Testing only systems you own or have permission to test
- Not touching data that is not yours
- Stopping and reporting if you hit sensitive data
- Skipping DoS, spam, social engineering, phishing, and physical attacks
- Not installing backdoors, keeping access open, or blowing past rate limits
  beyond what you need to show the issue

Follow this policy and we will not treat the report as hostile.

## Bug bounty

Aria has no paid bug bounty program.

## Site API and MCP tokens

Site API and MCP live on each site. They do not bypass Aria’s user, role,
capability, collection-policy, or scope checks. Aria does not run a central
connection broker.

- Treat credentials and tokens as secrets. Drop them nowhere public — source
  control, screenshots, logs, issues, client-side code, or URLs.
- Give the least access you need, set an expiry when you can, and revoke
  anything unused or possibly exposed.
- Copy a new Site API credential when you create it. You will not get the full
  value back later.
- Keep the numbered Site API keyring secrets intact across deploys. Losing or
  replacing them can break the assumptions behind stored credentials — revoke
  and rotate on purpose if that happens.
- Use HTTPS outside local development, and check audit records when something
  looks off.
