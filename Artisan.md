[Artisan](http://laravel.com/docs/artisan) is Laravel's command line tool (CLI). Open a console window (`cmd.exe` on Windows), navigate to the application root directory and type in commands.

## List Of Commands

Type in `php artisan` to display a list of all commands that are available.

## Maintenance

Type in `php artisan down` to enable maintenance mode. Type in `php artisan up` to bring the application online again. The default template for maintenance mode responses is located in `resources/views/errors/503.blade.php`.

## Routes

Type in `php artisan route:list` to display a list of all routes.

## Generate Forms

Type in `php artisan generate:form <name> <table>` to generate a form template from a database table. The name parameter defines the template's file name. For example, 'test' creates a template named `resources/views/test.blade.php`.

## Execute Jobs

Type in `php artisan jobs` to execute those jobs of the pool that do not need a cooldown. `Jobs` is a PHP package that deals with job execution. Normally a cron job calls this command to trigger the execution of these jobs. One example of a job is the job that updates information about the live streams that are managed by the `Streams` module. Read more on the package's [GitHub page](https://github.com/chriskonnertz/Jobs).

## Compile LESS

There is also a command to compile the theme's frontend and the backend LESS files to CSS files. Just call `php artisan less:compile` to run the command. As an alternative you might achieve the same effect in the admin backend in the config module by clicking on the "Compile LESS" button.