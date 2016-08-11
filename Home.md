# Welcome

This codebase has little to moderate activity, and is happy to accept pull requests.

# Usage

See the README file for details. The usage is rather simple, so there isn't much to talk about. Basically, download the source and either execute `cli.php` from the command line, or load GUI via your web server. For example:

#### CLI
````
$ cd MySQLConverterTool
$ php cli.php -f file-to-convert.php
````

#### GUI
````
$ cd MySQLConverterTool
$ cd GUI
$ php -S localhost:8000
````
Then, ````http://localhost:8000```` in your browser will look like the following:

# What the GUI looks like

Below are screenshots from the GUI interface.

#### The home page:

[[https://github.com/philip/MySQLConverterTool/blob/master/docs/images/mysqlconvert-home.png|alt=MySQL Convert Home]]

#### Converting a snippet:

[[https://github.com/philip/MySQLConverterTool/blob/master/docs/images/mysqlconvert-snippet.png|alt=Convert a Snippet]]

#### Converting a file:

[[https://github.com/philip/MySQLConverterTool/blob/master/docs/images/mysqlconvert-file.png|alt=Convert a File]]

#### Converting a directory:

[[https://github.com/philip/MySQLConverterTool/blob/master/docs/images/mysqlconvert-directory.png|alt=Convert a Directory]]
