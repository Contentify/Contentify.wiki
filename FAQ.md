## Does this CMS provide a tournament module?

Yes an no. Yes, it has a simple tournament module but that's only to manage information _about_ tournaments. No, it does not have a module that allows you to create tournaments and users to take part in them. Creating a whole tournament module is a huge challenge and there is no plan to do this now or in the future.

## Does this CMS use a frontend framework?

No, it does not use a frontend framework such as AngularJS. It uses jQuery and a library with some helper functions.

## How can I fight spambots?

Per default users that register are activated right away. You can change this behaviour: Open `app/Modules/Auth/Http/Controllers/RegistrationController.php` and set `AUTO_ACTIVATE` to false. If set to false, an admin has to activate new users manually. To activate a user, switch to the admin interface, open the users module page, find the user, click on the "edit" button and set the "activated" checkbox on true.

## How can I add social logins?

Social logins are not built-in (at least not for now, this may change in a future release). Nevertheless the CMS is well prepared. You may require the `Cartalyst\SentrySocial` or `Laravel\Socialite` package to get third party authentication support. Take a look at the official docs and/or watch this very helpful video tutorial: https://laracasts.com/series/whats-new-in-laravel-5/episodes/9

For adding authentication via Steam, [Ehesp\Steam-Login](https://github.com/Ehesp/Steam-Login) might be a good choice.

## Do you plan to extend language support?

There is no plan to extend language support. Contentify supports multiple interface languages but only one language per website for the contents. Also, English is the primary language. Very few text strings may not be translated at all.

## How can I generate all the favicons?

There are a lot of possible (fav)icons you may want to generate. If you have NodeJS and NPM installed, the [favicons](https://www.npmjs.com/package/favicons) package might help you out.