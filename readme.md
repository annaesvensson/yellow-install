# Install 1.0.4

Install a brand new website. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to get started

1. [Download ZIP file](https://github.com/datenstrom/yellow/archive/refs/heads/main.zip).
2. Unzip the ZIP file.
3. Copy everything to your web server.
4. Open your website in a web browser, you are greeted with a hello.
5. Follow the instructions on screen and click `Install`.

You are greeted with a hello, can create a [user account](https://github.com/annaesvensson/yellow-edit) and select your [language](https://github.com/annaesvensson/yellow-language). You can also choose what kind of website you want to make. The `Small website` option installs the most important things for a small website. The `Small wiki` option also installs the [wiki extension](https://github.com/annaesvensson/yellow-wiki). The `Small blog` option also installs the [blog extension](https://github.com/annaesvensson/yellow-blog). You can install more extensions later.

## How to skip the installation

You can skip the installation at the [command line](https://github.com/annaesvensson/yellow-core). This is convenient for developers and designers who want to run installations without a web browser. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php skip installation` followed by an option. The `small` option installs the most important things for a small website. The `medium` option installs the [help extension](https://github.com/annaesvensson/yellow-help) together with recommended extensions. The `large` option installs all [extensions on the official website](https://datenstrom.se/yellow/extensions/).

## Examples

Skipping the installation at the command line:

`php yellow.php skip installation`  

Skipping the installation at the command line, different options:

`php yellow.php skip installation small`  
`php yellow.php skip installation medium`  
`php yellow.php skip installation large`  

## Settings

The following system settings will be modified during the installation:

`Sitename` = name of the website  
`Author` = name of the webmaster  
`Email` = email of the webmaster  
`From` = email for outgoing messages  
`Language` = default language, e.g. `en`  

The following files will be modified during the installation:

`content/1-home/page.md` = content file for home page  
`content/9-about/page.md` = content file for information page  
`content/shared/page-new-default.md` = content file for new page  
`content/shared/page-new-wiki.md` = content file for new wiki page, [if wiki was selected](https://github.com/annaesvensson/yellow-wiki)  
`content/shared/page-new-blog.md` = content file for new blog page, [if blog was selected](https://github.com/annaesvensson/yellow-blog)  
`content/shared/page-error-404.md` = content file for error page  
`system/extensions/yellow-system.ini` = file with system settings  
`system/extensions/yellow-language.ini` = file with language settings  
`system/extensions/yellow-update-installed.ini` = file with update settings for installed extensions  
`system/extensions/yellow-user.ini` = file with user settings  
`system/extensions/yellow-website.log` = log file of the website  

## Acknowledgements

This extension uses [curl](https://github.com/curl/curl) by Daniel Stenberg. Thank you for the useful library.

Do you have questions? [Get help](https://datenstrom.se/yellow/help/).
