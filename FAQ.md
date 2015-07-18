## How Can I Fight Spambots?

Per default users that register are activated right away. You can change this behaviour: Open `app/Modules/Auth/Http/Controllers/RegistrationController.php` and set `AUTO_ACTIVATE` to false. If set to false, an admin has to activate new users manually. To activate a user, switch to the admin interface, open the users module page, find the user, click on the "edit" button and set the "activated" checkbox on true.

## How Can I Add Social Logins?

Social logins are not built-in (at least not for now, this may change in a future release). Nevertheless the CMS is well prepared. You may require the `Cartalyst\SentrySocial` or `Laravel\Socialite` package to get third party authentication support. Take a look at the official docs and/or watch this very helpful video tutorial: https://laracasts.com/series/whats-new-in-laravel-5/episodes/9

For adding authentication via Steam, [Ehesp\Steam-Login](https://github.com/Ehesp/Steam-Login) might be a good choice.

## Do You Plan To Extend Language Support?

There is no plan to extend language support. Contentify supports multiple interface languages but only one language per website for the contents. Also, English is the primary language. Some text strings may not be translated at all.