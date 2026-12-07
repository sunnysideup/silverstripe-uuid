# Breaking changes: 5 -> main

Compared: `5` (58c976d) -> `main` (c7fb841), generated 2026-12-07.

## Summary

The module namespace was corrected from `Sunnysideup\UUDI` to `Sunnysideup\UUID`, and the module now requires Silverstripe framework ^6.3.10 only.

## Breaking changes

### PHP

- Namespace renamed from `Sunnysideup\UUDI` to `Sunnysideup\UUID` (the typo was fixed). Affected classes:
  - `Sunnysideup\UUDI\Api\HashCreator` is now `Sunnysideup\UUID\Api\HashCreator`.
  - `Sunnysideup\UUDI\Extensions\UUIDExtension` is now `Sunnysideup\UUID\Extensions\UUIDExtension`.
  - What breaks: any `use` statement, class reference, `Injector` call or `Config::inst()->get()` using the old names. Extension registrations in YAML (e.g. `SiteTree: extensions: - Sunnysideup\UUDI\Extensions\UUIDExtension`) and config for `HashCreator` (e.g. `always_require_uuid`) stop applying.
  - Fix: search and replace `Sunnysideup\UUDI` with `Sunnysideup\UUID` in your PHP and YAML. Database column names are not affected by this change, but `DataObject` table or extension class lookups that include the old class name (e.g. versioned or cached data keyed by class name) may need a `dev/build?flush`.
- `HashCreator::CHARS` is now a typed constant (`const string`). It is private, so there is no effect on normal use; the typed constant requires PHP 8.3 (see Composer).
- `UUIDExtension` CMS field: the "Hash Public UUID" checkbox now actually calls `performDisabledTransformation()` (previously the method name was accessed as a property and had no effect). The field now appears disabled/read-only in the CMS (behaviour change).

### Configuration

- The commented-out example in `_config/config.yml` was renamed from `Sunnysideup\UUDI\Api\HashCreator` to `Sunnysideup\UUID\Api\HashCreator`. If you set `always_require_uuid` in your own config, change the class key to `Sunnysideup\UUID\Api\HashCreator`, otherwise it is ignored.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 sites can no longer install this branch; upgrade to Silverstripe 6 first. The typed constant also implies PHP 8.3+ (unconfirmed, not declared in composer.json).
