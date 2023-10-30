![wpcli](https://github.com/Oluwanifesi/nifesi_id/blob/main/wp-cli-logo-inverted.png)
# WordPress reinstall Core using WP‐CLI <br><br>

# What is WP‐CLI

[WP-CLI](https://wp-cli.org/) is the command-line interface for [WordPress](https://wordpress.org/). You can update plugins, configure multisite installations and much more, without using a web browser.

This document shows how to reinstall WordPress core files using wp-cli from your cPanel terminal. wp-cli needs to be [installed](https://wp-cli.org/). Enter `wp --info` in your cPanel terminal to check

![wpcli](https://github.com/Oluwanifesi/nifesi_id/blob/main/wpcli1.png) <be>

After this has been confirmed, you can see wp-cli can be used on your cPanel you can proceed to use the following steps below to Reinstall wp core files

For example, if you have an existing WordPress installation in your cPanel public_html, and you would like to replace your WordPress installation core files, Then go to public_html (or the alias www) or to a subdomain folder using the cd command for Change Directory Enter `cd public_html` this will open the public_html folder

![wpcli](https://github.com/Oluwanifesi/nifesi_id/blob/main/wpcli2.png) <br>


Let us proceed to replace or reinstall wp core files

# Reinstall wp core
This is the wp-cli command to download the core files while skipping the content folder (wp-content). The current version will be installed so this is the easiest method. This also means you can skip the step of finding the current version as described earlier.

`wp core download --force --skip-content`



