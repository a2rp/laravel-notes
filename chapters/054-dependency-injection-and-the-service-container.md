# Chapter 054: Dependency Injection and the Service Container

Dependency injection means a class receives the objects it needs instead of constructing every dependency itself. Laravel's service container resolves classes and their dependencies for controllers, jobs, middleware, and other framework-managed objects.

## 1. Constructor injection

A controller can receive a service in its constructor:

~~~php
class BookController extends Controller
{
    public function __construct(
        private BookCatalog $catalog,
    ) {
    }

    public function index(): View
    {
        return view('books.index', [
            'books' => $this->catalog->published(),
        ]);
    }
}
~~~

If BookCatalog is a concrete class with resolvable constructor dependencies, Laravel can often construct it automatically. This is called zero-configuration resolution.

## 2. Bind an interface to an implementation

An interface describes behavior without choosing the concrete class:

~~~php
interface BookCatalog
{
    public function published(): Collection;
}
~~~

Implementation:

~~~php
class EloquentBookCatalog implements BookCatalog
{
    public function published(): Collection
    {
        return Book::query()
            ->where('status', 'published')
            ->latest()
            ->get();
    }
}
~~~

Bind the interface in a service provider's register method:

~~~php
$this->app->bind(BookCatalog::class, EloquentBookCatalog::class);
~~~

A transient binding creates a new instance when resolved. A singleton binding shares one instance for the application lifecycle. Use singleton only when shared state is safe and intentional. Service provider locations and registration may vary by Laravel application structure.

## 3. Method injection

Laravel can inject dependencies into controller actions:

~~~php
public function show(Book $book, PricingService $pricing): View
{
    return view('books.show', [
        'book' => $book,
        'price' => $pricing->for($book),
    ]);
}
~~~

Route model binding and service resolution can work together. Keep method signatures explicit so required dependencies are visible.

## 4. Why injection helps

Dependencies are easier to replace in tests, application logic is easier to read, and classes can depend on interfaces rather than vendor details. Avoid adding an interface for every trivial class without a meaningful boundary. Dependency injection should clarify design, not create ceremony.

Do not use the service container as a global locator everywhere. Prefer constructor or method injection to make a class's needs explicit.

## 5. Replace dependencies in tests

A test can bind a fake implementation:

~~~php
$this->app->instance(BookCatalog::class, new FakeBookCatalog());
~~~

Then request the controller and assert the expected page. This isolates behavior from a database or external service when the test is focused on orchestration.

## Practice

1. Define a BookCatalog interface and an Eloquent implementation.
2. Bind the interface in a service provider.
3. Inject the interface into a controller.
4. Explain the difference between bind and singleton.
5. Why can dependency injection make tests easier?

### Answers

1. Put the required method signatures in the interface and database query in the implementation.
2. Register the mapping in the provider's register method.
3. Add BookCatalog as a constructor or action parameter.
4. bind resolves a fresh instance; singleton reuses one application instance.
5. Tests can substitute a fake or mock without running the real database or external integration.

## Challenge: isolate an external catalog API

Create a CatalogClient interface and an HttpCatalogClient implementation. Bind the interface in the container and inject it into a controller. Write a test that replaces the client with a fake.

### Sample answer

~~~php
interface CatalogClient
{
    public function search(string $query): array;
}
~~~

~~~php
class HttpCatalogClient implements CatalogClient
{
    public function search(string $query): array
    {
        return Http::baseUrl(config('services.catalog.url'))
            ->get('/books', ['q' => $query])
            ->throw()
            ->json('data', []);
    }
}
~~~

Provider binding:

~~~php
$this->app->bind(CatalogClient::class, HttpCatalogClient::class);
~~~

Test binding:

~~~php
$this->app->instance(CatalogClient::class, new FakeCatalogClient([
    ['title' => 'Testing Laravel'],
]));
~~~

The controller can now be tested independently from network access. Keep error handling and input validation in the appropriate application layers.

## Key takeaways

- Dependency injection makes class requirements explicit.
- Laravel's container can construct many concrete classes automatically.
- Bind interfaces to implementations in service providers.
- Use singleton only when shared instance state is safe.
- Replace expensive dependencies with fakes in focused tests.

## Further reading

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel service providers](https://laravel.com/docs/13.x/providers)
