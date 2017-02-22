# Oli Tutorials: Get started

*Edited for Oli Beta 1.8.0 and above*

Once you have downloaded Oli and extracted its files on your web server, you have to configure the framework.
Here, I will help you to understand what's in the **config.json** file and show you how you can create a basic web page.

## File setup & Configuration

### (Apache server) .htaccess configuration

You need to check that the `ErrorDocument` rules are properly set up to match your situation.

If you choose to host your Oli website on `http://yourdomain.com/` – or any sub-domain –, you'd set up something like this:
```
ErrorDocument 404 /index.php
ErrorDocument 403 /index.php
```

Although, if your Oli website is hosted on `http://yourdomain.com/something/` – or any sub-domain –, you'd set up something like this:
```
ErrorDocument 404 /something/index.php
ErrorDocument 403 /something/index.php
```

### Oli configuration

The "Oli" part of the *config.json* file contains most of the configuration for the framework. You'll find below a detailed list of all the available settings. Change their values to whatever that fits your needs.

- **`mysql`**: Login informations to the database
  - the `database` name
  - the `username`,  `password` and `hostname` used for login
  - the `charset` database setting
- **`settings_tables`**: The settings tables of your website
  - It can be one table (e.g. `"settings"`)
  - It can be multiple tables (in their priority order, e.g. `["higher_priority", "lower_priority"]`)
  - It can be an array of multiple tables – or unique tables – (e.g. `[ [...], [...] ]`) (**since Beta 1.7.1**: multiple website management)
    → These tables should have the website theme path specified into the `theme_path`-named row
    → These tables should have the website media path specified into the `media_path`-named row
  → All these tables should have the website base url specified into the `url`-named row. If not, the HTTP host url will be use instead.
- **`shortcut_links_table`**: The shortcut links table name (for shortcut links)
- **`translations_table`**: The translations table name (for translations)
- **`default_user_language`**: The default user language – or the website default language (e.g. `"en"`)
- **`default_content_type`**: The default website content type (e.g. `"HTML"`)
- **`default_charset`**: The default website charset (e.g. `"utf-8"`)
- **`common_files_path`**: The common files path (for multiple websites)
- **`cdn_url`**: The CDN url (for CDN-related functions)
- **`time_zone`**: The website timezone (e.g. `"Europe/Paris"`)
- **`post_vars_cookie`**: Informations for the post vars cookie creation
  - The cookie `name` and `domain`
  - Its `secure` and `http_only` parameters

***

- **`user_management`**: Enables or not the user management (e.g. `true`)
- **`accounts_tables`**:
  - `accounts`: Table which contains all the accounts main infos (usernames, hashed passwords, emails...)
  - `infos`: Table which contains all the accounts secondary infos
  - `sessions`: Table which contains all the accounts sessions
  - `login_limits`: Table with all the login limits and bans infos (WIP)
  - `requests`: Table which contains all the accounts requests
  - `permissions`: Table which contains all the accounts permissions (WIP)
  - `rights`: Table which contains all the accounts rights levels
