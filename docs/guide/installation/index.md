# Create a LUYA Application

The LUYA installation requires Composer. Please have a look at the [official Composer website](https://getcomposer.org/doc/00-intro.md) if you haven´t installed it on your system yet.

::: tip Video
See the [installation Video on Youtube](https://www.youtube.com/watch?v=Ybq878PMe_U).
:::

## Create Project

After setting up Composer, we execute the Composer command `create-project` to checkout the [luya-kickstarter](https://github.com/luyadev/luya-kickstarter) application, an **out of the box** LUYA setup to run your website directly. It is recommended to run the `create-project` command directly from your htdocs/webserver folder like this:

```sh
composer create-project luyadev/luya-kickstarter:^1.0
```

::: warning GitHub login credentials
During the installation you may be asked for the GitHub login credentials. This is normal, because Composer needs to get enough API rate-limit to retrieve the dependent package information from GitHub. For more details, please refer to the [Composer documentation](https://getcomposer.org/doc/articles/troubleshooting.md#api-rate-limit-and-oauth-tokens).
:::

The `create-project` command will create a folder (inside of your current folder, where the `composer create-project` command was executed) named **luya-kickstarter**. 

## Config

The Composer command also creates two files in the **configs** folder, which are not stored in Git: `env.php` from the template `env.php.dist`, and `cookie-key.php` with a random `cookieValidationKey` for this installation. If they are missing, for example after a `git clone`, run from the project root:

```sh
composer install
composer run-script post-create-project-cmd
```

Now enter your MySQL database in `configs/env.php`, the template contains an example. Do not enter it in `configs/config.php`, this file is stored in Git. It is recommended to open all config files once to change values and understand the behavior. In order to understand the config files, read more in the [environment configs section](/guide/installation/environments.html).

## Migrate and Import

After successfully setting up your database connection, you have to reopen your terminal and switch to your project directory and execute the **luya** binary files, which has been installed into your vendor folder by Composer as described below.

Run the migration files with the [migrate console command](/guide/app/console):

> Note: If the migration process failed, try to replace localhost with 127.0.0.1 in the database DSN configuration in `configs/env.php`.

```sh
./vendor/bin/luya migrate
```

> On Windows use: `php index.php migrate`

Build and import all filesystem configurations into the database with the [import console command](/guide/app/console):

```sh
./vendor/bin/luya import
```

> On Windows use: `php index.php import`

## Setup

Finally execute the [setup console command](/guide/app/console) command, which is going to setup a user, group and permissions:

```sh
./vendor/bin/luya admin/setup
```

> On Windows use: `php index.php admin/setup`

The setup process will ask you for an email and password to store your personal login data inside the database (of course the password will be encrypted).

> `./vendor/bin/luya health` will make a small check if several directories exist and readable/writable.

You can now log into the administration interface, e.g. `http://localhost/luya-kickstarter/public_html/admin` (depending on the location of the LUYA files).

> Check the [Installation Problems and Questions Site](/guide/installation/problems) if you have any problems with the LUYA setup.

## Docker (docker-compose)

When you run the LUYA Kickstarter with docker-compose (see the [docker-compose.yml](https://github.com/luyadev/luya-kickstarter/blob/master/docker-compose.yml) for more details) you start the Docker container by using

```
docker compose up -d
```

Afterwards all dependencies will be installed and a webserver including a database is running. When MySQL has started, run the migrate, import and setup commands:

```
docker compose exec luya_web ./vendor/bin/luya migrate
docker compose exec luya_web ./vendor/bin/luya import
docker compose exec luya_web ./vendor/bin/luya admin/setup
```

To run further commands use

```
docker compose exec luya_web ./vendor/bin/luya <console_command>
```

Since the Docker image is running on port 80, the docker-compose maps the internal [port 80 to your machines port 8080](https://github.com/luyadev/luya-kickstarter/blob/master/docker-compose.yml) so you can now access your website in the browser under `localhost:8080`.