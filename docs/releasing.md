# Releasing

For maintainers. Releases are cut by `.github/workflows/release.yml` with [Changesets](https://github.com/changesets/changesets). Nobody publishes from a laptop.

## How a release goes out

1. Every pull request that changes the package adds a changeset (`npx changeset`): a file in `.changeset/` that names the bump and says what changed for users.
2. On each push to `master`, the release workflow opens or updates a **"Version packages"** pull request. That pull request bumps `package.json` and writes `CHANGELOG.md` from the pending changesets.
3. Merging that pull request publishes to npm, with signed provenance. Nothing is published until it is merged.

## Prereleases

While `.changeset/pre.json` exists, Changesets is in pre mode. Versions get the pre tag (`2.0.0-rc.3`) and go on that dist-tag. The workflow then also puts them on `next`. A plain `npm install sf-agent-qa` keeps giving `latest`.

To move from alpha to a release candidate, commit this in a pull request, together with a changeset:

```bash
npx changeset pre exit
npx changeset pre enter rc
```

In pre mode, Changesets only versions changesets that `pre.json` doesn't list yet, so the pull request needs a changeset of its own (or the rc waits for the next one). The prerelease number carries on from the alpha: after `2.0.0-alpha.2` comes `2.0.0-rc.3`. Check the version in the "Version packages" pull request before merging it. After the first rc is published, the `alpha` dist-tag still points at the last alpha: remove it with `npm dist-tag rm sf-agent-qa alpha`.

## The stable release

```bash
npx changeset pre exit
```

Commit that in a pull request. The next "Version packages" pull request bumps to the stable version, and merging it publishes on `latest`. The workflow then:

- points `next` at the same version, so `@next` is never older than `latest`;
- deprecates the old `0.0.0` placeholder.

If that step fails, re-running the job doesn't help: it publishes nothing, so it skips the step. Run the two commands by hand with a maintainer's npm login:

```bash
npm dist-tag add sf-agent-qa@<version> next
npm deprecate sf-agent-qa@0.0.0 "Placeholder. Install sf-agent-qa@latest (Agent-QA v2)."
```

Publishing uses [npm trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), so no token can publish. On npmjs.com, `sf-agent-qa`'s settings have a trusted publisher: GitHub Actions, user `taouani`, repository `agent-qa`, workflow `release.yml`, no environment, with "Allow npm publish" and "Allow npm dist-tag" on (without the first, npm only lets it stage a release: `OIDC permission denied for this action`). If the publish fails with a 404 or 403, check that setting first.

The `NPM_TOKEN` secret is now used only by `npm deprecate` at the first stable release, which has no OIDC path. It must be a granular token with read and write on the package and "Bypass 2FA", or `npm deprecate` asks for a one-time code.

## Before merging a "Version packages" pull request

- CI is green, including the `install` jobs. With the release App's secrets set ([planning/17](planning/17-repository-settings-guide-2026-11-10.md)), the pull request's checks start by themselves. Without them, the release workflow opens it with its own token, and GitHub holds its CI, Audit and DCO runs: click "Approve and run workflows" on the pull request, and approve again after each update of the branch. DCO is then skipped (the author is a bot), which counts as passed. Running CI and DCO by hand (Actions, Run workflow, on `changeset-release/master`) also works for CI, but not for the required `dco`: on 10 Nov, after a successful hand run of DCO on #113's head, the merge was still refused with "Required status check dco is expected". The release job also runs `npm run check` before it publishes. Those jobs pack the package and check its files and size (`npm run pack:check`). They then install it into an empty project on Ubuntu, Windows and macOS, with Node 24 and 26, and run `--version`, `init`, `doctor --offline`, the offline harness, an MCP `initialize`, and an import of the public API.
- The changelog reads well for users. Edit the changesets, not `CHANGELOG.md`.
- For a stable release: the release live check has passed.

After publishing, check the dist-tags with `curl -s https://registry.npmjs.org/-/package/sf-agent-qa/dist-tags`. The registry's cached `npm view` can lag by about ten minutes.
