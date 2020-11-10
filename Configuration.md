# Configuration

| Option | Purpose| Example |
|---|---|---|
| APP_NAME | The title of the app | "Buchungssystem für Arbeitsplätze" |
| APP_OWNER | The owner of the app, used in confirmation mail | "Universitätsbibliotheken der TU und UdK" |
| APP_ENV | Whether the app shows detailed errors or not | local/production |
| APP_KEY | Leave empty. Set by the application in the next installation step | Hash value |
| APP_DEBUG | Whether the app shows detailed errors or not | false |
| APP_URL | The base URL of the application | https://example.org/platzbuchung |
| APP_VERSION | The current version of the app  | 1.1 |
| APP_LOGO | The path to the logo file | images/logo.svg (points to public/images directory) |
| ADMIN_USER | The admin username to setup | groot |
| ADMIN_PASSWORD | The admin password to setup | gr00t! |
| ADMIN_EMAIL | The admin email address to setup | info@example.org |
| TELESCOPE_ENABLED | Whether the debug tool Telescope" should be available under &lt;APP_URL&gt;/telescope | false
| AUTH_ENDPOINT | Our external authentication server | "https://external.auth.webservice"
| AUTH_METHOD | Authentication type | possible: "alma", "paia" (GBV), "eloquent" (laravel built-in authentication system)
| REPORT_PROCESS_SERVER_HOST | Remote processing server host without protocol, for SCPing the user report to a remote server (see below) | "remote.process.server" |
| REPORT_PROCESS_SERVER_USER | Remote processing server SSH user, for SCPing the user report to a remote server (see below) | "remote.process.server.ssh.user" |
| REPORT_PROCESS_SERVER_FILE_PATH | Remote processing server file path, for SCPing the user report to a remote server (see below) | "/filepath/at/remote/process/" |
| REPORT_PROCESS_SERVER_FILE_NAME_PATTERN | Remote processing server file name pattern, for SCPing the user report to a remote server (see below). `[LOCATION]` and `[DATE]` get replaced with the given command arguments (see below). | "filename_[LOCATION]_[DATE].file_extension" |
| STATS_REPORT_SUBJECT | Mail subject for daily statistics (see below) | "Tagesstatistik Buchungssystem" |
| STATS_REPORT_RECIPIENT | Mail recipient(s) for daily statistics (separate multiple with comma) | info@example.org |
| LOG_CHANNEL | The default channel, pointing to &lt;APP_DIR&gt;/storage/logs/laravel.log | stack |
| DB_CONNECTION | Your database engine, check out [supported drivers](https://laravel.com/docs/7.x/database) | mysql |
| DB_HOST | Your database host | 127.0.0.1 |
| DB_PORT | Your database port | 3306 |
| DB_DATABASE | Your database name | platzbuchung |
| DB_USERNAME | Your dedicated database user | groot |
| DB_PASSWORD | Your dedicated database user's password  | gr00t! |
| MAIL_MAILER | Your mail driver, check out [supported drivers](https://laravel.com/docs/7.x/mail) | smtp |
| MAIL_HOST | Your mail server | localhost  |
| MAIL_PORT | Your mail server port | 587 |
| MAIL_USERNAME | Your mail server user | groot |
| MAIL_PASSWORD | Your mail server user's password | gr00t! |
| MAIL_ENCRYPTION | Your mail server encryption type | tls |
| MAIL_FROM_ADDRESS | Sender email address for confirmation mails | info@example.org |
| MAIL_FROM_NAME | Sender name for confirmation mails | "Buchungssystem" |
