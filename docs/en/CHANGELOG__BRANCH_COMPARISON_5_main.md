# Breaking changes: 5 -> main

Compared: `5` (1b2a135) -> `main` (c59a0af), generated 2026-12-07.

## Summary

This recipe now requires Silverstripe framework 6 and admin 3, and all bundled sunnysideup modules switch from `5.x-dev` to `dev-main`. Only `composer.json` changed in a meaningful way.

## Breaking changes

### Composer

- `silverstripe/framework` raised from `^5.0` to `^6.3.10`. Sites on Silverstripe 5 cannot install this branch; upgrade to Silverstripe 6 first.
- `silverstripe/admin` raised from `^2.0` to `^3.0` (major version jump, matches Silverstripe 6).
- All bundled modules changed from `5.x-dev` to `dev-main`: `silverstripe-garbage-collector`, `silverstripe-unused-file-report`, `assets_overview`, `remove-orphaned-elementals`, `cleanup-tables`, `database-share-clean-up`, `dataintegritytests`, `delete-all-tables`, `templateoverview`, `resize-all-images`, `version-pruner`, `silverstripe-artefactcleaner`. You will now get their `main` branches, which may contain their own breaking changes. Projects with `minimum-stability` stricter than `dev` or with conflicting constraints on these modules (for example `5.x-dev`) need to update them.
- The `require-dev` section was removed: `silverleague/ideannotator`, `phpunit/phpunit` (^9.6), `squizlabs/php_codesniffer` (^3.7), `silverstripe/standards` (^1) and `phpstan/extension-installer` (^1.3). Anyone relying on this recipe to provide these dev tools must require them directly.
