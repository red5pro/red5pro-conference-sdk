# AGENTS.md

`red5pro-conference-sdk`: distribution repository of the Red5 Pro Conference
SDK, a browser SDK published to npm as `red5pro-conference-sdk`. The source
lives in a separate repository; this one holds the built bundles, typings,
examples and the npm publish workflow. See `README.md` for usage.

## Layout

- `index.cjs`, `index.mjs`, `index.d.ts`, `red5pro-conference-sdk.min.js` —
  built output, copied here by the SDK release script. Do not edit by hand;
  change the source repository and release again.
- `examples/` — standalone HTML examples (not published to npm)
- `.github/workflows/publish-on-tag.yml` — publishes to npm on a `v*` tag
  (npm trusted publishing with provenance)
- `.github/workflows/ci.yml`, `sast.yml` — checks (`ci-node`, `ci-yaml`,
  `ci-actionlint`, `sast-trivy`, `sast-gitleaks`)
- `.npmignore` — keeps examples and repository tooling out of the package
- `package-lock.json` is not committed: the release script rewrites
  `package.json`, so CI resolves the tree on each run.

## Commands

```bash
npm install --ignore-scripts
node --check index.cjs && node --check index.mjs && node --check red5pro-conference-sdk.min.js
npm pack --dry-run    # check what gets published
```

The bundles target browsers and do not load in Node; there are no unit
tests here.

## Branches and releases

- `main` is the release branch. Branch from it (`feature/<TICKET>`) and open
  a PR back into it.
- A release is a commit `sdk: <version>` with the new bundles followed by a
  `v<version>` tag, which triggers the npm publish workflow.

## Commit & Pull Request Guidelines

- Commit messages and PR titles start with the ticket key, then a short
  imperative summary: `DEV-123: Add …`. Do not put the key at the end or in
  brackets, and do not use `fix:`/`feat:` prefixes. Release commits keep
  the `sdk: <version>` form.
- Keep commits focused on one logical change.
- Do not stage generated output that is not part of the package:
  `node_modules/`, `*.tgz` from `npm pack`, `pack.json`, logs.
- PR descriptions use the sections of `.github/pull_request_template.md`
  (Summary, Testing, Checks). The repository is public: no internal links,
  customer names or environment details in code, docs or PR text.

## Security

- Never commit secrets: PubNub publish/subscribe keys, access tokens,
  conference tokens or JWTs, deployment host names of real customers,
  `.env` files. Examples take keys and tokens from user input or use
  placeholders.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret
  was committed, tell the team so it is rotated — removing it in a later
  commit does not remove it from history.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a
  `statement` explaining why it is accepted.
