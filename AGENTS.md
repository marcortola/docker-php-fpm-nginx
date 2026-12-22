# php-fpm-nginx

The PHP-FPM and nginx base image published as `marcortola/php-fpm-nginx:<php>` and
`<php>-debug`: `Dockerfile`, `rootfs/` and `rootfs.debug/`, the weekly rebuild in
`.github/workflows/ci.yml` and the security watch in `.github/scripts/security-watch.sh`. The
README is the reference for tags, the watch and non-root mode; derived images such as
marcortola/docker-php-fpm-nginx-wordpress build on these tags.

## Checks

- `shellcheck -x .github/scripts/*.sh .github/scripts/tests/run.sh .github/scripts/tests/bin/*`
- `.github/scripts/tests/run.sh` (the security watch's fixture tests, with doubles for gh,
  docker and curl).
- CI builds and health-checks every PHP version and target on a pull request; leave that build
  to CI.

## Rules

- A merge to `main` publishes every tag, so a pull request keeps each tag runnable for the
  images and apps built on it.
- Actions stay pinned by full commit SHA with the release as a comment.
- Commit titles follow Conventional Commits.

## Hardening

The image follows version 5.6.0 of the infrastructure hardening playbook
(`marcortola/boilerplates`, `saas/infrastructure/docs/hardening-playbook.md`).