- **`prohibited_username`**: List of prohibited usernames (e.g. `["username", "all"]`)
- **`request_expire_delay`**: The – register, recover – requests expire delay (in seconds)
- **`default_session_duration`**: The default session duration (in seconds)
- **`extended_session_duration`**: The extended session duration (for « remember me » systems, in seconds)
- **`hash`**: Password hashing settings
  - `algorithm`: The password hash algorithm (refer to [php.net](http://php.net/manual/en/function.password-hash.php) for more info)
  - `salt`: Hash salt (*it is highly recommended to leave this empty*)
  - `cost`: Hash cost (e.g. `10`)
- **`auth_key_cookie`**: Informations for the auth key cookie creation
  - The cookie `name` and `domain`
  - Its `secure` and `http_only` parameters
- **`allow_register`**: Enables or not the user registering (e.g. `false`) (WIP)
- **`default_user_right`**: The default user right – when registering (e.g. `"USER"`)
- **`register_verification`**: Enables or not the register verification (e.g. `false`)
- **`register_verification_method`**: The register verification method (e.g. `"email"`) (not used yet)
- **`allow_change_password`**: Enables or not the user recover and change-password system (e.g. `false`) (WIP)

These parameters are all optional: the framework should work fine using its default configuration, but it will disable some functionalities.

***

Tired of using plain text as value? You can also use **Oli functions**! A build-in decoder is available through the config file, here's all the syntaxes supported:

- **`Setting:{$setting}`** for `$_Oli->getSetting($setting)`
- **`UrlParam:{$param}`** for `$_Oli->getUrlParam($param)`
- **`ShortcutLink:{$shortcut}`** for `$_Oli->getShortcutLink($shortcut)`
- **`Const:{$shortcut}`** for `$_Oli->getShortcutLink($shortcut)`
- **`Time:{$time} {$unit}`** to convert any time in seconds. Supported times:
  - Number followed by `year` or `years`
  - Number followed by `month` or `months`
  - Number followed by `week` or `weeks`
  - Number followed by `day` or `days`
  - Number followed by `hour` or `hours`
  - Number followed by `minute` or `minutes`
  - If no pattern has been found, $time will be directly returned (as seconds, without been converted)
- **`Size:{$size} {$unit}`** to convert any file size in bytes. Supported sizes:
  - Number followed by `TB` or `To` (1000:1 ratio)
  - Number followed by `GB` or `Go` (1000:1 ratio)
  - Number followed by `MB` or `Mo` (1000:1 ratio)
  - Number followed by `KB` or `Ko` (1000:1 ratio)
  - Number followed by `TiB` or `Tio` (1024:1 ratio)
  - Number followed by `GiB` or `Gio` (1024:1 ratio)
  - Number followed by `MiB` or `Mio` (1024:1 ratio)
  - Number followed by `KiB` or `Kio` (1024:1 ratio)
  - If no pattern has been found, time will be directly returned (as bytes, without been converted)
- **`MediaUrl`** for `$_Oli->getMediaUrl()`
- **`DataUrl`** for `$_Oli->getDataUrl()`
- **`"{$value}"`** or **`'{$value}'`** for returning plain $value
  - Plain text will also be returned if no pattern has been found.

Multiple parameter can be provided at the same time using the `|` separator.
Here's some examples:

- `"request_expire_delay": "Time:3 days"`
- `"algorithm": "Const:PASSWORD_DEFAULT"`
- `"name": "Setting:cookie_name"`
- `"domain": ".|UrlParam:domain"` (using separator)

### Including addons

This is something you would definitely end up using.  
Remember that Oli automatically include all active addons but their classes still have to be manually set. The config file allows you to define them easily. Just list all addons classes you want to set into the "**addons**" parameter as below:
	
	"addons": [
		{
			"name": "The Addon Name",
			"var": "_VarWithoutItsDollarSymbol",
			"namespace": "\\NameSpace\\To\\The\\",
			"class": "ClassName"
		}, { ... }
	]

The config file also allows you to configure these addons (if supported)!

To configure an addon, another config row will be created and named after the addon `name`. This works exactly like the "Oli" config row (except that Oli had been automatically defined).

*Bonus:* A **config.php** file may also be created to work along with **config.json**. The **config.json** will be read first, before the **config.php** is executed.

## Your first webpage!

Yay, you've done the configuration now! Now comes to the fun part: creating your website!
Go to the « **content/theme/** » folder and start editing the « **index.php** » file, which is the default and home page page of your website. Put anything you'd like in it, save and see the changes in your browser!

See the [« Creating and using webpages » tutorial](#) for more info on what you can do. Also don't forget to check the [Oli documentation](#) to learn how to use all these functions.

## Bonus: Moving framework files

Last thing you would want to do is moving the « **includes/** » and the « **addons/** » directories into another one. If you have to deal with a few Oli websites, then you'll be able to set the same framework files for all of your websites.

Here's how your files could be organized:

	.../Oli/
		addons/
		includes/
	.../website/
		content/
		files

Once the directories are placed where you want them to be, you can set the absolute path to them into the « **source_path** » parameter, in the *config.json* file, as below:

	"source_path": "/.../Oli/"

If you don't know how to get the absolute path, here's two easy ways to get it:

- Create a PHP file with `<?php echo dirname(__FILE__) . '/'; ?>` in it, then open the url to the file in your browser. It should show you the absolute path to that file.
- Create a Oli webpage with `<?php echo ABSPATH; ?>` in it, then open the url to the file in your browser. It should show you the absolute path to the framework base files (index.php, load.php, ...). Modify the path you got in order for it to fit the framework files path.