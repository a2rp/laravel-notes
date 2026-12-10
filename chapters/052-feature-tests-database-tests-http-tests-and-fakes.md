# Chapter 052: Feature Tests, Database Tests, HTTP Tests, and Fakes

Feature tests can exercise routes, validation, database writes, authorization, and external integrations together. Laravel's fakes replace mail, notifications, queues, storage, and outgoing HTTP requests so tests run quickly without contacting real services.

## 1. Test JSON endpoints

Use JSON helpers to set the expected request format:

~~~php
$response = $this->postJson(route('api.books.store'), [
    'title' => 'Testing Laravel',
]);

$response->assertCreated()
    ->assertJsonPath('data.title', 'Testing Laravel');
~~~

For invalid input, assert a validation response:

~~~php
$this->postJson(route('api.books.store'), [
    'title' => '',
])->assertUnprocessable()
  ->assertJsonValidationErrors('title');
~~~

Use the status and response shape your API actually promises.

## 2. Assert database changes

After a successful request, assert the database contains the expected row:

~~~php
$this->post(route('books.store'), [
    'title' => 'Testing Laravel',
    'status' => 'draft',
])->assertRedirect();

$this->assertDatabaseHas('books', [
    'title' => 'Testing Laravel',
    'status' => 'draft',
]);
~~~

Use RefreshDatabase on tests that need a clean database. The test database should be isolated and disposable.

## 3. Test authenticated and authorized behavior

Act as a user:

~~~php
$user = User::factory()->create();

$response = $this->actingAs($user)
    ->get(route('dashboard'));

$response->assertOk();
~~~

Test a user who is authenticated but does not own a book. Assert the access behavior required by the product. Authentication and authorization are different cases and deserve separate tests.

## 4. Fake mail, storage, and HTTP

Mail fake:

~~~php
Mail::fake();

// Trigger application behavior.

Mail::assertQueued(BookPublished::class);
~~~

Storage fake for an upload:

~~~php
Storage::fake('public');

$file = UploadedFile::fake()->image('cover.jpg');

$this->actingAs($user)
    ->post(route('books.cover.store', $book), ['cover' => $file])
    ->assertRedirect();

Storage::disk('public')->assertExists('book-covers/' . $file->hashName());
~~~

HTTP fake:

~~~php
Http::fake([
    'api.example.test/*' => Http::response(['ok' => true], 200),
]);
~~~

Fakes prevent real integrations from running and let tests cover success and failure paths deterministically.

## 5. Test the whole behavior, not private implementation

Prefer asserting user-visible results, response codes, persisted data, and dispatched messages over asserting internal method calls. Keep tests focused. A large test that depends on unrelated setup can be difficult to diagnose.

Test a failure path such as an upstream 500, a storage error, a duplicate unique value, or a policy denial. Confirm that the application responds safely and does not leave partially written data.

## Practice

1. Test an API create action with postJson.
2. Assert an invalid title produces a JSON validation error.
3. Assert that a successful request created a row.
4. Fake storage before testing an uploaded cover.
5. Why should tests use fakes for external providers?

### Answers

1. Call postJson with the named API route and input values.
2. Assert the response is unprocessable and contains a title validation error.
3. Use assertDatabaseHas with the expected identifying values.
4. Call Storage::fake for the disk, upload UploadedFile::fake(), then assert the file exists.
5. Fakes avoid network, credentials, side effects, cost, and unreliable external dependencies.

## Challenge: test a secure cover upload

Write a feature test for an authenticated owner who uploads a valid image. Assert the file exists and the book path is saved. Then test that another user is forbidden and that an oversized file fails validation.

### Sample answer

~~~php
public function test_owner_can_upload_cover(): void
{
    Storage::fake('public');

    $user = User::factory()->create();
    $book = Book::factory()->for($user)->create();

    $file = UploadedFile::fake()->image('cover.jpg');

    $this->actingAs($user)
        ->post(route('books.cover.store', $book), ['cover' => $file])
        ->assertRedirect();

    $book->refresh();

    $this->assertNotNull($book->cover_path);
    Storage::disk('public')->assertExists($book->cover_path);
}
~~~

Create a second user and assert the request is forbidden. For a too-large file, assert the cover field has an error and verify the original path remains unchanged. The exact expected status may depend on the web or API route.

## Key takeaways

- Feature tests can cover routes, database effects, validation, and authorization.
- Use RefreshDatabase and an isolated test database.
- Fake mail, queues, storage, notifications, and HTTP to avoid real side effects.
- Test both successful and failure paths.
- Assert public behavior and durable outcomes rather than incidental implementation details.

## Further reading

- [Laravel HTTP tests](https://laravel.com/docs/13.x/http-tests)
- [Laravel database testing](https://laravel.com/docs/13.x/database-testing)
- [Laravel mocking and fakes](https://laravel.com/docs/13.x/mocking)
