# PHPMentorsPageflowerBundle

A pageflow engine for Symfony applications

[![Total Downloads](https://poser.pugx.org/phpmentors/pageflower-bundle/downloads.png)](https://packagist.org/packages/phpmentors/pageflower-bundle)
[![Latest Stable Version](https://poser.pugx.org/phpmentors/pageflower-bundle/v/stable.png)](https://packagist.org/packages/phpmentors/pageflower-bundle)
[![Latest Unstable Version](https://poser.pugx.org/phpmentors/pageflower-bundle/v/unstable.png)](https://packagist.org/packages/phpmentors/pageflower-bundle)

## Features

* Annotation-based page flow definition
* Conversation management
* Access-controlled actions
* Conversation-scoped properties
* User-defined methods to be called immediately after a conversation has started
* Support for multiple browser windows or tabs

## Requirements

* PHP `5.3.9` or greater
* [Doctrine Annotations](http://doctrine-common.readthedocs.org/en/latest/reference/annotations.html) `1.0` or greater
* [Domain Kata](https://github.com/phpmentors-jp/domain-kata/wiki) `1.0.0` or greater
* [Stagehand_FSM](https://github.com/piece/stagehand-fsm/wiki) `2.6.0` or greater
* [Symfony Config component](http://symfony.com/doc/current/components/config/index.html) `2.8.0` or greater
* [Symfony Console component](http://symfony.com/doc/current/components/console/index.html) `2.8.0` or greater
* [Symfony DependencyInjection component](http://symfony.com/doc/current/components/dependency_injection/index.html) `2.8.0` or greater
* [Symfony Form component](http://symfony.com/doc/current/components/form/index.html) `2.8.0` or greater
* [Symfony FrameworkBundle](https://github.com/symfony/FrameworkBundle) `2.8.0` or greater
* [Symfony HttpFoundation component](http://symfony.com/doc/current/components/http_foundation/index.html) `2.8.0` or greater
* [Symfony HttpKernel component](http://symfony.com/doc/current/components/http_kernel/introduction.html) `2.8.0` or greater
* [Symfony Routing component](http://symfony.com/doc/current/components/routing/index.html) `2.8.0` or greater
* [Symfony Security component](http://symfony.com/doc/current/components/security/index.html) `2.8.0` or greater
* [Symfony Validator component](https://github.com/symfony/Validator) `2.8.0` or greater

## Installation

`PHPMentorsPageflowerBundle` can be installed using [Composer](http://getcomposer.org/).

First, add the dependency to `phpmentors/pageflower-bundle` into your `composer.json` file as the following:

Stable version:

```
composer require phpmentors/pageflower-bundle "1.3.*"
```

Development version:

```
composer require phpmentors/pageflower-bundle "~1.4@dev"
```

Second, add `PHPMentorsPageflowerBundle` into your bundles to register in `AppKernel::registerBundles()` as the following:

```php
...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            ...
            new PHPMentors\PageflowerBundle\PHPMentorsPageflowerBundle(),
        );
        ...
```

## Documentation

* [Release Notes](https://github.com/phpmentors-jp/pageflower-bundle/releases)

## Source

### Browse Source Code

[Browse Source Code](https://github.com/phpmentors-jp/pageflower-bundle)

### Git Access

```console
git clone https://github.com/phpmentors-jp/pageflower-bundle.git
```

## Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/phpmentors-jp/pageflower-bundle/issues).

## Copyright

Copyright (c) 2014-2015, 2018 Atsuhiro Kubo, All rights reserved.

## License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
