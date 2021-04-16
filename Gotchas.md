On this page we list out any **gotchas** we discovered working on the code.  We hope it will save you time from Google searching.

### Laravel's test generator imports wrong Test library!

When you generate a test file using artisan, it adds the incorrect import for the TestCase which the class extends.  Here is an example of the generated code:

```php
namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class WidgetGeneratorTest extends TestCase
{
...
}
```

This will throw errors.  Replace the **use** with the following:

 ```php
namespace Tests\Unit;

use Tests\TestCase;

class WidgetGeneratorTest extends TestCase
{
...
}
```

<sup><a href="https://github.com/laravel/framework/issues/34209">More Details</a></sup>