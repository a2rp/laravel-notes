# Chapter 053: Debugging, Exceptions, Logging, and Error Pages

Errors are part of software development. Laravel reports exceptions and can log application events through configured channels. A useful debugging process gathers the relevant evidence while protecting user data and secrets.

## 1. Read the exception and trace

When a request fails locally, inspect the exception type, message, and first application frame in the stack trace. Confirm the route, input shape, and environment before changing code. Reproduce the issue with a small request or test.

Do not treat the final line of a trace as the only useful clue. The exception may originate in a database query, missing configuration, a null relationship, or a failed remote request.

## 2. Log useful context safely

Use the Log facade:

~~~php
use Illuminate\Support\Facades\Log;

Log::info('Book published', [
    'book_id' => $book->id,
    'actor_id' => $request->user()?->id,
]);
~~~

Use levels such as debug, info, warning, and error according to severity. Prefer stable identifiers and concise context. Do not log passwords, session cookies, authorization headers, reset links, full payment details, or unnecessary personal information.

Configure log channels in config/logging.php. In production, send logs to a monitored destination with access controls and retention limits.

## 3. Report and handle exceptions

Laravel can convert many exceptions into appropriate HTTP responses. Catch an exception only when the application can take a meaningful recovery action or return a useful domain-specific response. Catching every Throwable and returning a generic success response hides defects.

For expected validation failures, use validation exceptions or Form Requests. For not-found records, use findOrFail or route model binding. For unexpected failures, allow the framework to report the exception and show an appropriate error page.

## 4. Keep production debug output private

Set APP_DEBUG=false in production. Detailed exception pages can reveal filesystem paths, environment data, SQL, and source code. Use monitoring tools with restricted access for operational investigation.

A friendly 404 or 500 page should avoid exposing implementation details. Keep the response status correct so browsers, clients, and monitoring systems can react appropriately.

## 5. Debug a request methodically

1. Reproduce the issue in a safe environment.
2. Check recent code and configuration changes.
3. Inspect logs and the first relevant exception frame.
4. Verify database, queue, filesystem, and network dependencies.
5. Add a regression test before fixing when the bug is repeatable.
6. Confirm the fix and remove temporary debugging output.

Never leave dump statements, temporary routes, or verbose diagnostics in production code.

## Practice

1. Log a book ID and actor ID after publication.
2. Name four values that must not be logged.
3. What should APP_DEBUG be in production?
4. When should a controller catch an exception?
5. Why should a bug fix include a regression test?

### Answers

1. Use Log::info with a message and a small context array.
2. Passwords, tokens, cookies, reset links, payment data, and sensitive personal data are examples.
3. APP_DEBUG=false.
4. When it can recover or translate the failure into a meaningful response; otherwise let the framework report it.
5. The test proves the bug is fixed and helps prevent it from returning later.

## Challenge: investigate an intermittent API failure

An API request occasionally fails because an upstream service times out. Add a safe log entry with a correlation identifier, handle the failure with an appropriate response, and create a test using a fake timeout.

### Sample answer

~~~php
try {
    $response = Http::timeout(3)->get($url)->throw();
} catch (ConnectionException $exception) {
    Log::warning('Catalog request timed out', [
        'request_id' => $request->header('X-Request-Id'),
    ]);

    return response()->json([
        'message' => 'The catalog is temporarily unavailable.',
    ], 503);
}
~~~

Keep credentials and full sensitive URLs out of the log. In a test, fake a connection failure using the supported HTTP fake API for the installed version, then assert the safe status and response message.

## Key takeaways

- Use exception messages and traces to find the first relevant application failure.
- Log concise, useful context without secrets or unnecessary personal data.
- Catch exceptions only when recovery or a meaningful response is possible.
- Disable detailed debug output in production.
- Add regression tests and remove temporary diagnostic code.

## Further reading

- [Laravel error handling](https://laravel.com/docs/13.x/errors)
- [Laravel logging](https://laravel.com/docs/13.x/logging)
