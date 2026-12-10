# 013. Requests, Responses, Redirects, and Status Codes

## Read the incoming request

Laravel injects an Illuminate request into a controller. It contains information about the current HTTP request, such as query parameters, submitted input, headers, and the authenticated user.

~~~php
use Illuminate\Http\Request;

public function search(Request $request)
{
    $term = $request->query('q', '');
    return view('search', ['term' => $term]);
}
~~~

For /search?q=laravel, query('q') returns laravel. Do not assume request data is trustworthy. Validate it before using it to change data or perform privileged actions.

## Return responses

A controller can return a view, text, JSON, or an explicit response:

~~~php
return response('Created', 201);
~~~

~~~php
return response()->json(['status' => 'ok'], 200);
~~~

A status code tells the client what kind of outcome occurred. Common examples are 200 for success, 201 for a created resource, 302 for a redirect, 401 for unauthenticated access, 403 for forbidden access, 404 for a missing resource, and 422 for validation errors in many API flows.

Choose codes that match the result and remain consistent across the application.

## Redirect after a form

After a browser form is accepted, redirect to a named route:

~~~php
return redirect()->route('posts.show', ['post' => $post]);
~~~

Redirecting after a successful POST helps avoid accidental form resubmission when the user refreshes the page. A redirect response tells the browser to make another request.

## JSON responses

For an API endpoint, return structured data and an appropriate status:

~~~php
return response()->json([
    'data' => ['id' => $post->id, 'title' => $post->title],
], 201);
~~~

Use API resources for larger or consistent response formats; Chapter 047 covers them. Avoid returning secrets or fields the API consumer does not need.

## Exercises

1. What does query('q') read?
2. What does a 404 status usually mean?
3. Why redirect after accepting a browser form?
4. Should you trust a value because it arrived in a Request object?

### Answers

1. The q query-string parameter, or the supplied default if it is absent.
2. The requested resource or route was not found.
3. It avoids resubmitting the original POST on a normal page refresh.
4. No. Request data is user-controlled and should be validated and authorized.

## Challenge

Create a search action that reads q, defaults to an empty string, and returns a view with the search term. Add a route name and generate its URL.

### Sample answer

~~~php
Route::get('/search', [SearchController::class, 'index'])->name('search');

public function index(Request $request)
{
    return view('search', ['term' => $request->query('q', '')]);
}
~~~

Generate a URL with route('search', ['q' => 'laravel']).

## Key takeaways

- Request objects expose input but do not make input trustworthy.
- Responses include content and an HTTP status code.
- Redirects are useful after successful browser form submissions.
- API responses should have deliberate status codes and minimal data.

## Further reading

- [Laravel 13 requests](https://laravel.com/docs/13.x/requests)
- [Laravel 13 responses](https://laravel.com/docs/13.x/responses)
- [Laravel 13 URL generation](https://laravel.com/docs/13.x/urls)
