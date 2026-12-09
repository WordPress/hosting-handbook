# WordPress 6.8 Server Compatibility

The Hosting Team reviews the compatibility between each WordPress release and the server software it runs on: PHP, MySQL / MariaDB and the web server. This page covers **WordPress 6.8**, released on **15 April 2025**.

_This page was first published as a [post on Make Hosting](https://make.wordpress.org/hosting/2025/04/16/wordpress-6-8-server-compatibility/) on 16 April 2025. The content was copied to the handbook so it stays with the other version pages. The versions below describe the software landscape as it stood at the 6.8 release date, not today._

Previous compatibility articles:

- [WordPress 6.7 Server Compatibility](https://make.wordpress.org/hosting/2024/11/05/wordpress-6-7-server-compatibility/)
- [WordPress 6.6 Server Compatibility](https://make.wordpress.org/hosting/2024/07/10/wordpress-6-6-server-compatibility/)
- [WordPress 6.5 Server Compatibility](https://make.wordpress.org/hosting/2024/03/20/wordpress-6-5-server-compatibility/)
- [WordPress 6.4 Server Compatibility](https://make.wordpress.org/hosting/2023/11/02/wordpress-6-4-server-compatibility/)
- [WordPress 6.3 Server Compatibility](https://make.wordpress.org/hosting/2023/08/03/wordpress-6-3-server-compatibility/)

This page focuses on new installations and on the best strategy for upgrading. It is not a discussion of how far backward compatibility reaches.

## Hosting Team recommendations

For a new WordPress 6.8 installation, the recommended minimum versions are:

- **PHP**: 8.2.x, 8.3.x
- **MySQL**: 8.0.x, 8.4.x
- **MariaDB**: 10.11.x, 11.4.x

These recommendations are for **new installations**. They favour the most recent compatible versions rather than the oldest ones that still work.

### Where do the recommendations come from?

The Hosting Team reviewed a variety of configurations and options and concluded that these are the best ones. They may differ from the global recommendations.

## WordPress server requirements

WordPress supports older software for backward compatibility, so a newer, more stable version being available does not mean WordPress recommends it. The absolute minimums for WordPress 6.8 are:

- **PHP**: 7.2.24+
- **MySQL**: 5.5.5+
- **MariaDB**: 5.5.5+

The full requirements are documented on the [WordPress Requirements page](https://wordpress.org/about/requirements/).

## WordPress compatibility at the time of release

The following versions were available as of 15 April 2025. Only stable or security-maintained versions are listed, plus release candidates for information.

- **PHP**: 8.1 (Security Support), 8.2 (Active Support), 8.3 (Active Support), 8.4 (release candidate)
- **MySQL**: 8.0 (LTS), 8.4 (LTS), 9.1
- **MariaDB**: 10.5 (LTS), 10.6 (LTS), 10.11 (LTS), 11.4 (LTS), 11.5
- **Apache HTTPD**: 2.4
- **nginx**: 1.26, 1.27
- **LiteSpeed Web Server Enterprise**: 6.2.x, 6.3.x
- **OpenLiteSpeed**: 1.7.x, 1.8.x

See [WordPress Compatibility](https://make.wordpress.org/hosting/handbook/compatibility/) for the matrix across all releases.

## WordPress and PHP

PHP is the language WordPress is written in, and keeping it current matters for both security and performance.

**WordPress 6.8 is fully compatible with PHP 7.2 (1), 7.3 (1), 7.4 (1), 8.0 (1), 8.1, 8.2, 8.3 and 8.4.**

_(1) These PHP versions are end-of-life and are supported by WordPress for backward compatibility only. Use of supported PHP versions is strongly recommended._

Verify against the Core team's [PHP Compatibility and WordPress Versions](https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/) reference.

The Core team retired the ["compatible with exceptions" label in April 2025](https://make.wordpress.org/core/2025/04/09/php-8-support-clarification/) and the ["beta support" label in May 2026](https://make.wordpress.org/core/2026/05/22/php-support-clarification-2026/). Both labels were removed retroactively from all WordPress versions. The original post described PHP 8.3 and 8.4 as "beta compatible" for 6.8. Core now lists both as fully compatible, as of July 2025 for PHP 8.3 and May 2026 for PHP 8.4.

You can find all the WordPress development tickets related to PHP with a [Trac PHP search](https://core.trac.wordpress.org/query?status=accepted&status=assigned&status=closed&status=new&status=reopened&status=reviewing&keywords=~php&keywords=~php80&keywords=~php81&keywords=~php82&keywords=~php83&keywords=~php84&milestone=6.8&group=resolution&col=id&col=summary&col=owner&col=type&col=priority&col=component&col=version&order=priority).

## Related tickets

### PHP 8.3

- [#59231](https://core.trac.wordpress.org/ticket/59231): Prepare for PHP 8.3. _NOTE: Closed / Fixed._
- [#59232](https://core.trac.wordpress.org/ticket/59232): Introduce `#[Override]` attribute to mark overloaded methods. _NOTE: Has a patch, but moved to Future Release._
- [#59233](https://core.trac.wordpress.org/ticket/59233): Improve error handling for `unserialize()`. `maybe_unserialize()` could still be confronted by data with trailing bytes. _NOTE: Moved to Future Release._

### PHP 8.4

- [#62061](https://core.trac.wordpress.org/ticket/62061): Prepare for PHP 8.4. _NOTE: Closed / Fixed._

### Other PHP related tickets

- [#51525](https://core.trac.wordpress.org/ticket/51525): Add new functions `apply_filters_single_type()` and `apply_filters_ref_array_single_type()`. _NOTE: Moved to Future Release._
- [#54183](https://core.trac.wordpress.org/ticket/54183): Tests: decide on how to handle deprecations in PHPUnit. _NOTE: Moved to Future Release._
- [#54537](https://core.trac.wordpress.org/ticket/54537): Tests: Enable PHP version check once PHP 8.0 compatibility is achieved. _NOTE: Moved to Future Release._
- [#58874](https://core.trac.wordpress.org/ticket/58874): Code Modernization: Consider using the null coalescing operator. _NOTE: Moved to Future Release._
- [#59234](https://core.trac.wordpress.org/ticket/59234): Introduce a `wp_json_decode()` function, including validation when available. _NOTE: Closed and will not be moving forward._

## Upgrading WordPress

For step-by-step upgrade paths from any older WordPress version, see [Upgrading WordPress](https://make.wordpress.org/hosting/handbook/upgrading/) in the Hosting Team handbook.

---

_Questions or corrections? Leave a comment below, or find us in the [#hosting channel](https://wordpress.slack.com/archives/hosting/) of the [WordPress Slack](https://make.wordpress.org/chat/)._

_Page contents were AI assisted._
