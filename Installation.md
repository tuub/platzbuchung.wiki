# Requirements
- PHP 7.2
- Database
- npm
- the will and time to adjust some things ;)

# Webserver

Entry point for the application is `public/index.php`. Your webserver config should point to this location.

# Steps

First you install the application by running: composer install.

You will then need to add an .env file with your configuration. A boilerplate config file is provided as `.env.example`. Just do a simple `cp .env.example .env` and tweak the latter to your needs. See [[Configuration]] for the juicy details.

After setting everything up, do this:

````
php artisan key:generate
php artisan jwt:secret
php artisan migrate

npm install
npm run prod
````	

