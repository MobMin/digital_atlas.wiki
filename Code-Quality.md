## Code Styling

As developers, we want to ensure our code is written clean and clear for future developers.  In order to ensure the quality of our code, we use [linters](https://en.wikipedia.org/wiki/Lint_(software)), static code analysis tools, to check the quality of the code written.  These linters compare the code written against language specific standards, also known as coding style guides, and verifies that it conforms to that standard.  We have adopted [PHP-FIG PSR-2](https://www.php-fig.org/psr/psr-2/) standard for this PHP project.  Before submitting code to our project, you should verify your code matches the required standard.  To run the linter, open a command line and change to the root directory of the project.  Then run the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan lint
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan lint
```

If you see no errors, then you are ready to commit your code.

## Code Testing

One of the best ways to ensure your code runs correctly all the time, is to back your code with a set of tests.  These tests are run every time we receive a pull requests, and push out the latest release.  Developers can also run these tests locally in order to ensure the code they are introducing does not break another piece of code.  Before you submit any code, you should run the tests and verify nothing has broken.  To run the test suite, open a command line and change to the root directory of the project.  Then run the following command:

:whale: <sub>Docker</sub>
```
docker-compose run --rm da_artisan test
```

:pencil2: <sub>Existing Environment</sub>
```
php artisan test
```

If you see no errors, then you are ready to commit your code.  You find out more about testing in the [Laravel Documentation](https://laravel.com/docs/8.x/database-testing).

:warning: _Currently, widgets do not support testing due to an issue with Laravel's factories.  So widgets do not require any test code._
