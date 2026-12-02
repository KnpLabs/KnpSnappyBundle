# Changelog

## v1.10.6

* Add Symfony 8 support (see #352)
* Fix service definition (see #354)

Credits go to: @slaubi and @X-Coder264.

## v1.10.5

* Migrate service configuration from XML to PHP (see #350)
* Test against PHP 8.5 (see #349)
* Bump Ubuntu version in CI (see #351)
* Update README (see #347)

Credits go to: @Chris53897.

## v1.10.4

* Fix PHP 8.4 deprecations (see #346)

Credits go to: @Chris53897.

## v1.10.3

* Test against PHP 8.4 (see #343)

Credits go to: @Chris53897.

## v1.10.2

* Fix deprecation in the bundle extension (see #340)

Credits go to: @Chris53897.

## v1.10.1

* Add an optional `fileNameFallBack` argument (see #338)
* Fix CI tests with Symfony 7.1 (see #339)
* Fix CI deprecations (see #337)
* Remove references and examples for unsupported Symfony versions below 5 (see #336)
* Fix installation instructions (see #335)

Credits go to: @JefvdA, @alexpozzi, @Chris53897 and @tacman.

## v1.10.0

* Add Symfony 7 support (see #331)
* Drop support for PHP 7.x
* Drop support for Symfony 3.x and 4.x
* Drop support for psr/log 1
* Test against PHP 8.2 and 8.3 (see #325)

Credits go to: @alexpozzi and @Chris53897.

## v1.9.2

* Fix security advisory GHSA-92rv-4j2h-8mjj (see #326)
* Remove the doctrine/annotations dependency (see #321)
* Warn about the ES6 incompatibility in the docs (see #309)
* Ignore PHPUnit 9 and 10 cache files (see #320)

Credits go to: @alexpozzi, @bruno-ds and @Chris53897.

## v1.9.1

* Fix security advisory GHSA-gq6w-q6wh-jggc (see #317 and #319)
* Test against PHP 8 (see #312)

Credits go to: @garak and @jjfufu.

## v1.9.0

* Add Symfony 6 support (see #301)
* Drop support for PHP 7.2 and 7.3 (see #300)
* Fix deprecations (see #299)

Credits go to: @endroid, @garak and @stephanvierkant.

## v1.8.0

* Move config to the root directory (see #274)
* Update dependencies and improve tests and documentation (see #279)
* Drop support for Symfony 3.4, 4.3 and 5.0 (see #279)
* Fix `.gitattributes` file (see #278)

Credits go to: @garak, @lcouellan and @alexpozzi.

## v1.7.1

* Fix composer deprecation notices #268

Credits go to: @alexpozzi

## v1.7.0

* Add Symfony 5 compatibility
* Drop support for unmaintained Symfony versions 2.7, 2.8, 3.0, 3.1, 3.2, 3.3, 4.0, 4.1 and 4.2

Credits go to: @weaverryan, @zairigimad and @Einenlum

## v1.6.0

* Drop unmaintained PHP versions (5.6 and 7.0, see #230)
* Avoid deprecation warning when using symfony/config > 4.2 (see #229)

Credits go to: @antograssiot and @NiR-. And we thank @garthlord and @Laurent3170 for their docs tweaks.

## v1.5.2

A BC break has been introduced in v1.5.0: the LoggableGenerator has been moved in a new namespace. This is now fixed.

* Fix BC break due to moved LoggableGenerator (#185)
* Adding support for Symfony 4 (#190)

Credits go to: @jzawadzki and @NiR-. Also, thank you @NAYZO, @carusogabriel and @antondachauer for your tweaks in the docs and for updating PHPUnit tests.

## v1.5.1

* Re-put services as public (see #177)

## v1.5

* Add `process_timeout` option (see #110)
* Add `.gitattributes` (see #159)
* Add specialized response classes (see #172)
* Drop support for php v5.3, 5.4, 5.5 and symfony below v2.7 (see #160)
* Upgrade Snappy to its first stable release (see #175)
* Deprecate Loggable decorator in favor of `setLogger` method added to generators (see #175)

Credits go to: @Soullivaneuh, @valdezalbertm, @akovalyov, @garak, @matudelatower, @NiR-.

## v1.4

* Add Symfony 3 support
