We query an external webservice for authentication via TLS-secured CURL. Due to GDPR 
we only save the user data that is absolutely needed for running the application in the 
application database. Custom authentication drivers are 
* [app/Auth/AlmaUserProvider.php](app/Auth/AlmaUserProvider.php)
* [app/Auth/PaiaUserProvider.php](app/Auth/PaiaUserProvider.php) (contributed by [Tobias Zeumer](https://github.com/tzeumer))

Chances are big that you'll use another road here. Laravel framework 
provides a convenient way for adding custom-tailored authentication 
[which is described here](https://laravel.com/docs/7.x/authentication). 

Even Shibboleth authentication is possible. We've already done it successfully in the past and
in another project with [this library](https://github.com/razorbacks/laravel-shibboleth).

### Built-in authentication
You could also use the built-in authentication system with local database 
tables as the main source. This even provides scaffolding so you should be 
ready to go in no time.

1. In [.env](.env.example), set `AUTH_METHOD` to 'eloquent'
2. You will need to put back the password field to the users table (which we removed). Just create a new migration:
    ````
    php artisan make:migration add_password_to_users
    ````
    This creates a new file inside [database/migrations](database/migrations) directory, where you put the following:
    ````
    [...]
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('password');    
        });
    }
    [...]
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('password');
        });
    }
    ````
3. [Check out the documentation for scaffolding](https://laravel.com/docs/7.x/authentication)
