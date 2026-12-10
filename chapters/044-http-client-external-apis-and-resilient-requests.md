# Chapter 044: HTTP Client, External APIs, and Resilient Requests

Laravel's HTTP client makes outgoing requests to external services. It provides a readable interface for headers, JSON, timeouts, retries, and response inspection. Remote services can be slow, unavailable, or return invalid data, so callers need deliberate failure handling.

## 1. Make a GET request

~~~php
use Illuminate\Support\Facades\Http;

$response = Http::acceptJson()
    ->timeout(5)
    ->get('https://api.example.test/books', [
        'q' => 'laravel',
    ]);

if ($response->successful()) {
    $books = $response->json('data', []);
} else {
    // Record a safe diagnostic and show a fallback.
}
~~~

A timeout prevents one remote service from holding a web request open indefinitely. Choose limits appropriate for the user experience and upstream service.

## 2. Send authenticated JSON

Store API credentials in environment configuration, read them through config, and add them to the request:

~~~php
$response = Http::withToken(config('services.catalog.token'))
    ->acceptJson()
    ->post('https://api.example.test/search', [
        'query' => $validated['query'],
    ]);
~~~

Do not hard-code tokens in source files or expose them to Blade. Never log authorization headers. Configure the base URL and token in config/services.php using environment values.

## 3. Handle response states

The response object provides helpers such as successful, clientError, serverError, status, and json. Calling throw can convert failed HTTP statuses into exceptions:

~~~php
$data = Http::timeout(5)
    ->get('https://api.example.test/books')
    ->throw()
    ->json();
~~~

Choose whether the application should propagate the exception, retry, show a cached result, or return a friendly error. Avoid returning raw upstream error bodies to visitors because they can reveal sensitive implementation details.

## 4. Retry carefully

Transient connection failures or rate limits may justify a retry:

~~~php
$response = Http::retry(3, 200)
    ->timeout(5)
    ->get('https://api.example.test/books');
~~~

Retries are not automatically safe for every operation. Repeating a GET is usually safer than repeating a request that creates a payment or order. Use an idempotency key if the upstream service supports one, and check its retry guidance and rate limits.

For long or unreliable calls, queue the work instead of blocking a web response.

## 5. Test without a real service

Fake outgoing requests and assert what the application sent:

~~~php
Http::fake([
    'api.example.test/*' => Http::response(['data' => []], 200),
]);

$response = app(CatalogService::class)->search('laravel');

Http::assertSent(fn ($request) =>
    $request->url() === 'https://api.example.test/books'
);
~~~

Use fake responses for success, not-found, throttling, malformed JSON, and server-error cases. Tests should not depend on a live third-party service.

## Practice

1. Add a timeout to an outgoing GET request.
2. Read an API token from configuration.
3. Name two failure states that should be handled.
4. Why can retrying a POST create duplicate records?
5. How can a test prevent a live external request?

### Answers

1. Chain timeout(seconds) on the HTTP client request.
2. Use config('services.provider.token') and define its environment mapping in config/services.php.
3. Examples include connection timeout, 429 rate limit, 404, 500, and invalid JSON.
4. The first request may succeed remotely while the response is lost; a retry can create another record.
5. Use Http::fake() and assert the outgoing request and behavior.

## Challenge: make a resilient catalog client

Create a service that calls a configured catalog API, times out quickly, retries transient failures, and returns a small normalized result or a safe application-level error.

### Sample answer

~~~php
class CatalogService
{
    public function search(string $query): array
    {
        $response = Http::baseUrl(config('services.catalog.url'))
            ->withToken(config('services.catalog.token'))
            ->acceptJson()
            ->timeout(4)
            ->retry(2, 150)
            ->get('/books', ['q' => $query]);

        if (! $response->successful()) {
            throw new RuntimeException('Catalog service is temporarily unavailable.');
        }

        return collect($response->json('data', []))
            ->map(fn (array $book) => [
                'title' => (string) ($book['title'] ?? ''),
                'url' => (string) ($book['url'] ?? ''),
            ])
            ->all();
    }
}
~~~

Validate or constrain the query before making the request. Do not expose the upstream token or raw error body. For important work, queue the request and add structured logging without secrets.

## Key takeaways

- Configure timeouts and handle failed statuses explicitly.
- Keep API URLs and tokens in configuration; do not expose credentials.
- Retry transient failures carefully and use idempotency for side-effecting requests.
- Queue slow external work when it should not block a visitor.
- Fake HTTP requests in tests.

## Further reading

- [Laravel HTTP client](https://laravel.com/docs/13.x/http-client)
- [Laravel configuration](https://laravel.com/docs/13.x/configuration)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
