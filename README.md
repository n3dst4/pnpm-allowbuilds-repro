# pnpm `allowBuilds` hashless-key repro (GitHub / codeload dependencies)

Minimal reproduction showing that stock **pnpm 11.12** does not honor a canonical
**hashless** `allowBuilds` entry for a GitHub dependency.

## What's here

- A single dependency on the git-hosted fixture `@pnpm.e2e/prepare-script-works`
  (`github:pnpm-e2e/prepare-script-works`), pinned to commit `55416a9c…`. Its
  `prepare` script writes a `prepare.txt` marker, so the presence of that file is
  the "the build ran" signal.
- `pnpm-workspace.yaml` approves that package's build by its **canonical repository
  URL without the commit hash**:

  ```yaml
  allowBuilds:
    "@pnpm.e2e/prepare-script-works@git+https://github.com/pnpm-e2e/prepare-script-works.git": true
  ```

## The bug

pnpm downloads `github:` dependencies as a **codeload tarball**, so their dep-path
is `…@https://codeload.github.com/<org>/<repo>/tar.gz/<hash>`, not a `git+…` clone
URL. The hashless matching added in pnpm 11.11 (PR #12856) only recognises `git+…`
clone dep-paths, so the key above is silently ignored and the build stays
unapproved — even though it names the correct repository.

## Reproduce

Use an **isolated store** so the git dependency is freshly prepared (a warm store
skips the build gate and hides the bug):

```sh
pnpm install --store-dir /tmp/repro-store
```

With stock pnpm 11.12 the build is not approved:

- Cold store → hard `ERR_PNPM_GIT_DEP_PREPARE_NOT_ALLOWED`.
- Warm store → the softer `ERR_PNPM_IGNORED_BUILDS` "Ignored build scripts" warning.

Either way the `prepare` script does not run:

```sh
find node_modules -name prepare.txt   # empty under stock pnpm 11.12
```

## Expected after the fix

With a pnpm build that normalises codeload tarball dep-paths back to the canonical
`git+https://…/repo.git` key (branch `allow-git-builds-by-codeload-url`), the same
install succeeds and `prepare.txt` is created — one hashless entry works whether
pnpm clones the dependency or downloads it as a tarball.
