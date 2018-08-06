# Quick start guide


## Minimum requirements

```shell
$ php --version
PHP 7.2
$ composer --version
composer 1.6
$ mysql --version
mysql 5.7
$ phpunit --version
PHPUnit 6.5.5
```

## Install

Install repo with composer

```shell
$ git clone https://github.com/ProgramoErgoSum/api.asociacion
$ composer install
```

Generate private and public phrase pass JWT_PASSPHRASE (.env)

```shell
$ openssl genrsa -out config/jwt/private.pem -aes256 4096
$ openssl rsa -pubout -in config/jwt/private.pem -out config/jwt/public.pem
```

Create database and update scheme (.env) with fixtures

```shell
$ php bin/console doctrine:database:drop --force
$ php bin/console doctrine:database:create
$ php bin/console doctrine:schema:update --force
$ php bin/console doctrine:fixtures:load --no-interaction
```

Run API RESTFul

```shell
$ php bin/console server:run
localhost:8000/api/doc
```