# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

1.0.4 is released (tag `1.0.4`): on PHP older than 8.1 the plugin turns itself off with a Dashboard notice instead of a fatal. No local site links the plugin, so it had no smoke test.

1.0.3 moved the plugin updater to version 6.0 and added `Requires PHP: 8.1` and the fleet pass (exclusion list, PHPStan level 5 with a 19-error baseline, platform pinned to 8.1). The three old GitHub Releases were deleted, but their tags were kept, so the updater now follows tags, matching the fleet rule for free plugins. Sites on 1.0.2 update themselves from the tag, so no push is needed. Smoke-tested on a local copy before release: the plugins page and editor loaded without errors, and the eight block patterns were byte-identical to 1.0.2.

## Next

- Inactive old copies (0.1.0 and 1.0.1) sit on a few sites. Deleting them is Mike's call.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite, no npm build. PHPStan is the only automated check besides the guard.
- The Dappier integration calls classes and functions from the optional Dappier plugin (`Dappier_AskAi`, `dappier_get_option`). They are in the PHPStan baseline, not stubbed.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
