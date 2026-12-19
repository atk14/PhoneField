# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`atk14/phone-field` is a single-class PHP form field, `PhoneField`, for the [ATK14 Framework](https://www.atk14.net/)'s `atk14/forms` library. It extends `RegexField` to validate and normalize phone numbers, and picks a country-appropriate placeholder/sample number for help text. The entire implementation is `src/phone_field.php`. Supports PHP >=7.1.

## Commands

Install dependencies (dev deps needed to run tests):

```
composer update --dev
```

Run the full test suite:

```
cd test && ../vendor/bin/run_unit_tests
```

Run the single test file explicitly:

```
cd test && ../vendor/bin/run_unit_tests tc_phone_field
```

Run only selected test method(s) (comma-separated for several):

```
cd test && ../vendor/bin/run_unit_tests tc_phone_field.php::test_format_initial_data
cd test && ../vendor/bin/run_unit_tests tc_phone_field.php::test,test__format_by_sample
```

Test runner is `atk14/tester`'s `run_unit_tests`, a PHPUnit-version-agnostic wrapper. CI (`.github/workflows/tests.yml`) runs the full-suite command above across a PHP 7.1–8.5 matrix with `composer update` (unpinned), so changes should not rely on a specific dependency version.

## Architecture

The canonical phone value format internally is `"+<country-code>.<national-number>"` (e.g. `"+420.605123456"`), with a literal `.` separating the dialing code from the subscriber number. User-facing/widget-displayed values use spaces instead (e.g. `"+420 605 123 456"`). Converting between these two representations is the core job of the class, driven by two static lookup tables:

- `$SAMPLE_PHONE_NUMBERS` — ISO-2 country code → a representative formatted phone number (used both as the help-text placeholder and as a spacing *template* for `_format_by_sample()`).
- `$COUNTRY_PHONE_CODES` — the flat list of valid international dialing codes (no `+`), used by `clean()` and `_get_sample_by_phone_number()` to recognize/strip a country prefix from otherwise-ambiguous digit strings.

Key methods and how they fit together:

- `__construct()` — resolves `default_country_code` (accepts an ISO-2 code like `"CZ"`, a bare dialing code like `"421"`, or a `"+420"` form) into a sample number and an initial field value, builds the regex passed to the parent `RegexField` constructor, and substitutes `%sample_phone_number%` into help/error messages. By default the regex accepts any recognized dialing code (`/^\+[1-9][0-9]{0,3}\.[0-9]{6,12}$/`); `default_country_code` only affects prefill/sample text, not what's accepted. The `allowed_country_codes` option (`true` → restrict to `default_country_code` only, or an ISO-2/dialing-code string, or an array of them) narrows the regex's country-code alternation to just those codes, resolved into `$this->allowed_country_codes` (bare digit codes, no `+`). `country_code_resolver` is a no-arg callable, called before the ISO-2/dialing-code normalization, that computes `default_country_code` dynamically (e.g. a GeoIP-by-IP lookup supplied by the caller) instead of a hard-coded value; it's skipped when `default_country_code` was passed explicitly, and its result goes through the normal normalization/fallback logic (including the `allowed_country_codes` mismatch fallback) like any other `default_country_code`. It defaults to `function(){ return PHONE_FIELD_DEFAULT_COUNTRY_CODE; }`, so the no-resolver case is just this default resolver's behavior rather than a special-cased branch.
- `clean($value)` — normalizes raw user input (strips whitespace/`&nbsp;`/dashes, detects bare 9-digit local numbers and prefixes them with the default country code, detects a leading known country code — from the full `$COUNTRY_PHONE_CODES` list, regardless of `allowed_country_codes` — and inserts the `.` separator) before deferring to `RegexField::clean()` for the final regex check, which is where `allowed_country_codes` actually rejects non-matching codes. A value that is *only* a country code (no subscriber number) is treated as empty, not invalid.
- `format_initial_data($phone)` — turns a canonical `"+420.605123456"` value into a spaced display value by chunking the national number into groups of 3 digits; used for widget rendering, not validation.
- `_get_sample_by_phone_number()` / `_format_by_sample()` — a separate, more precise formatter that reuses a matching entry in `$SAMPLE_PHONE_NUMBERS` as a spacing template (so e.g. Czech numbers get the `XXX XXX XXX` grouping from the CZ sample rather than a flat `format_initial_data()` chunking). Falls back to `"$prefix $number"` when the dialing code is known but has no sample, or to the raw input when the dialing code isn't recognized at all.

When adding a new country's sample number, add one entry to `$SAMPLE_PHONE_NUMBERS`; if its dialing code isn't already covered by an existing prefix in `$COUNTRY_PHONE_CODES`, add it there too (codes are stored without `+`, longest-prefix-first behavior relies on PHP's regex alternation trying codes in the array's listed order).

### Tests (`test/`)

- `initialize.php` loads `vendor/autoload.php` and constructs an `HTTPRequest` global required by `atk14/forms`.
- `tc_base.php` defines `TcBase extends TcAtk14Field` (from `atk14/core`), the shared base for phone field tests.
- `tc_phone_field.php` is the only test case; it covers widget rendering/initial values, `format_initial_data()`, country-code normalization in `clean()`, error messages (including the ISO-2 `default_country_code` path), and the sample-based formatting helpers.
