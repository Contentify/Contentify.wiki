> This chapter deals with a part of the frontend development. The term "frontend" is ambiguous. If we talk about the frontend we refer to the frontend interface - in contrast to the backend (admin) interface. Therefore this chapter is named "JavaScript" instead of "Frontend".

All JavaScript files are located in the `public/vendor` directory. Include a JS script to a Blade template like so:

    {{ HTML::script('vendor/frontend.js') }}

You should at least include jQuery, html5shiv (for Internet Explorer support), Bootstrap and the Contentify framework. 

## framework.js

The Contentify framework script `framework.js` relies on jQuery. It provides access to useful variables and methods such as:

* *baseUrl*: The base URL of the website, e. g. `http://localhost.com/contentify/`
* *assetUrl*: The URL of websites assets (the public directory of the website), e. g. `http://localhost.com/contentify/` Note that `baseUrl` and `assetUrl` are most likely the same - but there is no guarantee so you should always use `assetUrl` for assets.
* *locale*: The locale of the current user, e. g. `en`
* *date-format*: The localised date format of the current user, e. g. `d.m.Y`
* *translations*: Object with translations. The object is a JSON object created from the array in the `resources/lang/<user_locale>/app.php` language file. Therefore it contains all translations that are stored in that file. Use it to dynamically translate text with JavaScript. Example: `contentify.translations.yes` translates the word "Yes" to the language chosen by the user.
* *formatDate*: A method that can format dates. Example: `contentify.formatDate(new Date(), contentify.dateFormat)`
* *templateManager*: A very simple template manager. Add templates that include variables and retrieve them with those variables rendered. Examples: `contentify.templateManager.add('example', '<div>%%var&&</div>')` adds a template and `contentify.templateManager.get('example', {var: 'Hello World!'})` retrieves it
* *alert*: Creates a UI alert in [Bootstrap style](https://getbootstrap.com/docs/3.4/components/#alerts). Example: `contentify.alert('success', 'This is an example alert!')` or shorter `contentify.alertSuccess('This is an example alert!')`
* *fontIcon*: Returns HTML code for a FontAwesome font icon. Example: `$icon = contentify.fontIcon('rocket');`
* Adds support for text form fields that have the `numeric-input` class. These fields will only accept numbers but they won't show special controls the way input fields with the type attribute set to "numeric" do.
* Adds support for Bootstrap modal dialogue. Example: `contentify.modal('Hello World', 'What a wonderful morning');`
* Adds support for spoilers
* Adds support for filter UI elements
* Adds support for responsive tables (so called "no more tables" tables)

It also automatically adds the CSRF token to all AJAX requests.

Modules that provide JS scripts will include them on their own. You do not have to include them (or to care about them at all as long as you encapsulate all of your code to objects).