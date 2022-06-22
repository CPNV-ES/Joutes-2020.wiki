## Getting started
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. If during the installation, you come up with any problems, we have a section at the end of the readme that may help you.

- Git 2.25
- PHP 8.1
- Laravel 8
- MariaDB 10.4
- Composer 1.9.3
- Node 12.15.0

## Composer
_Composer_ is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.

If you don't have _Composer_ installed, execute the following commands to do so :

```bash
$ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
$ php -r "if (hash_file('SHA384', 'composer-setup.php') === '55d6ead61b29c7bdee5cccfb50076874187bd9f21f65d8991d46ec5cc90518f447387fb9f76ebae1fbbacf329e583e30') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
$ php composer-setup.php
$ php -r "unlink('composer-setup.php');"
```


# Installation

**As an alternative, you can set up the project with Docker. See instructions in readme.**

First of all, clone the GitHub repository

```bash
$ git clone https://github.com/CPNV-ES/Joutes-2020
```

Then, install all the dependencies

```bash
$ cd Joutes-2020
$ composer install
$ npm install
```

Then, compile the assets
```bash
$ npm run dev
```
Now, you need to create the .env file. You just have to copy the .env.exemple

```bash
$ cp .env.example .env
```

Once the file is created, you need to generate a new key

```bash
$ php artisan key:generate
```


The project is almost up and running. In the .env file you'll need to configure the database information

    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=joutes
    DB_USERNAME=[PUT YOUR USERNAME HERE]
    DB_PASSWORD=[PUT YOUR PASSWORD HERE]
The last part is the [login](https://github.com/CPNV-ES/Joutes-2020/wiki/Login-%C3%A0-l'application)