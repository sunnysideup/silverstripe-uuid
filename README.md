# Silverstripe uuid module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-uuid.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-uuid)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-uuid/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-uuid/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-uuid/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-uuid?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/uuid/version)](https://packagist.org/packages/sunnysideup/uuid)
[![License](https://poser.pugx.org/sunnysideup/uuid/license)](https://packagist.org/packages/sunnysideup/uuid)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/uuid/d/monthly)](https://packagist.org/packages/sunnysideup/uuid)


## TL;DR

You can add the Extension to any dataobject and this will give it a globally unique hash (UUID).

### Important

Because we are using upper and lower case letters, the UUID is case sensitive.

By default, Mysql is NOT case casensitive, so you need to make sure that you use a case sensitive filtering for the UUID field.

This is how you do that:

```php
$match = MyObject::get()->filter(['UUID:case' => 'sensitiveCode'])->first();
```

### config.yml

```yml
MyDataObject:
    extensions:
        - Sunnysideup\UUID\Extensions\UUIDExtension
    always_require_uuid: true

# or ...

MyPage:
    extensions:
        - Sunnysideup\UUID\Extensions\UUIDExtension
```

Now your dataobject has two extra fields: `UUID` and `PublicUUID`.

`UUID` is 65 characters long and is extremely likely to be unique.
`PublicUUID` is only 12 characters long (so it might not be unique!)

### customisation

You can use the following methods in your dataobject wit the `UUIDExtension` to customise the CMS:

- `ShowUUIDInCMS` - returns a boolean - show the fields in the CMS
- `UUIDTabInCMS` - returns a string - e.g. 'Root.Security'


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/uuid
```

### Configuration



In the `_config` folder you will find the `uuid.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `uuid.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
