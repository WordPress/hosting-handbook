# Tests

To improve compatibility with WordPress, the WordPress Hosting Team provides tools for hosting companies to run the WordPress automated tests on their infrastructure to improve compatibility with WordPress. These results can be published on the [Host Test Result information page](https://make.wordpress.org/hosting/test-results/), to communicate their compatibility status with the WordPress community.

It consists of two tools: the Runner is the part that runs core's PHPUnit tests on a host and optionally [sends the information to the results page](https://make.wordpress.org/hosting/test-results/); and the Reporter, which is the plugin that [works on the hosting page](https://make.wordpress.org/hosting/) and shows the results.

## What is it

### Runner

Hosting companies can have millions of websites hosted with WordPress, so it's important to make sure their configuration is as compatible as possible with the software.

To verify this compatibility, the WordPress Community provides a series of [PHPUnit](https://phpunit.de/) tests with which to check the operation of WordPress in any environment.

### Reporter

The Runner tests generate a report with the test results related to a bot user associated with a web host, and this captures and displays those test results at the [Host Test Result](https://make.wordpress.org/hosting/test-results/) page.

## Try the PHPUnit Test Runner

### What's the phpunit-test-runner

The [phpunit-test-runner](https://github.com/WordPress/phpunit-test-runner) is a tool designed to make it easier for hosting companies to run the WordPress project's automated tests.

There is [full documentation about this tool](https://make.wordpress.org/hosting/test-results-getting-started/). Also, if you want, you can make your test results appear in the [Host Test Results page](https://make.wordpress.org/hosting/test-results/) of WordPress.

The tool can be run manually or through an automated system like Travis. The purpose of this document is to show how to run the tests manually to illustrate how it works.

### Requirements

To use the Runner, the following is required:
* A server / hosting (infrastructure) with the usual configuration you have.
* A database where you can test (it will be created and destroyed several times)
* NodeJS 24.x / npm 11.x (WordPress trunk requires Node.js 24.18 or later and npm 11.16 or later, and `npm install` fails on older versions)

#### NodeJS installation

If you are using Debian / Ubuntu, install or update NodeJS with this command:

```
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt -y install nodejs
node -v
npm -v
```

If you are using RHEL / CentOS, install or update NodeJS with this command:

```
curl -fsSL https://rpm.nodesource.com/setup_24.x | sudo -E bash -
sudo yum install -y nodejs
node -v
npm -v
```

### Preparing the server

Besides Node.js, the Runner needs these tools on the server:
* PHP on the command line, in a version that WordPress supports and with the extensions WordPress needs (at least `mysqli`)
* Git, to download WordPress and the Runner
* rsync, which the Runner uses to collect the test results, also when the tests run on the same server
* [Composer](https://getcomposer.org/). If it is not installed, the Runner downloads it with `wget`

The server also needs outgoing HTTPS access to `github.com`, `ghcr.io` (the WordPress build downloads Gutenberg from the GitHub Container Registry), `registry.npmjs.org` and `repo.packagist.org`. If the server is behind a firewall with an allowlist, add these hosts.

Run the tests with a dedicated system user, not as `root`. This keeps the files, the cron job and the logs of the Runner separated from the rest of the server. The examples in this document use a user called `wptestrunner`.

```bash
sudo useradd --create-home --shell /bin/bash wptestrunner
```

Create a database and a database user that are only used for the tests. The Runner creates and deletes tables in this database on every run, so never point it to a database that holds real data.

```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY '__PASSWORD__';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
```

Check that the new user can connect before continuing.

```bash
mysql -u wordpress -p wordpress -e "SELECT VERSION();"
```

### Installing the Runner

First, download the software. This example uses the `/home/wptestrunner/` folder, but set it to the best for this environment.

```bash
cd /home/wptestrunner/
git clone https://github.com/WordPress/phpunit-test-runner.git
cd phpunit-test-runner/
```
The next step will be to configure the environment. To do this, make a copy of the example file and then configure it.

```bash
cp .env.default .env
vim .env
```

[tip]The Runner also includes two [host tools](https://github.com/WordPress/phpunit-test-runner/tree/master/host-tools): `host-tools/setup.sh` creates `.env` with prompts and tests the database connection, and `host-tools/testrunner.sh` runs the full cycle (update, prepare, test, report and cleanup) in one step, with overlap protection, so cron can call it instead of a script of your own. The manual steps below show what they do.[/tip]

The content (in summary form) can be something like this:

```bash
# Path to the directory where files can be prepared before being delivered to the environment.
export WPT_PREPARE_DIR=/home/wptestrunner/wordpress

# Path to the directory where the `wordpress-develop` repository can be copied, and from which tests can be run. When running tests in the same environment, set WPT_TEST_DIR to WPT_PREPARE_DIR
export WPT_TEST_DIR=$WPT_PREPARE_DIR

# API key to authenticate with the reporting service in 'username:password' format. Check the "Creating your bot" section on how to get your authentication.
export WPT_REPORT_API_KEY=
#export WPT_REPORT_API_KEY=examplehostingcompanybot:XXXX XXXX XXXX XXXX

# (Optionally) define an alternate reporting URL
export WPT_REPORT_URL=

# Credentials for a database that can be written to and reset. WARNING!!! This database will be destroyed between tests. Only use safe database credentials.
export WPT_DB_NAME=wordpress
export WPT_DB_USER=wordpress
export WPT_DB_PASSWORD=__PASSWORD__
export WPT_DB_HOST=localhost

# (Optionally) set a custom table prefix to permit concurrency against the same database.
export WPT_TABLE_PREFIX=${WPT_TABLE_PREFIX-wptests_}

# (Optionally) define the PHP executable to be called
export WPT_PHP_EXECUTABLE=${WPT_PHP_EXECUTABLE-php}

# (Optionally) define the PHPUnit command execution call. Use if `php phpunit.phar` can't be called directly for some reason.
export WPT_PHPUNIT_CMD=

# (Optionally) add arguments to the default PHPUnit command, for example to leave out a test that fails for a known reason. Ignored when WPT_PHPUNIT_CMD is set.
export WPT_PHPUNIT_ARGS=

# (Optionally) define the command execution to remove the test directory. Use if `rm -rf` can't be called directly for some reason. Include the `-f` flag, or removal stops to ask about write-protected files such as git objects.
export WPT_RM_TEST_DIR_CMD=

# (Optionally) skip dropping the test tables from the database during cleanup. Use if you manage the database yourself and want to keep the tables.
export WPT_SKIP_DB_CLEANUP=

# (Optionally) choose the WordPress flavor to test. 0 = WordPress (single site), 1 = WordPress Multisite
export WPT_FLAVOR=0

# (Optionally) run an extra group of tests. 0 = none, 1 = ajax, 2 = ms-files, 3 = external-http
export WPT_EXTRATESTS=0

# SSH connection string (can also be an alias). Leave empty if tests are meant to run in the same environment.
export WPT_SSH_CONNECT=

# Any options to be passed to the SSH connection. Defaults to '-o StrictHostKeyChecking=no'
export WPT_SSH_OPTIONS=

# SSH private key, base64 encoded.
export WPT_SSH_PRIVATE_KEY_BASE64=

# Output logging. Use 'verbose' to increase verbosity
export WPT_DEBUG=
```

Configure the folder where the WordPress software downloads and the database accesses will be made to prepare the tests.

#### Running tests over SSH

Leave `WPT_SSH_CONNECT` empty when the Runner prepares and executes the tests on the same server. This is the simplest setup and is usually best when the server has Git, Node.js, npm, Composer, PHP, and the other tools needed to prepare WordPress.

Use `WPT_SSH_CONNECT` when the Runner should prepare WordPress locally but execute the tests on another environment, such as a shared hosting account or a remote server that more closely matches the production hosting stack. The value can be a full SSH connection string, such as `user@example.com`, or an SSH alias from the Runner user's SSH config.

When using SSH:
* Ensure the remote account has access to the configured test directory and database. `WPT_DB_HOST` must be reachable from the remote server, because the tests connect to the database from there.
* Make sure the remote server has `php` and `rsync` available. PHPUnit and `cleanup-db.php` run on the remote server, and the reported PHP version is the remote PHP version.
* Point `WPT_TEST_DIR` to a directory that is only for the tests. When `WPT_RM_TEST_DIR_CMD` is empty, the Runner deletes this directory at the end of each run.
* By default, the Runner does not check the server's host key (`-o StrictHostKeyChecking=no`). For better security, add the server to `known_hosts` and set `WPT_SSH_OPTIONS` to `-o StrictHostKeyChecking=yes`.
* Use `WPT_SSH_PRIVATE_KEY_BASE64` only when the Runner user has no SSH key of its own, for example in a CI job. The Runner writes the decoded key to `~/.ssh/id_rsa`, replacing any existing key, and then needs WP-CLI on the target for its connection check. Otherwise, leave it empty and use the user's own key or an SSH alias. Protect the `.env` file from other users.
* Use a dedicated test account and database. The Runner creates, modifies, and removes test data, so it should not target a production WordPress site or production database.

### Preparing the environment

Before performing the first test, let's update all the components. This process can be run before each test in this environment if you want to keep it up to date, although it will depend more on whether it is in a production environment.

```bash
cd /home/wptestrunner/phpunit-test-runner/
git pull
source .env
```

### Preparing the test

Now that the environment is ready, run the test preparation.

```bash
php prepare.php
```

The system will run a long series of installations, configurations, and compilations of different elements in order to prepare the test. If warnings come out, you should not worry too much, as it is quite normal. At the end of the process, it will warn you if it needs something it doesn't have. If it works, you should see something like this at the end:

```
Done.
Replacing variables in wp-tests-config.php
Success: Prepared environment.
```

Now that the environment has been prepared, the next step is to run the tests for the first time.

[info]All 4 steps must be executed every time a test is run. That includes the preparation of the environment by running `prepare.php` each time, even if no changes to the env configuration have been made.[/info]

### Running the test

Now that the environment is ready, let's run the tests. To do this, execute the file that will perform it.

```bash
php test.php
```

What do the symbols mean?

`.` → Each dot means that the test has been passed correctly.

`S` → It means the test has been skipped. This is usually because these tests are only valid in certain configurations.

`F` → Means that the test has failed. Information about why this happened is displayed at the end.

`E` → It means that the test has failed due to a PHP error, which can be an error, warning, or notice.

`I` → Means that the test has been marked as incomplete.

If you follow these steps, everything should work perfectly and you should not make any mistakes. If you encounter errors after following these steps, it may be due to some missing adjustment or extension of PHP, among others. We recommend that you adjust the configuration until it works correctly. After all, this tool is to help you improve the optimal configuration for WordPress in that infrastructure.

### Creating a report

Even if the test has failed, a report will be made. The first one shows the information about our environment. Among the most important elements are the extensions that are commonly used in WordPress and some utilities that are also generally useful.

```bash
cat /home/wptestrunner/wordpress/tests/phpunit/build/logs/env.json
```

The content of this file is somewhat similar to this:

```json
{
  "php_version": "7.4.5",
  "php_modules": {
    "bcmath": false,
    "curl": "7.4.5",
    "filter": "7.4.5",
    "gd": false,
    "libsodium": false,
    "mcrypt": false,
    "mod_xml": false,
    "mysqli": "7.4.5",
    "imagick": false,
    "pcre": "7.4.5",
    "xml": "7.4.5",
    "xmlreader": "7.4.5",
    "zlib": "7.4.5"
  },
  "system_utils": {
    "curl": "7.58.0 (x86_64-pc-linux-gnu) libcurl\/7.58.0 OpenSSL\/1.1.1g zlib\/1.2.11 libidn2\/2.3.0 libpsl\/0.19.1 (+libidn2\/2.0.4) nghttp2\/1.30.0 librtmp\/2.3",
    "ghostscript": "",
    "imagemagick": false,
    "openssl": "1.1.1g 21 Apr 2020"
  },
  "mysql_version": "mysql Ver 15.1 Distrib 10.4.12-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2",
  "os_name": "Linux",
  "os_version": "4.15.0-20-generic"
}
```

In addition to this report, a definitive file with all the information on what happened in the tests will be provided. This is the one that includes all the tests that are made (more than 10,000), giving information on the time that they take to be executed and any problems that may have arisen.

```bash
cat /home/wptestrunner/wordpress/tests/phpunit/build/logs/junit.xml
```

At this point, we can generate the reports by sending them to WordPress.org, if necessary. Even if you haven't included the WordPress user (see below for how to create it), you can still run this file.

```bash
php report.php
```

This step copies `env.json` and `junit.xml` to the `WPT_PREPARE_DIR` folder and processes them from there. If `junit.xml` does not exist, the report stops with an error instead of sending an empty result.

### Cleaning up the environment for other tests

Having the tests working, all that remains is to delete all the files that have been created so that we can start over. To do this, execute the following command:

```bash
php cleanup.php
```

This also drops the test tables (the ones that start with `WPT_TABLE_PREFIX`) from the database. Without this step, data from a previous run can survive into the next one. Set `WPT_SKIP_DB_CLEANUP` if you manage the database yourself and want to keep the tables.

### Automating the execution

Once this first manual test has been done, please automate all these steps in a script, since it is required that each of these steps is executed sequentially for each test execution.

This script should be run every time there is a change or commit in WordPress trunk. Many hosting companies use a cron to run the script every few hours or days to make the appropriate checks, or when a change is made.

The exact script depends on your environment, but the following example shows the basic order for a local runner installation. Adjust the paths and database settings in `.env` before using it. The script accepts an optional configuration file so that the same runner checkout can test multiple PHP versions without sharing test directories or table prefixes.

```bash
#!/usr/bin/env bash

set -u
umask 077

RUNNER_DIR="/home/wptestrunner/phpunit-test-runner"
CONFIG_FILE="${1:-$RUNNER_DIR/.env}"
LOCK_DIR="/home/wptestrunner/locks"
LOCK_FILE="$LOCK_DIR/wordpress-test-runner.lock"

case "$CONFIG_FILE" in
	/*) ;;
	*)
		echo "Use an absolute path for the configuration file." >&2
		exit 1
		;;
esac

if [ ! -r "$CONFIG_FILE" ]; then
	echo "Configuration file is not readable: $CONFIG_FILE" >&2
	exit 1
fi

mkdir -p "$LOCK_DIR" || exit 1
exec 9>"$LOCK_FILE"
flock -w 3600 9 || {
	echo "Another WordPress test runner job held the lock for an hour, skipping this run." >&2
	exit 1
}

cd "$RUNNER_DIR" || exit 1
git pull --ff-only || exit $?
source "$CONFIG_FILE" || exit $?

php prepare.php || {
	status=$?
	php cleanup.php
	exit "$status"
}

status=0
php test.php || status=$?
php report.php || {
	result=$?
	if [ "$status" -eq 0 ]; then
		status=$result
	fi
}
php cleanup.php || {
	result=$?
	if [ "$status" -eq 0 ]; then
		status=$result
	fi
}

exit "$status"
```

Save the script outside the web root, make it executable, and run it manually before scheduling it:

```bash
chmod 700 /home/wptestrunner/run-wordpress-tests.sh
/home/wptestrunner/run-wordpress-tests.sh
```

The runner configuration contains database credentials and may contain a WordPress.org application password. Keep it outside the web root, do not commit it to version control, and restrict it to the runner user:

```bash
chmod 600 /home/wptestrunner/phpunit-test-runner/.env
```

#### Testing multiple PHP versions

This setup is for hosts that write their own script instead of using `host-tools/testrunner.sh`.

Use a dedicated test database. The runner drops and recreates tables, so never share this database with a real site.

Use one configuration file per PHP version. Each configuration should set a unique preparation directory, test directory, table prefix, and PHP executable. This prevents one run from overwriting another run's files or database tables.

For example, keep common database and reporting credentials in the runner's `.env` file, then create `/home/wptestrunner/config/php-8.2.env`:

```bash
source /home/wptestrunner/phpunit-test-runner/.env

export WPT_PREPARE_DIR=/home/wptestrunner/runs/php-8.2
export WPT_TEST_DIR="$WPT_PREPARE_DIR"
export WPT_TABLE_PREFIX=wptests_php82_
export WPT_PHP_EXECUTABLE=/usr/bin/php8.2
```

Create another file for PHP 8.3 with a different directory, table prefix, and executable:

```bash
source /home/wptestrunner/phpunit-test-runner/.env

export WPT_PREPARE_DIR=/home/wptestrunner/runs/php-8.3
export WPT_TEST_DIR="$WPT_PREPARE_DIR"
export WPT_TABLE_PREFIX=wptests_php83_
export WPT_PHP_EXECUTABLE=/usr/bin/php8.3
```

Create and protect the working directories and configuration files, then test each configuration manually:

```bash
mkdir -p /home/wptestrunner/config /home/wptestrunner/locks /home/wptestrunner/logs /home/wptestrunner/runs
chmod 700 /home/wptestrunner/config /home/wptestrunner/locks /home/wptestrunner/logs /home/wptestrunner/runs
chmod 600 /home/wptestrunner/config/*.env

/home/wptestrunner/run-wordpress-tests.sh /home/wptestrunner/config/php-8.2.env
/home/wptestrunner/run-wordpress-tests.sh /home/wptestrunner/config/php-8.3.env
```

After confirming that the script works, schedule it with cron or another job runner. For example, the following cron entries run both PHP configurations every six hours and write their output to separate log files:

```bash
0 */6 * * * /home/wptestrunner/run-wordpress-tests.sh /home/wptestrunner/config/php-8.2.env >> /home/wptestrunner/logs/php-8.2.log 2>&1
15 */6 * * * /home/wptestrunner/run-wordpress-tests.sh /home/wptestrunner/config/php-8.3.env >> /home/wptestrunner/logs/php-8.3.log 2>&1
```

The global lock serializes all runs. This is important because each job updates and executes files from the same runner checkout. Staggering the start times avoids unnecessarily queuing both jobs after the same cron event. A run that waits more than one hour for the lock is skipped, so increase the `flock` timeout if your test runs take longer.

### Improving the configuration

Do not forget that this tool aims to verify that the environment and infrastructure are the optimal ones for WordPress to work, so, following the example, you could make several improvements, such as installing the extension of `bcmath`, `gd`, `sodium`, `xml` and `imagick` or utilities such as `ghostscript` and `imagemagick`. It is expected that `libsodium`, `mcrypt` and `mod_xml` show `false` in `env.json` on modern PHP.

The goal? To be error-free and have the green light for the perfect configuration.

[alert]Some tests may be skipped, or there may be tests that PHPUnit considers "risky".[/alert]

### Troubleshooting

#### `npm error code EBADDEVENGINES` while preparing the test

The installed Node.js or npm version is older than the one WordPress requires. The required versions are defined in the `engines` section of the [package.json file of wordpress-develop](https://github.com/WordPress/wordpress-develop/blob/trunk/package.json) and change over time. Check the installed versions with `node -v` and `npm -v` and update them. To update only npm, run `sudo npm install -g npm@latest`.

#### `destination path already exists and is not an empty directory`

`prepare.php` downloads WordPress with `git clone` and needs an empty `WPT_PREPARE_DIR` folder. This error appears when an earlier run stopped before the cleanup step. Run `php cleanup.php` and start again.

#### The build stops with `Failed to fetch GHCR token`

`npm run build` downloads Gutenberg from the GitHub Container Registry. This error means the server cannot reach `ghcr.io`. Allow outgoing HTTPS connections to the hosts listed in the section about preparing the server.

#### Tests fail with unknown timezone names

Some tests use old timezone names, such as `America/Buenos_Aires`. Some Linux distributions ship these names in a separate package that is not installed by default. On Ubuntu 24.04 or newer, and on other distributions that provide it, install the `tzdata-legacy` package:

```bash
sudo apt -y install tzdata-legacy
```

To check if PHP knows these names, run this command. It prints nothing when the name is valid:

```bash
php -r 'new DateTimeZone("America/Buenos_Aires");'
```

#### `junit.xml was not found` when creating the report

`report.php` reads the results that `test.php` writes to `tests/phpunit/build/logs/junit.xml`. If the file does not exist, the tests did not run to the end. Check the output of `php test.php` for the error that stopped them.

#### The automation script stops at the `source .env` line

The example script is written for Bash. Run it directly or with `bash`, also in the cron entry. If it is started with `sh`, it fails on systems where `sh` is not Bash.

## How to report: Creating your bot for WordPress.org

If you / your company want the test [results to appear on the WordPress.org page](https://make.wordpress.org/hosting/test-results/), create a user for that.

The first thing to do is [create a user on WordPress.org](https://login.wordpress.org/register). If your company is called *ExampleHostingCompany, Inc*, for example, call your user something like *examplehostingcompanybot*. Keep in mind that the associated email account should be checked frequently, as emails will arrive regarding the possible operation of the tests.

[Create an issue in the test runner repository](https://github.com/WordPress/phpunit-test-runner/issues/new?assignees=&labels=test-reporter-request&projects=&template=test_reporter_request.md&title=%5BTest+Reporter%5D+) requesting that your bot be added as a *Test Reporter*. Make sure to include the bot account’s WordPress.org username, which is required to identify the account and process the request.

[tip]The avatar of this user must be your company's logo, and the name and URL must make clear which company it is.[/tip]

[info]Someone in the hosting team will review the request and add a user for you, or request additional information. The team will reply as quickly as possible, but as this step is manual, please be patient.[/info]

Once the user has been created in the system, you'll get an invitation to join via email. Then, you can log into make.wordpress.org/hosting and create an Application Password in Users -> Your Profile.

To get things reporting properly, place the username for the bot, along with the application password, in the .env file, which will look something like this: `export WPT_REPORT_API_KEY='examplehostingcompanybot:ABCD 1234 abcd 4567 EFGH efgh'`.

[info]If you’re interested in improving this handbook, check the [GitHub Handbook repo](https://github.com/WordPress/hosting-handbook/), or leave a message in the [#hosting channel](https://wordpress.slack.com/archives/hosting/) of the official [WordPress Slack](https://make.wordpress.org/chat/).[/info]
