> **ATTENTION**: This chapter is WIP and it it refers to the upcoming version 3 _only_!

Contentify follows the modern principle of seperation between custom and vendor code. In simple words, from your point of view, (almost) the whole Contentify code is vendor code that you should not touch. Why? Because updates would overwrite your changes so you had to re-apply them manually after each update. Ewww... 

Before Contentify 3.0 it was challenging to modify the CMS without touching the code of Contentify. This has been improved with Contentify 3.0. In this chapter we will discuss how to enhance Contentify in a way that is update-safe.

## Never touch vendor code

This is the one and only rule to follow. Never touch vendor code! This is true for PHP code, JavaScript code, HTML code and even CSS code. When ever you want to change a part of Contentify and you believe you have to touch Contentify's code for this... don't. Do not touch vendor code. You have to figure out a way to achieve your goal without touching the vendor code. How? We will try to give you the tools to avoid touching vendor code in the following sections.

## Overwriting CSS/LESS and JavaScript code

When you want to cahnge the style of your website, the first place to do so is in the settings page of your website. It offers a section where you can add custom LESS code and custom JavaScript code.

> Your custom LESS code will be compiled to CSS code and then published in the `public/css` folder.

If you plan to make extensive changes to the CSS/LESS code, we recommend that you create your own [theme](Themes).

## Overwriting PHP code

You should never directly change Contentify's PHP code. Especially do not touch the code in the `contentify` subfolder and in `app/Modules` since this code usually changes with every update of Contentify. Feel free to modify the PHP config files in the `config` subfolder though.

Instead, only write or change code in your own modules. Modules are Contentify's plugins. So when you want to change Contentify's code you should do it indirectly by writing code in your own module that overwrites the behaviour of Contentify. Wait a second... your own module? Yep. No worries, we have already prepared a default custom module, so you do not have to create a new module by your own. This custom module will not be overwritten by updates so it is update-safe.

### Overwriting Module Routes

Routes that are defined in the `routes/web.php` file overwrite routes of modules if they share the same route path. So let's imagine you want to modify the `getIndex()` method of the `App\Modules\Contact\Http\Controllers\ContactController` to pass additional data to the contact form view. Instead of editing the method itself create a new route in `routes/web.php` to overwrite the original route:

```php
Route::get('contact', function()
{
    // do something
});
```

Well, it's not always that simple. Even in this example, we face a challenge: We don't have access to controller methods. Since we are not inside a controller context we can't call `$this->pageView()` in the way the original method does. We have to create a new controller that extends the `BaseController` or even the `ContactController` class and implement the method there:

```php
// routes/web.php:
Route::get('contact', 'app\Http\Controllers\MyContactController@getIndex');
```

```php
// app/Http/controllers/MyContactController.php:
<?php

class MyContactController extends App\Modules\Contact\Http\Controllers\ContactController {

    public function getIndex()
    {
        $extraData = array('exampleValue' => 123);
        $this->pageView('contact::form', $extraData);
    }

}
```

## Events

Laravel comes with an integrated [event system](https://laravel.com/docs/5.5/events). Contentify uses this event system to trigger events when important things happen. You can create you own [listener class](https://laravel.com/docs/5.5/events#defining-listeners) that then listens to an event and does something when the event is triggered. The cool thing is that you do not have to modify Contentify's code to add your own listener, so this is update-safe. When we change Contentify's code we will try to leave all events untouched so that you can rely on them. If we have to change or remove an event we will add a note to the release of the new version.

> You think that a specific event is missing? Let us know, and if we agree that it is missing we will add it!

All of Contentify's built-in events use a constant for the name of the event, for example:
```php
/**
 * Name of the event that is fired when the fields have been built
 */
 const EVENT_NAME_CUP_SEEDED = 'contentify.cups.cupSeeded';
```

Now you might think: "Great, so I can use this constant in my event listener!" Well, unfortunately it's not that simple. What if the module that fires the event is missing? Then your attempt to access the constant would cause a fatal error! Therefore we recommend to copy and past the name itself instead of using the constant. This is really ugly but decouples your code from the other module.

> Do you wonder how to find Contentify's built-in events? The poor man's solution is to use a text editor and let it do a search for `dispatch(` in the `app` and `contentify` folder. These `dispatch()` calls usually pass a payload that you can manipulate in your event listener. As of Laravel 5.8 (which is not yet used by Contentify) there is the `php artisan event:list` console command that lists all the events discovered in the CMS.

Note that Laravel has [built-in Eloquent events](https://laravel.com/docs/5.5/eloquent#events). So whenever something changes the persistence state of an Eloquent model, Laravel will fire an event that you can listen to. For example there is an event that is fired whenever a model is updated. Listening to such events is a great way to manipulate data of models without touching Contentify's code.

## Still do not know how to achieve your goal?

Feel free to [ask](https://github.com/Contentify/Contentify/issues) us! We know that it is a challenge to modify Contentify without touching it's core code, so we are here to help.