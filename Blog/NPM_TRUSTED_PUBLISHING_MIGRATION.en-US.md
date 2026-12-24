# [EN] Establish trust between npm and GitHub Actions with OIDC

![npm 常见问题](http://blog.mazey.net/wp-content/uploads/2025/08/SegmentFault_7x3_v02.jpg)

npm trusted publishing lets a specific GitHub Actions workflow publish an npm package without
storing a long-lived npm publishing token in that workflow.

- [Introduction](#introduction)
- [How trusted publishing works](#how-trusted-publishing-works)
- [Before you start](#before-you-start)
- [Configure the trusted publisher](#configure-the-trusted-publisher)
- [Update the publishing workflow](#update-the-publishing-workflow)
- [Verify the release](#verify-the-release)
- [Test npm 12 in an isolated copy](#test-npm-12-in-an-isolated-copy)
- [Keep audit findings separate from the migration](#keep-audit-findings-separate-from-the-migration)

## Introduction

This article explains how to set up that trust, using my migration of
[mazey](https://www.npmjs.com/package/mazey) as an example. The release published
`mazey@5.10.9` with provenance. At verification time, npm listed it under the `latest` dist-tag
and showed **Valid** for the trusted publisher.

## How trusted publishing works

[npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) uses OpenID Connect (OIDC)
to connect a package to an authorized CI workflow:

1. A package maintainer registers the GitHub owner, repository, workflow filename, and any
   applicable environment in the package's npm settings.
2. The GitHub Actions publish job requests an OIDC identity token. The job must have
   `id-token: write` permission.
3. npm checks the workflow identity against the trusted-publisher configuration and, when it
   matches, authenticates the publish using short-lived credentials.

The trust applies to the configured workflow, not to every workflow in the repository. The
workflow's triggers and repository protections still determine who can start a release. Adding a
trusted publisher does not automatically disable other permitted npm authentication methods.

## Before you start

Getting started requires access to the package's npm settings and permission to update its GitHub
Actions workflow.
For GitHub Actions, npm trusted publishing requires a GitHub-hosted runner, Node.js 22.14.0 or
later, and npm 11.5.1 or later. These are requirements for the publishing environment, not
necessarily for consumers of the package.

Review the current release process before changing authentication: identify its trigger, version,
checks, registry settings, and any steps that publish to other registries or create tags.

Before changing the workflow, I checked the release branch, the version on npm, and the existing
publishing steps.

mazey's `release/v5` branch published to both npm and GitHub Packages. It also restored temporary
package changes and created a Git tag. I kept those steps rather than replacing the entire release
process.

The unpublished `5.10.9` version was already on `main`, so I fast-forwarded the release branch to
include it before making the trusted-publishing changes.

## Configure the trusted publisher

Create the connection when you can complete its first publish within two days. Otherwise, npm
expires the unvalidated configuration, which must be deleted and recreated.

On the npm package page, open **Settings**, find **Trusted Publisher**, and select
**GitHub Actions**.

![The mazey package settings page showing GitHub Actions as a trusted-publisher option.](images/npm-trusted-publishing-assets/01-select-github-actions-annotated.jpg)

Enter the details for your own workflow. For mazey, I entered:

- **Organization or user:** `chengchuu`
- **Repository:** `mazey`
- **Workflow filename:** `publish-npm.yml`
- **Environment name:** blank
- **Allow npm publish:** enabled

Enter only the workflow filename, not the path `.github/workflows/publish-npm.yml`. Leave the
environment blank if the publishing job does not use a GitHub Actions environment, as in mazey's
workflow. If it does use one, enter the matching environment name.

![The GitHub Actions trusted-publisher form for chengchuu/mazey, with direct npm publishing enabled.](images/npm-trusted-publishing-assets/02-configure-publisher-annotated.jpg)

I enabled direct publishing to preserve mazey's existing release process. Staged publishing is
also available if you want a maintainer to review and approve a staged version before publication.

After I saved the connection, npm displayed **Pending validation**. The following screenshot was
taken before the first publish; this status does not confirm that publishing works.

![The mazey trusted publisher showing Pending validation before its first publish.](images/npm-trusted-publishing-assets/03-pending-validation.jpg)

## Update the publishing workflow

The publish job needs permission to request an OIDC token. I added `id-token: write` at the job
level while retaining the permissions required for GitHub Packages and Git tags:

```yaml
permissions:
  contents: write
  packages: write
  id-token: write
```

The workflow runs on a GitHub-hosted runner, uses Node.js 22, and installs npm 11.18.0 in both its
test and publish jobs:

```yaml
- name: Set up npm
  run: npm install --global npm@11.18.0
```

The publish job configures `https://registry.npmjs.org/` through `actions/setup-node@v7`. I then
removed `NODE_AUTH_TOKEN` from the npm publish step:

```yaml
- name: Publish to npm
  run: npm publish --access public
```

These are excerpts, not a replacement workflow. Keep the triggers, checks, permissions, and other
release steps your project needs. When you set job-level permissions, retain the other permissions
that job requires.

GitHub Packages remained a separate publishing step using `GITHUB_TOKEN`. Removing the npm
publishing token did not remove the credential required by that registry.

Remove npm token authentication from the npm publishing path when migrating. The npm CLI can fall
back to traditional authentication, so leaving an npm token available could obscure whether OIDC
worked. Do not remove credentials used by other registries.

## Verify the release

Run the configured workflow and check its publish logs. Then verify the published version,
dist-tag, and provenance in the npm registry. A successful CI step or a **Valid** trusted-publisher
status alone is not a substitute for checking the registry.

For mazey, I used:

```bash
npm view mazey@5.10.9 version
npm view mazey dist-tags --json
npm view mazey@5.10.9 dist.attestations --json
```

Replace `mazey` and `5.10.9` with your package name and released version.

The [mazey publishing run](https://github.com/chengchuu/mazey/actions/runs/51497677950) succeeded.
Its npm publish log reported `+ mazey@5.10.9` and a signed provenance statement, with an entry in
the [transparency log](https://search.sigstore.dev/?logIndex=4573682337). GitHub Packages
publishing, cleanup, the `v5.10.9` tag, and the Pages workflow also succeeded.

After the release, npm displayed **Valid** for the trusted publisher. The package page also showed
version `5.10.9`.

![The mazey package at version 5.10.9 with its trusted publisher marked Valid.](images/npm-trusted-publishing-assets/04-valid-publisher.jpg)

The registry checks confirmed `5.10.9` as `latest` and returned provenance metadata. An earlier
check immediately after the workflow completed still returned `5.10.8`, so I waited rather than
repeat the publish while the registry result was unconfirmed.

Once you have verified trusted publishing, review whether to restrict token-based publishing in
the package's settings and revoke any npm tokens that are no longer needed. Check for other
workflows that use a token before revoking it.

## Test npm 12 in an isolated copy

Separately from the OIDC migration, I checked npm 12's install-time security behavior. npm 12
blocks dependency install scripts that have not been approved and restricts Git and remote URL
dependencies by default. See the [npm install-time security and granular access token changes](https://github.blog/changelog/2026-07-08-npm-install-time-security-and-gat-bypass2fa-deprecation/)
and [upcoming breaking changes for npm 12](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)
announcements.

I used separate fresh clones to test Node.js 22.22.2 with npm 11.18.0 and Node.js 24.22.1 with
npm 12.2.3. In each clone, I ran mazey's checks:

```bash
npm install
npm run preview
npm run format:check
npm pack --dry-run --json
```

Both runs passed 29 test suites and 1,231 tests, as well as the project's SEO and PWA artifact
checks. Other projects can substitute their own build and test commands.

I inspected the package manifests, then packed and installed each tarball offline into a separate
consumer. Both consumer checks passed for the CommonJS exports.

During the npm 12 install, npm reported that the `fsevents` install script was blocked. A
subsequent pending-script check reported no unreviewed scripts. I did not approve any scripts.

With npm 12, inspect the install output and list scripts that need review:

```bash
npm install-scripts ls
```

Approve a specific package only after reviewing its script and deciding that the project needs it:

```bash
npm install-scripts approve <package-name>
```

Replace `<package-name>` with the package you reviewed. Approval updates the project's
`allowScripts` policy in `package.json`. Do not use a blanket approval merely to make warnings
disappear.

## Keep audit findings separate from the migration

At the time of the checks, the fresh installs reported 26 audit findings, including one critical
finding in the indirect development dependency `websocket-driver`. A production-only audit
reported zero findings.

Those results do not mean the development findings are harmless. I did not change dependencies as
part of this migration; the reported fix for the critical finding involved a major
`webpack-dev-server` upgrade and needs separate review. Audit results reflect the dependency
resolution and advisory data available when the check runs.
