# User report
In case of a COVID-19 infected client or a zombie apocalypse, this is the command to run:
````
php artisan platzbuchung:user-report <LOCATION_UID> <DATE>
````
In our case, it assembles a separated list of checked-in users for a given location UID (e.g. 'zb', see administration) and a given date 
from the application database which is then sent to another server for enrichment with
other personal data (which we don't store due to privacy reasons). Check out 
[app/Console/Commands/GenerateUserReport.php](app/Console/Commands/GenerateUserReport.php) 
for adjustments.

# Daily stats
````
php artisan platzbuchung:daily-stats <LOCATION_UID> <DATE>
````
Uses the internal scheduler. Uses the given location UID (e.g. 'zb', see administration) and the given date or, if omitted, the current date. Sends a mail to the configured recipient(s), see above. Best used with a cron job like this:
````
* * * * * cd /your/application/directory && php artisan schedule:run >> /dev/null 2>&1
````
The command frequency can be configured here: [app/Console/Kernel.php](app/Console/Kernel.php).

# Batch-add time slots
If you have your location(s) and the accompaning resource(s) ready you can add time slots in batch mode. Pretty conveniet for larger edit and much faster than going through the admin GUI.
````
php artisan platzbuchung:add-timeslots
````
You'll interactively get asked several questions to add your  time slots as you need them.

# GDPR deletion
````
php artisan platzbuchung:cleanup-userdata
````
Uses the internal scheduler. Vacuums the database and deletes

* bookings with deletion date older than 30 days
* users with last login older than 30 days

Best used with a cron job like this:
````
* * * * * cd /your/application/directory && php artisan schedule:run >> /dev/null 2>&1
````
The command frequency can be configured here: [app/Console/Kernel.php](app/Console/Kernel.php).
