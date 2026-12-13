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

License
-------

PhoneField is free software distributed [under the terms of the MIT license](http://www.opensource.org/licenses/mit-license)

[//]: # ( vim: set ts=2 et: )
