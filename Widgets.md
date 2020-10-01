When you visit a country on [Digital World Atlas](https://digitalworldatlas.com), you will see a page that looks similar to this screenshot:

<p align="center">
<img width="800" src="https://contribute.missionaldigerati.org/assets/img/screenshots/digital-atlas-widgets.png">
</p>

Each block of content is a widget.  Some widgets, like the Joshua Project widget, may have multiple blocks of content. (People Groups & Religion data)  This was designed this way to make it easier to understand the content.  These widgets are loaded asynchronously using Javascript, so the webpage can load as fast as possible.  Each widget's code is isolated in the `app/Widgets/` directory of the code base.  This allows a plugin like system where you can add or remove a widget within a few steps:

**Add a Widget**

1. Drop the widget code into *app/Widgets/*.
2. Open *config/app.php*, and add the widget from the providers array.
3. Migrate the database.
4. Run the widget's import artisan command.
5. Add the widget to the country page.

**Remove a Widget**

1. Open *config/app.php*, and remove the widget from the providers array.
2. Delete the widget code.

Simple as that.  __You can find out more by visiting the README.md file in each widget's code directory.__  All of this functionality is provided thanks to the work done by the [arrilot/laravel-widgets](https://github.com/arrilot/laravel-widgets) library.

In this document, we will outline the code structure of each widget, and detail how you can get started developing your very own widget.

## Building a Widget

Thanks to the power of [Laravel Artisan](https://laravel.com/docs/8.x/artisan), their command line tool, we can generate a widget very easily.  Simply open a command line, and change to the document root of this project.  Then run the following command (Replace WIDGETNAME with the name of your widget in [snake_case](https://en.wikipedia.org/wiki/Snake_case) or [PascalCase](https://techterms.com/definition/pascalcase)):

_Docker_
```
docker-compose run --rm da_artisan project:make:widget WIDGETNAME
```

_Manual Installation_
```
php artisan project:make:widget WIDGETNAME
```

Once you run this command, a template of code is created in `app/Widgets/WIDGETNAME/` directory.  Let's look at what it generates.

### Widget File Structure

If you look at the code, you will see a directory similar to this.  In this example, my widget is named **Maps**.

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
| Translations | This directory stores all of your [Laravel translation files](https://laravel.com/docs/8.x/localization#defining-translation-strings). |
| Views | This directory stores all of your [Laravel view files](https://laravel.com/docs/8.x/views#creating-views). |
| Config.php | This is the configuration file for your widget. When the developer installs the widget, they can publish this config file to the config directory, and make changes to the settings. |
| COPYING | The GNU general public license. |
| README.md | A description of the widget, and details on how to install and import data.  It should also include attributions for where the content is retrieved from. |
| MapsServiceProvider.php | This is the main [Laravel service provider](https://laravel.com/docs/8.x/packages#service-providers) for the widget. |
| MapsWidget.php | The main controller for the widget. |

Later in this doc, we will cover how to build many of these files, but I would like to take a moment and discuss the **MapsWidget.php**.  Inside this file you will find run method. Let's look at this method:

```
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

The `$country` variable is an array that details the country that the visitor is looking at.  It contains the following keys:

| Key | Description |
|-----|-------------|
| name | The name of the country used by [ISO](https://www.iso.org/obp/ui/#search) |
| slug | A slug version of the name.  This is used in the URL. |
| alpha_two_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) two letter code. |
| alpha_three_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) three letter code. |
| numeric_code | The [ISO 3166](https://www.iso.org/obp/ui/#search) numeric code. |

