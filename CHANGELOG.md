# Change Log
All notable changes to PhoneField will be documented in this file.

## [Unreleased]

## [1.2] - 2026-12-19

* 231c987 - Added `country_code_resolver` option to compute `default_country_code` dynamically (e.g. by the visitor's IP via GeoIP)

## [1.1.18] - 2026-12-18

* 7a31e82 - SI hint improved

## [1.1.17] - 2026-12-13

* 8c84902 - Added `allowed_country_codes` option to restrict accepted phone numbers to specific countries
* 3615515 - Fixed mismatched sample/help text when default_country_code is not in allowed_country_codes

## [1.1.16] - 2026-06-02

* d109c26 - Added sample phone number for Iran (IR)

## [1.1.15] - 2026-04-22

* d2fa5ac - The package is compatible with PHP>=7.1

## [1.1.14] - 2026-04-22

* aba03d1 - Added sample phone numbers for BR
* 236fcef - Added sample phone numbers for Ireland (IE)

## [1.1.13] - 2025-11-30

* c6ba3f0 - Added new methodis `PhoneField::_get_sample_by_phone_number()` and `PhoneField::_format_by_sample()`

## [1.1.12] - 2025-11-17

* ff1cf1e - The PhoneField::format_initial_data() formats NULL as the prefix of the default country
* 3caad34 - PhoneField is now compatible with PHP>=7.0

## [1.1.11] - 2024-11-11

* a3e116c - Added sample phone numbers for GE, GR and SE
* f5183b5 - Added sample phone number for SG

## [1.1.10] - 2024-10-30

* b62eb3f - PHP8.3 issue

## [1.1.9] - 2024-08-13

* aed277b - Added sample phone number for ES

## [1.1.8] - 2024-05-15

* 79735fe - Added sample phone number for IT

## [1.1.7] - 2024-05-13

* minor fix

## [1.1.6] - 2023-08-08

* c165a17 - Added sample phone number for France

## [1.1.5] - 2023-08-08

* de10059 - Added sample phone number for Netherlands

## [1.1.4] - 2023-08-08

* 040fc57 - Added Belgium sample phone

## [1.1.3] - 2023-08-07

* b22735d - An ISO-2 country code can be set to the option default_country_code
* c3483cb - It is required PHP>=5.6.0

## [1.1.2] - 2023-01-04

* 4a3cb92 - PHP8.1 issue

## [1.1.1] - 2022-06-01

* 901e394 - Defined constants PHONE_FIELD_DEFAULT_COUNTRY_CODE and PHONE_FIELD_SAMPLE_PHONE_NUMBER

## [1.1] - 2020-03-16

- By default, the initial value is default_country_code
- Better error messages
- Pretty formatting of the initial value

## [1.0] - 2018-07-16
