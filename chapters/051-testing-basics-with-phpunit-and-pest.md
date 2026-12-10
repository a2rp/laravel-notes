# Chapter 051: Testing Basics with PHPUnit and Pest

Automated tests verify that code behaves as expected and help prevent regressions. Laravel projects commonly use PHPUnit, and Pest offers a concise syntax on top of PHPUnit. Use the test framework already configured in the project and keep tests focused on observable behavior.

## 1. Run the test suite

Run all tests:

~~~text
php artisan test
~~~

Laravel also supports running the underlying test runner directly. Check the project's composer scripts and test configuration. A test should be repeatable and should not depend on a live production service.

Create a feature test:

~~~text
php artisan make:test BookIndexTest
~~~

Create a unit test for a small isolated class:

~~~text
php artisan make:test SlugFormatterTest --unit
~~~

Feature tests exercise application behavior through HTTP or framework components. Unit tests focus on a small unit without booting the full application.

## 2. Write an HTTP feature test

A feature test can request a route and assert the response:

~~~php
namespace Tests\Feature;

use Tests\TestCase;

class HomePageTest extends TestCase
{
    public function test_home_page_loads(): void
    {
        $response = $this->get('/');

        $response->assertOk();
        $response->assertSee('Reading List');
    }
}
~~~

Use named routes in test setup when possible so route changes do not require editing several tests.

## 3. Use factories and database isolation

Database tests should isolate their data. Laravel provides RefreshDatabase:

~~~php
use Illuminate\Foundation\Testing\RefreshDatabase;

class BookIndexTest extends TestCase
{
    use RefreshDatabase;

    public function test_published_books_are_visible(): void
    {
        $book = Book::factory()->create([
            'status' => 'published',
            'title' => 'Learning Laravel',
        ]);

        $response = $this->get(route('books.index'));

        $response->assertOk()
            ->assertSee($book->title);
    }
}
~~~

Configure a safe test database. Never point a test suite at production. Keep destructive test setup isolated from important local data as well.

## 4. Test validation and authorization

Tests should cover invalid input and forbidden actions:

~~~php
$response = $this->post(route('books.store'), [
    'title' => '',
]);

$response->assertSessionHasErrors('title');
~~~

For an API request, use JSON helpers and assert status and response fields. For authorization, create a user who should be denied, sign them in, and assert a forbidden or not-found response according to the application behavior.

A passing happy-path test is not enough for sensitive operations.

## 5. Choose PHPUnit or Pest consistently

PHPUnit uses test classes and methods. Pest uses a concise function-based syntax and can express the same setup and expectations. Use the project's configured style rather than mixing conventions without a reason. Read the test runner output and fix the underlying behavior; do not weaken assertions simply to make tests pass.

## Practice

1. Run the full test suite.
2. Create a feature test for the home page.
3. Use a factory to create a published book.
4. Assert that missing title input produces a validation error.
5. Explain why tests must never connect to the production database.

### Answers

1. Run php artisan test.
2. Generate a test and make a GET request, then assert the expected status and page content.
3. Call Book::factory()->create(['status' => 'published']).
4. Submit an empty title and assert the response has a title error.
5. Tests may delete or change data and should use isolated, disposable test resources.

## Challenge: test a published book index

Write a feature test that creates a published book and a draft book, requests the index, asserts the published title is shown, and asserts the draft title is absent.

### Sample answer

~~~php
public function test_index_shows_published_books_only(): void
{
    $published = Book::factory()->create([
        'title' => 'Public Laravel Guide',
        'status' => 'published',
    ]);

    $draft = Book::factory()->create([
        'title' => 'Private Draft',
        'status' => 'draft',
    ]);

    $response = $this->get(route('books.index'));

    $response->assertOk()
        ->assertSee($published->title)
        ->assertDontSee($draft->title);
}
~~~

Use RefreshDatabase and ensure the index query filters to published records. Add a separate test for authorization, validation, and pagination behavior.

## Key takeaways

- Tests verify behavior and protect against regressions.
- Feature tests exercise application flows; unit tests isolate small units.
- Use php artisan test to run the suite.
- Use factories and an isolated test database for data-dependent features.
- Test invalid and unauthorized behavior, not only successful paths.

## Further reading

- [Laravel testing](https://laravel.com/docs/13.x/testing)
- [PHPUnit documentation](https://docs.phpunit.de/)
- [Pest documentation](https://pestphp.com/docs)
