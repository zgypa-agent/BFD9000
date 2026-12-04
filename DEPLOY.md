# Build and publish a BFD9000 release

A push to `main` builds the `staging` image. A push to `develop` builds the `develop`
image. To publish a production image, push a Git tag such as `vX.Y.Z` to
`bolton-brush/BFD9000`. The [publish workflow](.github/workflows/publish-ghcr.yml) uses
that tag to publish `ghcr.io/bolton-brush/bfd9000/web:X.Y.Z` (without the `v`). Merging
a pull request or changing `bfd9000_web/VERSION` does not create the Git tag.

## Prepare and merge a release pull request

1. Choose the release version. Start a release branch from `develop`, or start a
   production hotfix branch from `main`. Git Flow is not required for this procedure.
1. Set `bfd9000_web/VERSION` to `X.Y.Z` without the `v`, and add the release notes to
   `CHANGES.md`.
1. Run `nix flake check --keep-going`. Run `make build-test-docker`, then
   `make run-test-docker`. Open <https://localhost:4430/bfd9000/> through the local
   Caddy proxy to check that the GUI works and shows the release version.
1. Open a pull request against upstream `main` and merge it after checks pass.

## Tag and publish the release

From the BFD9000 clone, verify that `git remote get-url --push --all origin` lists only
the upstream `bolton-brush/BFD9000` repository, not a fork. Fetch upstream `main`:

```sh
git fetch --no-tags origin +refs/heads/main:refs/remotes/origin/main
```

Identify the exact commit that landed on `main` for the release. For a merge or squash
PR, use the resulting commit shown on GitHub. For a rebase merge, use the last replayed
release commit on `main`. Do not use the pull request branch tip or the later `develop`
version bump.

Replace `X.Y.Z` and `RELEASE_COMMIT` below with the release version and exact commit
SHA. Run both checks before creating the tag. Stop if the commit is not on upstream
`main` or if the version file does not print `X.Y.Z`.

```sh
git merge-base --is-ancestor RELEASE_COMMIT refs/remotes/origin/main &&
  git show RELEASE_COMMIT:bfd9000_web/VERSION
```

Create a lightweight tag. The current workflow can fail to fetch an annotated tag
because the checkout step already created a local tag pointing directly to the commit.
If the release tag already exists, skip creation and verify its target; do not move or
overwrite a published tag.

```sh
git tag --no-annotate --no-sign vX.Y.Z RELEASE_COMMIT
git rev-list -n 1 vX.Y.Z
```

Confirm the printed SHA matches the release commit, then push only that tag:

```sh
git push --no-follow-tags origin refs/tags/vX.Y.Z
```

In
[GitHub Actions](https://github.com/bolton-brush/BFD9000/actions/workflows/publish-ghcr.yml),
wait for **Publish Docker image to GHCR** on `vX.Y.Z` to succeed. Confirm the publish
log shows `ghcr.io/bolton-brush/bfd9000/web:X.Y.Z` was pushed before updating Wingate. A
successful `main` run is not a production release. The image publish does not update
Wingate; production configuration lives in
[wingate.docker-configs](https://github.com/bolton-brush/wingate.docker-configs).

## Bring the release back into develop

Merge `main` back into `develop` to carry the release or hotfix changes forward. Bump
`bfd9000_web/VERSION` on `develop` to the next patch version with `-dev` (for example,
`0.2.3` becomes `0.2.4-dev`) and push the update or merge it through a pull request
targeting `develop`.
