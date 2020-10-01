#### Navigation

- [Introduction](#introduction)
- [Set Up with Docker](#set-up-with-docker)
    - [Automatic Set Up](#automatic-docker-set-up)
    - [Manual Set Up](#manual-docker-set-up)
    - [Handy Commands](#handy-commands)
- [Set Up in Existing Environment](#set-up-in-existing-environment)

## Introduction

This document will outline setting up the code on your local machine.  Before you get started, you will need to be comfortable with using a command prompt.  If you are not familiar with it, you can check out these tutorials:

- [Command Line for Beginners - Linux](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview)
- [The Linux Command Line EBook](http://linuxcommand.org/tlcl.php)

You should also ensure that you have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) running on your machine.  Once you do, open up your command prompt and change to the directory where you want the code to reside.  Then clone the code to your machine:

```
git clone https://github.com/MobMin/digital_atlas.git digital_atlas
```

Next, change to the new directory.

```
cd digital_atlas
```

Then checkout the branch you want to set up.  If you are not sure, read our [branching strategy documentation](https://contribute.missionaldigerati.org/#which-branch).

```
git checkout BRANCH-NAME
```

Now, there are two ways you can set up the code.  The first is using Docker which will not require PHP, MySQL and Apache running on your local device.  If you already have these libraries set up, you can skip down to [manual instructions](#user-content-manual-instructions) below.

:point_up: [Back to the Top](#navigation)

## Set Up with Docker

These instructions explain setting up the code using [Docker](https://www.docker.com/). [Docker](https://www.docker.com/) provides an easy way to get up and running on this project without having a development environment set up.  First, you need to download and install [Docker](https://www.docker.com/).  Once downloaded, start running the Docker application, then return to your command prompt. _Make sure you are in the project folder!_ 

First, we need to set up [Laravel's](https://laravel.com/) environment variables.

```
cp .env.dev .env
```

Now you have two options to set up the code base: automatic or manual.

:point_up: [Back to the Top](#navigation)

### Automatic Docker Set Up

In the code repository, we provide a bash script that runs all the necessary commands to set up the code base.  Just run the following command:

```
./docker/setup.sh
```

If it does not run, you may need to set the permissions on the file. Then fire it again.

```
chmod +x ./docker/setup.sh
./docker/setup.sh
```

Once completed, you can visit [http://localhost:8080/](http://localhost:8080/) to see your local version of the code.

:point_up: [Back to the Top](#navigation)

### Manual Docker Set Up

To set it up manually, you need to first start and build the Docker instances.

```
docker-compose up -d --build
```

Next you need to install all the [Composer](https://getcomposer.org/) libraries.

```
docker-compose run --rm da_composer install
```

Then install all the [NPM](https://www.npmjs.com/) dependencies.

```
docker-compose run --rm da_npm install
```

Now build all the javascript and SASS assets.

```
docker-compose run --rm da_npm run dev
```

Next we need to migrate and seed the database.

```
docker-compose run --rm da_artisan migrate
docker-compose run --rm da_artisan db:seed
```

Once completed, you can visit [http://localhost:8080/](http://localhost:8080/) to see your local version of the code.

:point_up: [Back to the Top](#navigation)

### Handy Commands

Now that you have the project set up, you will only need to start and stop the Docker instances to work on the project.  To start the Docker instances, first start the Docker application.  Then on the command prompt, change to the root directory for the code. Simply run the following to start up the instances:

```
docker-compose up -d
```

To stop the instances, simply run the following command.

```
docker-compose down
```

:point_up: [Back to the Top](#navigation)

## Set Up in Existing Environment

These instructions assume you have PHP, MySQL and Apache running on your machine. _In order to use these manual instructions, you will need to ensure they meet all of [Laravel's requirements](https://laravel.com/docs/8.x#server-requirements)._  You will also need to install the following libraries:

- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/en/)

In your command prompt, verify you are in the project's root directory.  First, we need to set up [Laravel's](https://laravel.com/) environment variables.

```
cp .env.dev .env
```

Edit the **.env** file to reflect your current set up.  Now install all the [Composer](https://getcomposer.org/) libraries.

```
composer install
```

Then install all the [NPM](https://www.npmjs.com/) dependencies.

```
npm install
```

Now build all the javascript and SASS assets.

```
npm run dev
```

Next we need to migrate and seed the database.

```
php artisan migrate
php artisan db:seed
```

Visit the site on your local device, and it should be up and running.

:point_up: [Back to the Top](#navigation)
