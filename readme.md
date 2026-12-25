# Install 1.0.10

Install a brand new website. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to get started

1. [Download ZIP file](https://github.com/annaesvensson/yellow/archive/refs/heads/main.zip).
2. Unzip the ZIP file.
3. Copy everything to your web server.
4. Open your website in a web browser, you are greeted with a hello.
5. Follow the instructions on screen and click `Install`.

You are greeted with a hello, can create a user account and select a language. The installer offers [English](https://github.com/annaesvensson/yellow-install), [German](https://github.com/annaesvensson/yellow-install/tree/main/readme-de.md) and [Swedish](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md). You can also choose what kind of website you want to make. The `Small website` option installs the most important things for a small website. The `Small wiki` option also installs the [wiki extension](https://github.com/annaesvensson/yellow-wiki). The `Small blog` option also installs the [blog extension](https://github.com/annaesvensson/yellow-blog).

## How to edit a website

You can edit your website in a web browser or in a text editor. Do what fits best into your workflow. If you want to edit your website in a [web browser](https://github.com/annaesvensson/yellow-edit), you can do this on your website at `http://website/edit/`. If you want to edit your website in a [text editor](https://github.com/annaesvensson/yellow-core), have a look inside your installation folder. The `content` folder contains the content files of the website. You can edit your website here. The `media` folder contains the media files of the website. You can store your images here. The `system` folder contains the system files of the website. You can configure the [system settings](https://github.com/annaesvensson/yellow-core#settings-system) here.

At the top of a page you can change `Title` and other [page settings](https://github.com/annaesvensson/yellow-core#settings-page). Below you can change text and images. If you want that a different title is shown in the navigation, use `TitleNavigation` with a short title for the navigation. Text formatting with Markdown is supported. [Learn more about text formatting](https://github.com/annaesvensson/yellow-markdown).

## How to customise a website

The first option is to customise your website using [extensions](https://github.com/annaesvensson/yellow-update). There are extensions with additional features, languages and themes that you can install. The idea is that a new installation includes the most important things for a small website. You can install more extensions later and also make your own extensions. This allows you to customise nearly every aspect of a website.

The second option is to customise your website using [settings](https://github.com/annaesvensson/yellow-core#how-to-customise-settings), for example the name of your website. All system settings are stored in file `system/extensions/yellow-system.ini`. The system settings contain the settings of your website and installed extensions. A new installation will automatically set `Sitename`, `Author`, `Email`, `From` and `Language`.

The third option is to customise your website using [HTML and CSS](https://github.com/annaesvensson/yellow-core#how-to-customise-html-and-css). All HTML files are stored in your `system/layouts` folder. All CSS files are stored in your `system/themes` folder. You can change these files as you like and also add your own files. Your changes will not be overwritten when the website is updated.

## How to use the command line

For developers and designers there are various [development tools](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md#tools) available at the command line. This allows you, for example, to generate a static website. The available commands depend on extensions installed. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php` to show available commands.

The following commands are available:

`php yellow.php about` = Show extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php check` = Find broken links, [requires check extension](https://github.com/annaesvensson/yellow-check)  
`php yellow.php clean` = Clean static website, [requires generate extension](https://github.com/annaesvensson/yellow-generate)  
`php yellow.php generate` = Generate static website, [requires generate extension](https://github.com/annaesvensson/yellow-generate)  
`php yellow.php install` = Install extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php maintain` = Maintain extensions, [requires maintain extension](https://github.com/annaesvensson/yellow-maintain)  
`php yellow.php serve` = Start web server, [requires serve extension](https://github.com/annaesvensson/yellow-serve)  
`php yellow.php skip installation` = Skip installation at the command line  
`php yellow.php traffic` = Create traffic analytics, [requires traffic extension](https://github.com/annaesvensson/yellow-traffic)  
`php yellow.php uninstall` = Uninstall extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php update` = Update extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php user` = Create user accounts, [requires edit extension](https://github.com/annaesvensson/yellow-edit)  

## Troubleshooting

<details>
<summary>Yellow stopped with fatal error</summary><br />
The software has crashed. Activate the debug mode for more information. Very likely an extension is not working properly or is not up to date. Keep in mind that you have to update experimental extensions manually. As soon as the relevant extension has been updated, the problem should be resolved. Contact the webmaster if this error message is displayed continuously.
</details>

<details>
<summary>Yellow requires PHP 7.0 or higher</summary><br />
Install the current PHP version on your web server. You need `PHP 7.0` or higher. On Linux it's best to use the package management of your Linux distribution, for Mac there is MAMP, for Windows there is XAMPP. It's recommended to use the latest PHP version. As soon as the website finds the required PHP version, the problem should be resolved.
</details>

<details>
<summary>Yellow requires PHP xxx extension</summary><br />
Install the missing PHP extension on your web server. You need `curl gd mbstring zip`. Please keep in mind that the web server and the command line may use different PHP extensions. It's recommended to use the same PHP extensions. As soon as the website finds the required PHP extensions, the problem should be resolved.
</details>

<details>
<summary>Yellow requires complete installation</summary><br />
Copy again all of the supplied files into the installation folder. Including the `.htaccess` file. Check if your FTP application shows an error message during upload. It sometimes happens that the data transfer was interrupted during upload. After all files have been copied into the installation folder, the problem should be resolved.
</details>

<details>
<summary>Yellow requires rewrite rules</summary><br />
Check the configuration of your web server. The web server requires additional URL rewrite rules, but this depends very much on the web server and operating system you use. It's best to contact your web hosting provider. As soon as the web server forwards HTTP requests to the `yellow.php`, the problem should be resolved.
</details>

<details>
<summary>Yellow requires write access</summary><br />
Execute the command `chmod -R a+rw *` in the installation folder. You can also use your FTP application to give write permissions to all files. It's recommended to give write permissions to all files and folders in the installation folder. As soon as the website has sufficient write access in the `system` folder, the problem should be resolved.
</details>

<details>
<summary>Can't read file</summary><br />
The file cannot be read from the file system. This usually happens when a file has been corrupted, a file format has not been detected, or a version number is incompatible. Sometimes the internet connection has been interrupted during update. Contact the webmaster if you keep having problems with the file system.
</details>

<details>
<summary>Can't write file</summary><br />
The file can not be written to the file system. Execute the command `chmod -R a+rw *` in the installation folder. You can also use your FTP application to give write permissions to all files. Sometimes a file syncing application is miss-configured. Contact the webmaster if you keep having problems with the file system.
</details>

<details>
<summary>Can't upload file</summary><br />
The file can not be uploaded. This usually happens when a file is too big, a file format is not supported or you don't have the necessary user access rights. The error message tells you the exact reason why the file can not be uploaded. Contact the webmaster if this error message is displayed continuously.
</details>

<details>
<summary>Can't download file</summary><br />
The file can not be downloaded. This error message usually means that there is no internet connection or that outgoing HTTP requests to certain websites are being blocked. Sometimes it is enough to simply try again later. Contact the webmaster if this error message is displayed continuously.
</details>

<details>
<summary>Can't send email message</summary><br />
The email message can not be sent. You may have to configure the email address for outgoing messages, so that the email address contains your domain name. Sometimes the default email address doesn't work or the mail server is miss-configured. Contact the webmaster if this error message is displayed continuously.
</details>

<details>
<summary>Can't generate static page</summary><br />
The page in question is not supported in a static website. There are some technical limitations to what the static generator can do, for example the static generator can't generate an email contact form. Any page could theoretically be generated as a static page, but then you would need additional services to handle HTTP requests.
</details>

## Examples

Content file for home page:

    ---
    Title: Home
    ---
    [image photo.jpg Example]

    [edit - You can edit this page] or use a text editor.

Skipping the installation at the command line:

`php yellow.php skip installation`  

Generating static website at the command line:

`php yellow.php generate`  

Showing available commands at the command line:

`php yellow.php`  

## Settings

The following settings can be configured in file `system/extensions/yellow-system.ini`:

`Sitename` = name of the website  
`Author` = name of the webmaster  
`Email` = email of the webmaster  
`From` = email for outgoing messages  
`Language` = default language, e.g. `en`  

The following files are important for the functionality of the website:

`system/extensions/yellow-system.ini` = file with system settings  
`system/extensions/yellow-language.ini` = file with language settings  
`system/extensions/yellow-user.ini` = file with user settings  
`system/extensions/yellow-update-installed.ini` = file with update settings for installed extensions  
`system/extensions/yellow-update-maintained.ini` = file with update settings for maintained extensions  
`system/extensions/yellow-website.log` = log file of the website 

The following web servers are supported:

Apache = [see example configuration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Caddy = [see example configuration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#caddy)  
LiteSpeed = [see example configuration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#apache)  
Nginx = [see example configuration](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-web-server-configuration.md#nginx)  

## Acknowledgements

This extension includes contributions by David Fehrmann and Mark Seuffert. Thank you for the good work.
