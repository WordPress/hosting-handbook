# WordPress 6.9 Server Compatibility

The Hosting Team reviews the compatibility between each WordPress release and the server software it runs on: PHP, MySQL / MariaDB and the web server. This post covers **WordPress 6.9**, released on **2 December 2025**.

_This page was first published as the [WordPress 6.9 Server Compatibility](https://make.wordpress.org/hosting/2026/05/27/wordpress-6-9-server-compatibility/) post on 27 May 2026, after the release. The versions below describe the software that was available on the 6.9 release date, checked against the upstream projects and the `6.9.0` tag of WordPress. Hosts running 6.9 today should also read the [WordPress 7.0 Server Compatibility](https://make.wordpress.org/hosting/handbook/compatibility/version/7-0/) post._

Previous compatibility articles:

- [WordPress 6.8 Server Compatibility](https://make.wordpress.org/hosting/2025/04/16/wordpress-6-8-server-compatibility/)
- [WordPress 6.7 Server Compatibility](https://make.wordpress.org/hosting/2024/11/05/wordpress-6-7-server-compatibility/)
- [WordPress 6.6 Server Compatibility](https://make.wordpress.org/hosting/2024/07/10/wordpress-6-6-server-compatibility/)
- [WordPress 6.5 PHP Compatibility](https://make.wordpress.org/hosting/2024/04/05/wordpress-6-5-php-compatibility/)
- [WordPress 6.4 PHP Compatibility](https://make.wordpress.org/hosting/2023/11/16/wordpress-6-4-php-compatibility/)
- [WordPress 6.3 PHP Compatibility](https://make.wordpress.org/hosting/2023/10/11/wordpress-6-3-php-compatibility/)

This post focuses on new installations and on the best strategy for upgrading. It is not a discussion of how far backward compatibility reaches.

## Hosting Team recommendations

For a new WordPress 6.9 installation, the recommended minimum versions are:

- **PHP**: 8.3.x, 8.4.x
- **MySQL**: 8.0.x, 8.4.x
- **MariaDB**: 10.11.x, 11.4.x

These recommendations are for **new installations**. They may differ from the general recommendations on the [WordPress Requirements page](https://wordpress.org/about/requirements/). Use the latest compatible versions on new installations, rather than setting up new sites on old PHP and database versions.

### Where do the recommendations come from?

The Hosting Team reviewed a variety of modern hosting configurations, the PHP lifecycle, the maturity of each database engine, and the compatibility work done in WordPress Core. Based on this review, these versions give the most stable and forward-looking environment for WordPress 6.9.

## WordPress server requirements

WordPress supports older software for backward compatibility. The absolute minimums for WordPress 6.9 are:

- **PHP**: 7.2.24+
- **MySQL**: 5.5.5+
- **MariaDB**: 5.5.5+

These are the `$required_php_version` and `$required_mysql_version` values in `src/wp-includes/version.php` at the `6.9.0` tag. Core has one database minimum and checks it against the version string the server reports, MariaDB included. WordPress 7.0 later raised the minimum PHP version to 7.4.

Read more in [WordPress Compatibility](https://make.wordpress.org/hosting/handbook/compatibility/#wordpress-php-mysql-mariadb-versions).

## WordPress compatibility at the time of release

The following versions were available and receiving security support on 2 December 2025.

### PHP

Version | Status at release | End of life
---- | ---- | ----
PHP 8.5 | Active Support | 2029-12-31
PHP 8.4 | Active Support | 2028-12-31
PHP 8.3 | Active Support | 2027-12-31
PHP 8.2 | Security Support | 2026-12-31
PHP 8.1 | Security Support | 2025-12-31

PHP 8.5 was released on 20 November 2025, less than two weeks before WordPress 6.9. PHP 8.1 reached end of life four weeks after the release, and PHP 8.3 moved to security-only support on the same day.

### MySQL

Version | Type | End of life
---- | ---- | ----
MySQL 9.5 | Innovation | 2026-01-20
MySQL 8.4 | LTS | 2032-04-30
MySQL 8.0 | LTS | 2026-04-30

MySQL 9.5 was supported only until the next Innovation release. MySQL 8.0 was in its last months of support.

### MariaDB

Version | Type | End of life
---- | ---- | ----
MariaDB 12.1 | Rolling | 2026-02-13
MariaDB 11.8 | LTS | 2028-06-04
MariaDB 11.4 | LTS | 2029-05-29
MariaDB 10.11 | LTS | 2028-02-16
MariaDB 10.6 | LTS | 2026-07-06

MariaDB 12.1 was released on 18 November 2025 and replaced 12.0, which reached end of life the same day.

### Web servers

The versions below were current and receiving fixes on 2 December 2025.

Software | Version at release | Released
---- | ---- | ----
Apache HTTPD | 2.4.65 | 2025-07-23
nginx | 1.28.0 (stable) / 1.29.3 (mainline) | 2025-04-23 / 2025-10-28
Angie | 1.10.3 | 2025-11-13
LiteSpeed Web Server | 6.3.4 | 2025-08-01
OpenLiteSpeed | 1.8.4.1 | 2025-08-01

The nginx 1.26 and 1.27 branches were no longer maintained by then: 1.28 replaced 1.26 as the stable branch in April 2025, and 1.29 replaced 1.27 as the mainline in June 2025. Apache HTTPD 2.4.66 was released two days after WordPress 6.9.

## WordPress and PHP

PHP is the language WordPress is written in, and keeping it current matters for both security and performance.

**WordPress 6.9 is fully compatible with PHP 7.2 (1), 7.3 (1), 7.4 (1), 8.0 (1), 8.1, 8.2, 8.3, 8.4 and 8.5.**

_(1) These PHP versions were end-of-life at the 6.9 release and are supported by WordPress for backward compatibility only. Use of supported PHP versions is strongly recommended._

When 6.9 was released, Core listed PHP 8.4 and 8.5 as "beta support". The Core team retired the ["beta support" label in May 2026](https://make.wordpress.org/core/2026/05/22/php-support-clarification-2026/) and removed it retroactively from all versions, so Core's [PHP compatibility table](https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/) now lists WordPress 6.9 as fully supporting PHP 7.2 to 8.5. WordPress 6.9 is tested against all of these versions.

To explore the WordPress development tickets related to PHP in this release, see the [Trac PHP search](https://core.trac.wordpress.org/query?status=accepted&status=assigned&status=closed&status=new&status=reopened&status=reviewing&keywords=~php80&keywords=~php81&keywords=~php82&keywords=~php83&keywords=~php84&keywords=~php85&milestone=6.9&group=resolution&col=id&col=summary&col=owner&col=type&col=priority&col=component&col=version&order=priority).

## Related tickets

Ticket statuses are as given in the 6.9 post, except where noted.

PHP version support:

- [#62061](https://core.trac.wordpress.org/ticket/62061): Prepare for PHP 8.4. _NOTE: Closed / Fixed._
- [#63061](https://core.trac.wordpress.org/ticket/63061): Prepare for PHP 8.5. _NOTE: Closed / Fixed._

Other PHP tickets:

- [#51525](https://core.trac.wordpress.org/ticket/51525): Add new functions `apply_filters_single_type()` and `apply_filters_ref_array_single_type()`. _NOTE: Moved to Future Release._
- [#54183](https://core.trac.wordpress.org/ticket/54183): Tests: decide on how to handle deprecations in PHPUnit. _NOTE: Moved to Future Release._
- [#54537](https://core.trac.wordpress.org/ticket/54537): Tests: Enable PHP version check once PHP 8.0 compatibility is achieved. _NOTE: Moved to Future Release._
- [#58874](https://core.trac.wordpress.org/ticket/58874): Code Modernization: Consider using the null coalescing operator. _NOTE: Moved to Future Release. It was fixed in WordPress 7.0, after the minimum PHP version was raised to 7.4._
- [#59234](https://core.trac.wordpress.org/ticket/59234): Introduce a `wp_json_decode()` function, including validation when available. _NOTE: Closed, not moving forward._

## Further reading

- [WordPress 6.9 "Gene"](https://wordpress.org/news/2025/12/gene/), the release announcement.
- The [WordPress 6.9 Field Guide](https://make.wordpress.org/core/2025/11/25/wordpress-6-9-field-guide/) lists the technical changes in this release.
- [Hosts, Are You Ready for WordPress 6.9?](https://make.wordpress.org/hosting/2025/12/01/hosts-are-you-ready-for-wordpress-6-9/) covers the changes in 6.9 that may affect hosts and support teams.

## Upgrading WordPress

For step-by-step upgrade paths from any older WordPress version, see [Upgrading WordPress](https://make.wordpress.org/hosting/handbook/upgrading/) in the Hosting Team handbook.

---

_Questions or corrections? Find us in the [#hosting channel](https://wordpress.slack.com/archives/hosting/) of the [WordPress Slack](https://make.wordpress.org/chat/)._

_Page contents were AI assisted._
