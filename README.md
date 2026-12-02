# solidtime-build

Builds the Docker image `ghcr.io/soylent-io/solidtime` from the fork
[soylent-io/solidtime](https://github.com/soylent-io/solidtime) (AGPL-3.0), branch
`soylent/v0.23.0-oidc`: upstream [solidtime](https://github.com/solidtime-io/solidtime)
plus single sign-on through any OpenID Connect provider (e.g. Google). Settings and
provider setup are in the fork's
[`OIDC.md`](https://github.com/soylent-io/solidtime/blob/soylent/v0.23.0-oidc/OIDC.md).

The build adds `public/privacy.html` from this repo, served at `/privacy.html`.

## Build and tags

`.github/workflows/build.yml` checks out the fork at a branch, tag or commit,
copies `public/privacy.html` from here into it, builds amd64 + arm64 from
`docker/prod/Dockerfile` and pushes `ghcr.io/soylent-io/solidtime:<tag>`. Run it by hand:

```bash
# in the fork clone (optional, marks the source):
git tag v0.23.0-oidc.N && git push origin v0.23.0-oidc.N
gh workflow run build.yml -R soylent-io/solidtime-build -f ref=v0.23.0-oidc.N -f tag=0.23.0-oidc.N
gh run watch -R soylent-io/solidtime-build $(gh run list -R soylent-io/solidtime-build -w build.yml -L 1 --json databaseId --jq '.[0].databaseId')
```

`ref` defaults to the branch `soylent/v0.23.0-oidc`. The package is owned by the org and
linked to the fork, so this repo needs write access to it: package settings → **Manage
Actions access** → add `solidtime-build` with role *Write* (one-time).

The package is public, so servers pull it without a login.

### Disabled workflows

No workflow is active in the fork; images are built here. Upstream's `build-public.yml`,
`build-onpremise.yml` and `build-private.yml` also run on tags and fail without
solidtime's secrets; `phpunit-extensions.yml` and `playwright-extensions.yml` need
solidtime's private extension repos. Upstream's CI workflows (`npm-*`, `phpstan`,
`phpunit`, `pint`, `playwright`) are disabled as well.

```bash
for w in build-public build-onpremise build-private phpunit-extensions playwright-extensions \
         npm-build npm-format-check npm-lint npm-test-unit npm-typecheck \
         phpstan phpunit pint playwright; do
  gh workflow disable "$w.yml" -R soylent-io/solidtime
done
```

- GitHub registers a workflow only after its first run. On a new fork, run the command
  after the first push of a branch and a tag, and cancel the upstream runs they start
  (`gh run cancel <id> -R soylent-io/solidtime`).
- Disabling is repo state, not a file change, so it survives rebases. Undo with
  `gh workflow enable <file> -R soylent-io/solidtime`.
- Check the state:
  `gh api repos/soylent-io/solidtime/actions/workflows --jq '.workflows[]|"\(.state)\t\(.path)"'`

## Rebase onto a new solidtime release

```bash
git fetch upstream --tags            # upstream = https://github.com/solidtime-io/solidtime
git checkout -b soylent/vX.Y.Z-oidc soylent/v0.23.0-oidc
git rebase --onto vX.Y.Z v0.23.0
# conflicts, if any: config/app.php, app/Providers/FortifyServiceProvider.php,
#   resources/js/Pages/Auth/Login.vue, .env.example, composer.json/lock
#   (for composer.lock take upstream's, then: composer require laravel/socialite)
php artisan test tests/Feature/OidcLoginTest.php
git tag vX.Y.Z-oidc.1   # then build it as above
```

Patch files, for resolving conflicts: `config/oidc.php`,
`app/Providers/OidcServiceProvider.php`, `app/Http/Controllers/Web/OidcLoginController.php`,
`app/Service/Oidc/*`, `tests/Feature/OidcLoginTest.php`, `OIDC.md`; plus one provider line in `config/app.php`, the `oidcLogin`
login-view prop in `FortifyServiceProvider.php`, the button in `Login.vue`,
`laravel/socialite` in `composer.json`/`composer.lock` and the `OIDC_*` lines in
`.env.example`.
