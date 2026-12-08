# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.0.2 is the last release. `develop` carries unreleased work: PUC 6.0, deployable-guard 1.2.0, `Requires PHP: 8.1`, and the fleet "current and consistent" pass (fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline of 19 errors, `config.platform.php` pinned to 8.1, `mai-sites.json` gitignored).

## Next

- Release from the Group B walk (fleet plan, "Releases after the pass"), when Mike approves it. Add the CHANGES.md entry then.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-ai-pack` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-ai-pack check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite, no npm build. PHPStan is the only automated check besides the guard.
- The Dappier integration calls classes and functions from the optional Dappier plugin (`Dappier_AskAi`, `dappier_get_option`). They are in the PHPStan baseline, not stubbed.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
