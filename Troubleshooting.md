This chapter deals with solutions for common errors and issues.

## Register Globals Exception

If a "Directive 'register_globals' is no longer available in PHP" exception is thrown please check your `php.ini`. Make sure `register_globals` is set to `off`.

## Route Not Found

If a `NotFoundHttpException` is thrown please check that there is no unkown class and you did not miss to update the autoloader. The `php composer.phar dumpautoload` console command refreshes the autoloading classmap for classes that cannot be loaded via PSR-4 autloading.

## Form Field Value Not Saved

If the value of a form field is not saved check if the name of the field is listed in the `fillable` array of the model.

## Installation: Execution time exceeded

If PHP cancels the database setup with a "Maximum execution time of 30 seconds exceeded" exception this means creating the database is too time-consuming. Unfortunately creating the database is **very** time-consuming. If it's running on systems with little computing power the script can exceed the execution time limit. There are two solutions:

* Try to increase the excution time: Open the `php.ini` config file and set [max_execution_time](http://php.net/manual/de/info.configuration.php#ini.max-execution-time) to an appropriate value (or simply set it to 0).
* Use one of the links below that bring you to a gist with an SQL dump file with a database that's ready for use. Import this file, for example with [PHPMyAdmin](http://www.phpmyadmin.net/).
    * Beta Four: https://gist.github.com/chriskonnertz/3420d46b0c2f76080a67
    * Release Candidate: https://gist.github.com/chriskonnertz/c15b9ed634a4d7a38668

## The Website Is Slow

Try to disable those modules your websites does not use. Open the `app/Modules/ModuleName/module.json` of each of those modules and set the `enabled`property to `false`. Then clear the application cache: `php artisan cache:clear`

## I Can't Use Route Caching

Yes. That's a limitation of the Laravel framework. It can only cache controller based routes, but the CMS uses global Closure routes as well. The good news is, it does not matter. Research has shown that activating the route cache (after temporarily removing the Closure routes) does not speed up the execution time.

## CSRF Token Missmatch Exception

Make sure the `upload_max_filesize` PHP config value is set to a value that matches the size of the file you try to upload. Also ensure `upload_max_filesize` is not higher than `post_max_size`. If so, open the `php.ini` and set both value to the same value that at least has the same size as the size of your upload.

## MySQL: Foreign Key Constraint Fails

If a "foreign key constraint fails" exception is thrown, check if Eloquent is trieing to set the value of an attribute that is a foreign key to "" (empty string) instead of `null`. For example `<select>` elements may return an empty string to signalize `null`. But Eloquent does not convert it to  `null` automatically. Create a [mutator](http://laravel.com/docs/5.1/eloquent-mutators) to solve the problem. Example: [Stack Overflow link](http://stackoverflow.com/questions/23450953/laravel-nullable-foreign-keys#23451155)

## PHP: Maximum Function Nesting Level Reached

The exception (e. g. "Maximum function nesting level of '100' reached, aborting!") is caused by XDebug. It's not a bug of Laravel or the CMS. Open your `php.ini` and change (or add if it does not exist) `xdebug.max_nesting_level` to a value higher than 100, for instance 512 (that's what [Laravel Homestead](https://github.com/laravel/settler/blob/master/scripts/provision.sh#L125) uses), or update XDebug since it uses a higher default value in newer versions.
