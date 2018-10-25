So you are a developer and you just have arrived here. How can you start developing websites with this CMS? In this chapter, we will try to give an answer to this essential question.

## The Base Layout

The `resources/views` folder contains all the "global" template files. They are either plain PHP files (\*.php) or [Blade](Blade) templates (\*.blade.php). The most important subdirectory is called `frontend`and it contains those templates that belong to the frontend. There you will find a file named `layout_main.blade.php`. This is, you guessed it, the main layout of the website. 

> Controllers that extend the `FrontController` or the `BackController` (or in general the `BaseController`) have a protected attributed called `layout` that defines the name of the layout template. You may overwrite it statically or change it at runtime by calling the `setupLayout($layoutName)` method of the controller. That way you can use another layout template than the default one.

Most likely you want to adjust it to the needs (primarily the design and layout) of your website. We recommend keeping its content as a start. It contains a lot of important and/or useful stuff. Only remove (or modify) the example HTML markup (the header and the sidebar) but keep the rest.

> When we talk about "frontend" or "backend" we are referring to interfaces. The frontend interface is what is visible and accessible for everyone: visitors, users, etc. The backend interface is only accessible by administrators.

## Adding Assets

The `/public` directory contains all those files that should be accessible from the outside. This is where the CSS files, the JS files, the images and the upload files life. 

* If you want to add images to the website place them into the `public/img` directory. Images that belong to the CMS are located in the `/public/theme` directory.
* JavaScript files life in the `/public/vendor` directory. The main layout includes jQuery, [`framework.js`](JavaScript) and `frontend.js` by default.
* CSS files are located in the `/public/css` directory. The main layout includes `base.css` and `frontend.css` out of the box. `base.css` defines some general styling and is also included by the backend stylesheet, `backend.css`.
* We use [LESS](http://lesscss.org) as CSS pre-compiler. The LESS files are located in `/resources/assets/less`. You need a LESS compiler to compile LESS files to CSS files, for example [Grunt](http://gruntjs.com/). A `Gruntfile.js` is included in the root directory. If you do not want to use LESS you may directly edit the CSS files.

Remember that Laravel and Blade provide classes (such as `Form` and `HTML`) and helper functions (such as `url` and `asset()`) to deal with form elements, URLs, assets and so on. You should use them instead of hard-coding HTML form markup and URLs.

Contentify delivers several [widgets](Widgets). They are handy little helpers that make it a piece of cake to display certain content. Take a look into the `controllers` directories of the modules to find them. For example, the forums widget - that shows the latest forum threads - lives in `app/Modules/Forums/Http/Controllers/LatestThreadsWidgets.php`.

## Helpful Little Helpers

* If you use the default `layout_main.blade.php` the page container element has two CSS classes: `page-<controllername>`and `<templateClass>`. You may (and should) use these in your stylesheets to refer to styles that belong to a controller page or a specific template.
* Remember that you can use the `trans('app.object_<objectname>')` Blade function to translate the names of modules and controllers. For example: `{{ trans('app.object_streams') }}` echoes `Streams` if the interface language is set to English.
* Use the `HTML::fontIcon()`method to insert font icons. For example: `{!! HTML::fontIcon('rocket') !!}`

## Start To Code

Contentify aims to provide as many features as possible out of the box. But it's meant to be a solid basement, not an all-in-one solution suitable for every purpose. If you reach its boundaries - expand them! One of our primary goals is to make customization as convenient as possible. 

Therefore, don't hesitate to create your own widgets or even [modules](Modules). Integrate the CSS framework of your choice, for example, Bootstrap. It's easy since the HTML files are prepared for Bootstrap. Utilize the power of [Composer](https://getcomposer.org) and [Packagist](https://packagist.org): Choose of thousands of packages that are easy to install since Laravel comes with Composer support. There is even more: Enjoy hundreds of packages that are developed [especially for Laravel](http://packalyst.com).

## Extending the CMS

### Overwriting Module Routes

Routes that are defined in the `app/Htpp/routes.php` file overwrite routes of modules if they share the same route path. So let's imagine you want to modify the `getIndex()` method of the `App\Modules\Contact\Http\Controllers\ContactController` to pass additional data to the contact form view. Instead of editing the method itself create a new route in `app/Http/routes.php` to overwrite the original route:

    Route::get('contact', function()
    {
        // do something
    });

Well, it's not always that simple. Even in this example, we face a challenge: We don't have access to controller methods. Since we are not inside a controller context we can't call `$this->pageView()` in the way the original method does. We have to create a new controller that extends the `BaseController` or even the `ContactController` class and implement the method there:

    // app/Http/routes.php:
    Route::get('contact', 'app\Http\Controllers\MyContactController@getIndex');

    // app/Http/controllers/MyContactController.php:
    <?php

    class MyContactController extends App\Modules\Contact\Http\Controllers\ContactController {

        public function getIndex()
        {
            $extraData = array('exampleValue' => 123);
            $this->pageView('contact::form', $extraData);
        }

    }