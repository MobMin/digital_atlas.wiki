#### Navigation

- [Introduction](#introduction)
- [Building a Widget](#building-a-widget)
    - [Widget File Structure](#widget-file-structure)
    - [Widget Configuration](#widget-configuration)
    - [Generating a Command](#generating-a-command)
    - [Generating a Migration](#generating-a-migration)
    - [Generating an Eloquent Model](#generating-an-eloquent-model)
- [Widget Filtering](#widget-filtering)
- [Default Libraries](#default-libraries)
    - [Bootstrap](#bootstrap)
    - [Font Awesome Free](#font-awesome-free)
    - [JQuery](#jquery)
    - [Chart.js](#chartjs)
    - [Add Libraries](#add-libraries)
- [Final Thoughts](#final-thoughts)

## Introduction

The [Digital World Atlas](https://digitalworldatlas.com) uses a plugin system, called widgets, to display content on a country's detail page. These widgets import data from a particular source, and then displays that data in one or more blocks of content.  Here is a screenshot of India's detail page:

<p align="center">
<img width="800" src="https://contribute.missionaldigerati.org/assets/img/screenshots/digital-atlas-widgets.png">
</p>

In the screenshot, you can see the following widgets have been enabled:

- **Joshua Project** - Pulls content on a weekly basis from the [Joshua Project API](https://api.joshuaproject.net/), and displays the people group and religion data for the country.
- **Maps** - Does not import any data but displays a map of the country.
- **Population** - Imports a CSV from the [United Nations](https://www.un.org/) and displays the population for the last five years.
- **Internet Usage** - Imports a CSV from [World Bank](https://data.worldbank.org/) and displays internet usage data. 
- **Mobile Subscriptions** - Imports a CSV from [World Bank](https://data.worldbank.org/) and displays mobile subscription data. 
- **Broadband Subscriptions** - Imports a CSV from [World Bank](https://data.worldbank.org/) and displays broadband subscription data.

Each widget loads independently using an asynchronous call to the widget's controller enabling the page to load fast.  As for code, each widget is self contained in it's own directory in the `app/Widgets` main directory.  Since everything is self contained, you can easily add or remove widgets from the site.  Here is a brief explanation on how to do that.

:warning: _Make sure to check the README.md for each widget since they may include additional steps you may need to take._

**Add a Widget**

1. Drop the widget code into the `app/Widgets` directory.
2. Add the widget to the providers array in the `config/app.php` file.
3. Add the widget to the details page in `resources/views/countries/show.blade.php`.
4. Migrate the database.
5. Publish the configuration file, and edit the settings to fit your site.

**Remove a Widget**

1. Remove the widget code from the `app/Widgets` directory.
2. Remove the widget from the providers array in the `config/app.php` file.
3. Remove the widget from the details page in `resources/views/countries/show.blade.php`.

Since all of the widget code is self contained in the `app/Widgets` directory, **you cannot use Laravel's standard generators to create skeleton code**.  We have developed custom Artisan commands to handle widget code generation.  We will now focus our attention on each of the available commands.  I just want to take a moment and thank the team that developed [arrilot/laravel-widgets](https://github.com/arrilot/laravel-widgets) that makes the widget system possible. :punch:

:point_up: [Back to the Top](#navigation)

## Building a Widget

Thanks to the power of [Laravel's Artisan](https://laravel.com/docs/8.x/artisan) tool, their command line tool, we can generate a widget very easily.  Simply open a command line, and change to the document root of this project.  Then run the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan project:make:widget WIDGET_NAME
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan project:make:widget WIDGET_NAME
```

:warning: _Replace WIDGET_NAME with the name of your widget in [snake_case](https://en.wikipedia.org/wiki/Snake_case) or [PascalCase](https://techterms.com/definition/pascalcase)._

Once you run this command, a skeleton of a widget code base will be generated in `app/Widgets/WIDGET_NAME/` directory.  Let's look at what it creates.

:point_up: [Back to the Top](#navigation)

### Widget File Structure

If you look at the generated code, you will see a directory structure similar to this.  In this example, my widget is named **Maps**.

```
app/Widgets/Maps/
|
+-- Commands
|
+-- Migrations
|
+-- Models
|
+-- Translations
|   |
|   \-- en
|      |
|      \-- widget.php
|
+-- Views
|   |
|   \-- maps_widget.blade.php
|
+-- Config.php
|
+-- COPYING
|
+-- README.md
|
+-- MapsServiceProvider.php
|
+-- MapsWidget.php
```

Here are the details about the folder structure:

| Directory | Description |
|-----------|-------------|
| Commands | This directory stores all of your [Laravel Artisan commands](https://laravel.com/docs/8.x/artisan#command-structure). |
| Migrations | This directory stores all of your [Laravel database migrations](https://laravel.com/docs/8.x/migrations#introduction). |
| Models | This directory stores all of your [Laravel Eloquent models](https://laravel.com/docs/8.x/eloquent#defining-models). |
| Translations | This directory stores all of your [Laravel translation files](https://laravel.com/docs/8.x/localization#defining-translation-strings).  You will find one translation file that contains the English translations for your widget. |
| Views | This directory stores all of your [Laravel view files](https://laravel.com/docs/8.x/views#creating-views).  You will find one view in this file that represents the view of the widget. |
| Config.php | This is the configuration file for your widget. When the developer installs the widget, they can publish this config file to the config directory, and make changes to the settings. |
| COPYING | The GNU general public license. |
| README.md | A description of the widget, and details on how to install, remove, and import data.  It should also include attributions for where the content is retrieved from. |
| MapsServiceProvider.php | This is the main [Laravel service provider](https://laravel.com/docs/8.x/packages#service-providers) for the widget. |
| MapsWidget.php | The main controller for the widget. |

Later in this doc, we will cover how to generate many of these files, but I would like to take a moment and discuss the **MapsWidget.php**.  Inside this file you will find a run method. This is the method called to retrieve your widget's view.  You can use this method to find data in the database, and send it to the view file.  Let's look at this method:

```php
/**
 * Treat this method as a controller action.
 * Return view() or other content to display.
 */
public function run()
{
    $country = func_get_arg(0);
    return view('test::test_widget', [
        'config'    =>  $this->config,
    ]);
}
```

As you can see, we provide a `$country` variable that is an array detailing the country that the visitor is looking at.  It contains the following keys:

| Key | Description |
|-----|-------------|
| name | The name of the country used by [ISO](https://www.iso.org/obp/ui/#search) |
| slug | A slug version of the name.  This is used in the URL. |
| alpha_two_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) two letter code. |
| alpha_three_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) three letter code. |
| numeric_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) numeric code. |

Now let's look at how to generate some other files that you will need in the development process.

:point_up: [Back to the Top](#navigation)

### Widget Configuration

If you need configuration settings for your widget, ie. API keys, passwords, color options etc., you can add them to the `Config.php` file of your widget.  Here is how to accomplish that.  First open the `Config.php` and add your settings.  Here is an example to get an API key:

```
return [
    'website'   =>  [
        'api_key'   =>  'vNpnHm3vmnrRTH8v'
    ]
];
```

Now in you code, you can retrieve that configuration or set a default using the following code:

```
$apiKey = config('widgets.test_widget.website.api_key');
if ($apiKey == null) {
    $apiKey = '';
}
```

**Note:** test_widget here is your widget name in [snake_case](https://en.wikipedia.org/wiki/Snake_case).

Once you add the widget, as [explained above](#introduction), you can generate the configuration file by simply running the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan vendor:publish
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan vendor:publish
```
:warning: _You must add your widget to the providers array in the `config/app.php` file for it to show up on the list._

Then select the widget that you want to publish configurations for.  Now you will have a configuration file in `/config/widgets/test_widget.php`.  Open it, and set your configurations.

:point_up: [Back to the Top](#navigation)

### Generating a Command

Commands allow you the ability to extend the functionality of [Laravel's Artisan](https://laravel.com/docs/8.x/artisan) tool.  To generate the basic skeleton for your widget command, simply run the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan project:make:widget:command WIDGET_NAME COMMAND_NAME
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan project:make:widget:command  WIDGET_NAME COMMAND_NAME
```

:warning: _Replace WIDGET_NAME with the name of your widget in [snake_case](https://en.wikipedia.org/wiki/Snake_case) or [PascalCase](https://techterms.com/definition/pascalcase)._

:warning: _Replace COMMAND_NAME with the name of the command in the same case._

Once completed, you should find a new file in the **Commands** directory of your widget.  Now write the code like any other [Laravel command](https://laravel.com/docs/8.x/artisan#command-structure).  Your signature should be `import:WIDGET_NAME:data` with WIDGET_NAME in [kebab-case](https://en.wiktionary.org/wiki/kebab_case).  Once the command is written, you need to expose it to Laravel.  Open up your widget's service provider, and uncomment the following line:

```php
//$this->commands([]);
```

Then add your command to the array.  Here is an example to include the ImportPopulationData command:

```php
$this->commands([Commands\ImportPopulationData::class]);
```

If you want to run your new command from the terminal, simply do this:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan import:WIDGET_NAME:data
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan import:WIDGET_NAME:data
```

:warning: _Replace WIDGET_NAME with the name of your widget in [kebab-case](https://en.wiktionary.org/wiki/kebab_case)._

**So why do you need commands?**

We mainly use commands to import data.  There are two ways you can import data:

1. Drop a data file in the `data` root directory, then run your handy dandy new command to import it.
2. Set up a cron job that fires your command to retrieve data from a particular source at a set time interval.

To have your command run on a cron schedule, open up your widget's service provider, and find this snippet of code:

```php
$this->callAfterResolving(Schedule::class, function (Schedule $schedule) {
    // Schedule your cron
});
```

Inside that closure, you can define the frequency using [Laravel's Scheduling](https://laravel.com/docs/8.x/scheduling) syntax.  Here is an example from the Joshua Project's widget that pulls data from the API on a weekly basis:

```php
$this->callAfterResolving(Schedule::class, function (Schedule $schedule) {
    $schedule->command('import:joshuaproject:data')->weekly();
});
```

That is all it takes.

:point_up: [Back to the Top](#navigation)

### Generating a Migration

Database migrations allow you to create tables where you can store your content.  To create a migration for your widget, simply run the following command.

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan project:make:widget:migration WIDGET_NAME MIGRATION_NAME
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan project:make:widget:migration WIDGET_NAME MIGRATION_NAME
```

:warning: _Replace WIDGET_NAME with the name of your widget in [snake_case](https://en.wikipedia.org/wiki/Snake_case) or [PascalCase](https://techterms.com/definition/pascalcase)._

:warning: _Replace MIGRATION_NAME with the name of the command in the same case._

Once you run the command above, you should find a new file in the **Migrations** directory of your widget.  You can then edit the file like any other [Laravel migration](https://laravel.com/docs/8.x/migrations#introduction).  If you want to connect your table with the countries table, you need to create a foreign key constraints.  Simply add the following code after you define your table.

```php
Schema::table('TABLE_NAME', function (Blueprint $table) {
    $table->foreignId('country_id')->constrained()->onDelete('cascade');
});
```

:warning: _Replace TABLE_NAME with the name of your database table._

Once you are done, simply migrate the database.

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan migrate
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan migrate
```

:point_up: [Back to the Top](#navigation)

### Generating an Eloquent Model

To generate a [Eloquent Model](https://laravel.com/docs/8.x/eloquent) for your database table, you can use the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan project:make:widget:model WIDGET_NAME MODEL_NAME
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan project:make:widget:model WIDGET_NAME MODEL_NAME
```

:warning: _Replace WIDGET_NAME with the name of your widget in [snake_case](https://en.wikipedia.org/wiki/Snake_case) or [PascalCase](https://techterms.com/definition/pascalcase)._

:warning: _Replace MODEL_NAME with the name of the model in the same case._

Once you run the command above, you should find a new file in the **Models** directory of your widget.  You should verify the table name is correct.

:point_up: [Back to the Top](#navigation)

## Widget Filtering

In version 1.6.0, we have given users the ability to show and hide widgets based on their preferences.  These settings are stored in a cookie, so that they are consistent across the site.  Your widget must enable this feature!  If you used the generator to create your widget, then it is enabled by default.  Otherwise, to enable it, open your {WIDGET_NAME}Widget.php file.  In the **container** method, you need to add to the **attributes** key of the returned array a new data attribute titled "data-widget-name".  Simply provide the name of your widget.  Here is an example of the method:

```php
public function container()
{
    return [
        'element'       => 'div',
        'attributes'    => 'class="widget widget-urban-population" data-widget-name="My Awesome Widget"',
    ];
}
```

We also provide two [JQuery](https://jquery.com/) [custom events](https://learn.jquery.com/events/introduction-to-custom-events/) to detect when the user chooses to hide or show your widget.  To detect when your widget will be hidden, use the following Javascript code:

**filter-widget:hide**

```javascript
$(function() {
    // Find the parent of your widget card
    $('#CARD_ID').parent().on('filter-widget:hide', () => {
        // Do your work here
    });
});
```

To detect when your widget is about to be shown, use the following Javascript code:

**filter-widget:show**

```javascript
$(function() {
    // Find the parent of your widget card
    $('#CARD_ID').parent().on('filter-widget:show', () => {
        // Do your work here
    });
});
```

:point_up: [Back to the Top](#navigation)

## Default Libraries

Below is a list of Javascript and CSS libraries that are already installed in the project.  You can use them to enhance your widget.

:point_up: [Back to the Top](#navigation)

### Bootstrap

Currently, this project uses [Bootstrap 4](https://getbootstrap.com/) for the core CSS framework.  Each block of content in your widget should be wrapped in a [Bootstrap card](https://getbootstrap.com/docs/4.5/components/card/).  Here is the basic structure for a widget card:

```html
<div class="card m-3">
    <!-- If you are using the Canvas.js, include your canvas as the card image. Please use a unique id.  -->
    <canvas id="chart-id" class="card-img-top" height="400" styles="width: 100%; height: auto;"></canvas>
    <div class="card-body">
        <h3 class="card-title">WIDGET TITLE</h3>
        WIDGET CONTENT
   </div>
   <div class="card-footer text-muted">
        <p class="credit">WIDGET ATTRIBUTION</a></p>
    </div>
</div>
```

The Bootstrap Javascript libraries are also included, if you need them. 

:point_up: [Back to the Top](#navigation)

### Font Awesome Free

This project uses the free version of [Font Awesome](https://fontawesome.com/) to provide some pretty amazing icons.  You are free to use them in your widget.  Check out all the available icons [here](https://fontawesome.com/icons?d=gallery&p=2&m=free).  The typical markup for an icon is:

```html
<i class="fas fa-glasses"></i>
```

:point_up: [Back to the Top](#navigation)

### JQuery

We use [JQuery 3.2](https://jquery.com/) with the Bootstrap library.  When you add Javascript code to your widget view, you should wrap it in an onReady function like this:

```javascript
<script type="text/javascript">
    $(function() {
        // Your Javascript code here
    });
</script>

```

:point_up: [Back to the Top](#navigation)

### Chart.js

To display charts in your widget, we include the [Charts.js](https://www.chartjs.org/) library by default.  In the view of your widget, add the following code:

1. Add a canvas to draw your chart on

```html
<!-- Please use a unique id.  -->
<canvas id="chart-id" class="card-img-top" height="400" styles="width: 100%; height: auto;"></canvas>
```

2. Initialization code inside of a JQuery onReady function.

```javascript
<script type="text/javascript">
    $(function() {
        // Make sure #chart-id is unique.
        var myChart = $('#chart-id');
        new Chart(jpDataChart, { ... });
    });
</script>
```

:warning: Please make sure to use a unique id for your canvas.  It is good practice to append your widget name to it.

:point_up: [Back to the Top](#navigation)

### Add Libraries

In order to add additional libraries for your widget, you will need a CDN hosted URL.  To add additional stylesheets you can open `resources/views/countries/show.blade.php`, and add your stylesheet declaration in the following section:

```blade
@section('extra-css')
    <link rel="stylesheet" href="CDN_URL"/>
@stop
```

If you want to add additional Javascript, you can add it to the following section:

```blade
@section('extra-js')
    <script src="CDN_URL"></script>
@stop
```

If the library is going to be used for multiple widgets, then add a Feature Request to the [Issue Tracker](https://github.com/MobMin/digital_atlas/issues) asking to integrate the library into the core product.  Once approved, we will move it into the current repo.

:exclamation: If you add any other libraries, you will need to update the install instructions in your widget's README.md file.

:point_up: [Back to the Top](#navigation)

## Final Thoughts

If you ever get stuck on how to do something, just checkout the other great widgets in this project.  They may give you some great inspiration on how to accomplish your task.  Happy coding! 🤓 

:point_up: [Back to the Top](#navigation)