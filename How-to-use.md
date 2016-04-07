# How to use WPML to MLP

This document describes in short the usage of the current development state (pre 2.0.0).

## Prerequisites

 * WordPress multisite
 * MultilingualPress
 * WP-CLI
 * composer
 * PHP 5.5
 * WPML to MLP (dev-2.0.0)

You're here because you want to switch from WPML to MLP. This is a complex process of data modulation. The process
is splittet into two parts:
 
 1) **Export** this part will generate a XML file for every language your site manages.
 2) **Import** each of these XML files has to be imported separately into the new site (blog) inside of a prepared multisite
  installation
  
In order to avoid side-effects we suggest to split these both steps to two separate WordPress installations. E.g. your original
site (SITE A) `example.com` uses WPML with two languages english and spanish. Setup another WordPress multisite installation (SITE B)
`example.dev` with two sites `example.dev` (english) and `es.example.dev` (spanish). You do the import on `example.dev` and
`es.example.dev` and after that you migrate everything to `example.com`. (http://wpkrauts.com/2014/how-to-migrate-wordpress-multisite-with-wp-cli/)

It should, however, be possible to do both parts within one installation. But you should deactivate every plugin and
non-default theme besides MultilingualPress, WPML to MPL and WPML. (You should even deactivate WPML on part 2)

## Preparation

* Install WPML to MLP by checking out this github repository. After that, change to the plugin directory and run
`$ composer install --prefer-dist --optimize-autoloader --no-dev`.
* Create a directory `log/` inside your `wp-content` directory and make sure PHP process user has write access to it
* Set PHP's `max_execution_time` to `0` in your PHP configuration to avoid to run into a timeout
* Set the PHP memory limit to the maximum of what your machine allows (we're working on this)
* Create/setup a WordPress multisite and install MultilingualPress networkwide. Create a site for each language and
setup the language-linking in the MultilingualPress settings
* Make sure your original site is available via HTTP from the importing system.

## Export
Go to your origin site and use the export function of WPML to MLP. This will create the XML-Files like `wpml_export_en_US.xml`
and `wpml_export_es_ES.xml`. This process might take some (a lot of) time. We're working on a CLI interface for that.

## Import
The following descriptions assumes that you set up a multisite with these sites:
 * `example.dev` for `en_US`
 * `es.exampe.dev` for `es_ES`

First import the english content:

```
$ wp w2m import /path/to/wpml_export_en_US.xml --url=example.dev
Start import to blog 1[en_US]? [yes]
```
Type in `yes` to proceed. You can add the parameter `--verbose` if you want. You can also follow the logfile in wp-content
(within another shell) to see what going on:
```
$ tail -f /path/to/wp-content/log/w2m-import-{DATE}.log
```

This process will, at the end, generate a report file inside the `wp-content/log` directory. This file is important for
all the following imports. (E.g. `wp-contnet/log/w2m-import-report-1456761758.json`).

Now import the second language:

```
$ wp w2m import /path/to/wpml_export_es_ES.xml --url=es.example.dev --map_file=/path/to/wp-contnet/log/w2m-import-report-1456761758.json
Start import to blog 2[es_ES]? [yes]
```
This will import everything and link it to the english content. It will create another report file. But for every following
import (if you have more than two languages) you can still use the first report file.

## Things that gets handled and those that gets not
The plugin export and import every WordPress default data structure like posts, pages, categories, tags, metas and _users_.
If you use plugins that creates custom tables (e.g. WooCommerce) you have to copy these tables manually to every new site.
ID references in these Tables must be updated following the ID map in the report file. In `bin/` there's a script that creates
SQL update statements out of the report file. E.g. the table `wp_3_woocommerce_orders.product_id` contains post IDs. To generate
the SQL update command call the script like so:

```
$ cd bin/
$ ./sql-replacement-query.php wp_3_woocommerce_orders product_id post < wp-contnet/log/w2m-import-report-1456761758.json > update.sql
```

This will generate a file `update.sql` that can be passed to your database like so:
```
$ wp db import < update.sql
```

To automate table-coping we provide a plugin https://github.com/inpsyde/wp-db-tools-cli which helps you to script these tasks:

```
$ wp db_table wp_table wp_2_table --content
```
