PhoneField
==========

[![Tests](https://github.com/atk14/PhoneField/actions/workflows/tests.yml/badge.svg)](https://github.com/atk14/PhoneField/actions/workflows/tests.yml)

ATK14 form field for entering phone numbers.

Installation
------------

Just use the Composer:

    cd path/to/your/atk14/project/
    composer require atk14/phone-field dev-master

Optionaly you can link the field source file to the regular location

    cd path/to/your/atk14/project/
    ln -s ../../vendor/atk14/phone-field/src/phone_field.php app/fields/phone_field.php

Usage
-----

    <?php
    // file: app/forms/users/create_new_form.php
    class CreateNewForm extends ApplicationForm {

      function set_up(){
        // ...

        $this->add_field("phone", new PhoneField([
          "label" => "Phone",
          "default_country_code" => "CZ", // "CZ", "SK", "AT", "PL"... or "+420"
          // "sample_phone_number" => "+420 777 123 456",
          // "help_text" => "Enter phone number in format %sample_phone_number%"
          // "allowed_country_codes" => true, // restrict to the "default_country_code" only
          // "allowed_country_codes" => "SI", // restrict to Slovenian numbers only
          // "allowed_country_codes" => ["SI","HR"], // restrict to Slovenian or Croatian numbers
          // "country_code_resolver" => function(){ return my_geoip_lookup_by_ip($request->getRemoteAddr()); },
        ]));

        // ...
      }
    }

By default `PhoneField` accepts a phone number with any recognized country
code, `default_country_code` only controls the prefill value and the sample
number shown in the help/error texts. Set `allowed_country_codes` to restrict
which country code(s) are actually accepted - it takes `true` (only
`default_country_code`), a single ISO-2 code or `+`-prefixed dialing code, or
an array of them.

Pass `country_code_resolver` to compute `default_country_code`
dynamically instead of hard-coding it - e.g. to prefill the country based on
the visitor's IP address via a GeoIP lookup of your choice. It's a callable
taking no arguments and returning the same formats `default_country_code`
accepts (ISO-2 code, bare dialing code or `+`-prefixed one), or a falsy value
to fall back to the `default_country_code` option/`PHONE_FIELD_DEFAULT_COUNTRY_CODE`
default. It's ignored when `default_country_code` is explicitly passed.
`PhoneField` has no opinion on how you determine the IP or perform the
lookup - that's entirely up to the resolver callback. By default it's
`function(){ return PHONE_FIELD_DEFAULT_COUNTRY_CODE; }`, i.e. the same
constant used otherwise.

License
-------

PhoneField is free software distributed [under the terms of the MIT license](http://www.opensource.org/licenses/mit-license)

[//]: # ( vim: set ts=2 et: )
