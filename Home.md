![CPNV joutes logo](https://github.com/CPNV-ES/Joutes/blob/master/wiki/logo-black.png)

# Joutes 2020
This project was carried out in the CPNV. Its main purpose is to help the sports teacher manage the sports games each year.

# Docs summary

Here we found the summary of all the documentation for the Runners project.

## Installation of the dev envirement
[Installation doc](https://github.com/CPNV-ES/Joutes-2020/wiki/Proc%C3%A9dure-d'installation)

Create the database

    DROP DATABASE IF EXISTS joutes;
    CREATE DATABASE joutes;

**Note: DO NOT use an external program (e.g. Workbench) to synchronize the database model.**

Finally, seed the DB

```bash
$ php artisan migrate
$ php artisan db:seed
```

## Dev login
Voici le lien vers [la procédure de connection](https://github.com/CPNV-ES/Joutes-2020/wiki/Login-%C3%A0-l'application)

# Functionalities

[All functionalities already implemented](Fonctionnalité)

# Technical

[Documentation technical](Doc-technique)

# Deploy on SwissCenter
To deploy the project on swisscenter, you first have to merge to master and also have to push the public folder on github. Otherwise the project deployed won't have any js/css. Then, you need to make a new release.
Finally, you just have to run the commande : 
```
cap production deploy 
```
If you added some new restful routes, don't forget to add the ->register() function to them. It won't work otherwise.
# Docker

## Set up

Docker allows you to develop without needing to have PHP or Composer installed on your host environment.

All you need to do is install Docker **and** Docker Compose. [Check the official documentation for instructions.](https://docs.docker.com/)

## Make the containers work

The instructions to get a container up and running is very similar to how you would do it *normally*.

Make sure to have a `.env` file in the root of the project because it will get copied. Just use the `.env.example` file and rename it. You don't need to change anything.

```bash
# Note that you may (or may not) need to run the commands as sudo depending on your configuration.

# You do not need to pass the --build argument if you didn't change the Dockerfile.
sudo docker-compose up -d --build

sudo docker-compose exec web composer install

sudo docker-compose exec web npm install

sudo docker-compose exec web php artisan key:generate

sudo docker-compose exec web php artisan config:cache

sudo docker-compose exec web php artisan migrate

sudo docker-compose exec web php artisan db:seed

sudo docker-compose exec web npm run watch
```

When you are done for the day, it is recommended that you run `sudo docker-compose down`. When you want to start the project again, run `sudo docker-compose up`.

