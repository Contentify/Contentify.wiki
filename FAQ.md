## Does this CMS run with PHP 7?

Yes it should work. It has not been tested very well but so far there are no problems.

## Will you update to Laravel 5.3?

Yes. With Contentify 2.1 or higher. Please note that Laravel 5.3 expects PHP 5.6 or 7.0.

## Does this CMS provide a tournament module?

Yes an no. Yes, it has a simple tournament module but that's only to manage information _about_ tournaments. No, it does not have a module that allows you to create tournaments and users to take part in them. 

> UPDATE: Contentify 2 has a tournament module!

## Does this CMS use a frontend framework?

No, it does not use a frontend framework such as AngularJS. It uses jQuery and a library with some helper functions.

## How can I clear the cache?

You have two options:

1. Via console (terminal or SSH). Switch to the Contentify directory, then execute `php artisan cache:clear`.

2. Manually. Delete all files and directories in `storage/framework/cache`, `storage/framework/sessions` and `storage/framework/views`.

## How can I fight spambots?

Per default users that register are activated right away. You can change this behaviour: Open `app/Modules/Auth/Http/Controllers/RegistrationController.php` and set `AUTO_ACTIVATE` to false. If set to false, an admin has to activate new users manually. To activate a user, switch to the admin interface, open the users module page, find the user, click on the "edit" button and set the "activated" checkbox on true.

## How can I add social logins?

Social logins are not built-in (at least not for now, this may change in a future release). Nevertheless the CMS is well prepared. You may require the `Cartalyst\SentrySocial` or `Laravel\Socialite` package to get third party authentication support. Take a look at the official docs and/or watch this very helpful video tutorial: https://laracasts.com/series/whats-new-in-laravel-5/episodes/9

For adding authentication via Steam, [invisnik/laravel-steam-auth](https://github.com/invisnik/laravel-steam-auth) might be a good choice.

> NOTE: In Contentify 2, Steam login is built-in. Also, since Contentify 2 uses `Cartalyst\Sentinel`, you can no longer use `Cartalyst\SentrySocial`. You might want to use `Cartalyst\SentinelSocial` - but it's not open source. 

## Do you plan to extend language support?

There is no plan to extend language support. Contentify supports multiple interface languages but only one language per website for the contents. Also, English is the primary language. Very few text strings may not be translated at all.

## How can I generate all the favicons?

There are a lot of possible (fav)icons you may want to generate. If you have NodeJS and NPM installed, the [favicons](https://www.npmjs.com/package/favicons) package might help you out.

## How can I embed Twitch Streams?

Contentfiy has a module called `Streams` that supports the embedment of live streams. Twitch is on of the streaming platforms that are supported out-of-the-box. Unfortunately, Twitch decided at the 5th of May 2016 to [enforce the use of an API key](https://blog.twitch.tv/client-id-required-for-kraken-api-calls-afbb8e95f84) for requests to their API (called "Kraken"). Since then Contentify cannot connect to Kraken without _you_ setting up an API key. Sorry for the inconvenience - but please blame Twitch, not us. There is no work-around, you have to tell the CMS your Twitch key. These are the steps:

* Create a Twitch account or log in if you already have one
* [Register a new application](https://www.twitch.tv/kraken/oauth2/clients/new). Then copy the value of the field "Client-ID". This is your Twitch API key.
* Go to your Contentify website, log in, go to the admin interface, then go to the settings module and insert the key in the "Twitch API Key" field.

## How can I use Google ReCAPTCHA instead of the default captcha?

Please follow these instructions:

1. Go to the [Google ReCAPTCHA website](https://www.google.com/recaptcha/admin) and create your ReCAPTCHA.
2. Copy & paste the JS script code into the main layout: `resources/views/frontend/layout_main.blade.php`
3. Open the proper template. For example if you want to use ReCAPTCHA in the registration template: `app/Modules/Auth/Resources/Views/register.blade.php`. Replace the code for the default captcha with the code from the Google ReCAPTCHA website. Maybe you will want to adjust the layout of it a bit to make it look better.
4. Open the controller of the template. In this case, open `app/Modules/Auth/Http/Controllers/RegistrationController.php`. Find `Captcha::check(Input::get('captcha'))` and replace it with `Captcha::checkReCaptcha(Input::get('g-recaptcha-response'))`.
5. Open the config file `config/app.php` and set the value of the `recaptcha_secret` key to the server secret from the Google ReCAPTCHA website.

## Who is this daemon user?

The user with the ID 1 and the name `daemon` is created by the installer. It's a dummy user that is some kind of a representative of the CMS. It is not accessible, for no one. It does not have admin permissions. Please do not delete this user.