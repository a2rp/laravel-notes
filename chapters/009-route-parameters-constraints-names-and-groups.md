# 009. Route Parameters, Constraints, Names, and Groups

## Capture route parameters

A route parameter captures part of the URL and passes it to the route action:

~~~php
Route::get('/users/{user}', function (string $user) {
    return "User: {$user}";
});
~~~

For /users/42, the captured value is the string 42. A placeholder must match one path segment. Optional parameters use a question mark in the route definition and need a default value:

~~~php
Route::get('/posts/{post?}', function (?string $post = null) {
    return $post ?? 'All posts';
});
~~~

## Add constraints

Constrain values when the URL expects a specific format:

~~~php
Route::get('/orders/{order}', function (string $order) {
    return "Order {$order}";
})->whereNumber('order');
~~~

A constraint prevents unrelated text from matching that route. It is not a substitute for authorization or validating request data.

## Name routes

A route name gives code a stable label for generating URLs and redirects:

~~~php
Route::get('/account/settings', function () {
    return view('settings');
})->name('settings');
~~~

~~~php
$url = route('settings');
return redirect()->route('settings');
~~~

If the URL changes later, code using the route name can remain the same.

## Group related routes

A group can apply shared middleware, URL prefixes, or name prefixes:

~~~php
Route::middleware(['auth'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/reports', function () {
        return view('admin.reports');
    })->name('reports');
});
~~~

This produces a URI under /admin and a route name of admin.reports. The auth middleware restricts access to authenticated users; authorization for a particular action is a separate decision.

## Exercises

1. What value does {user} capture from /users/42?
2. What problem does a route name solve?
3. What does the auth middleware in the example do?
4. Does a numeric URL constraint prove the current user may see that order?

### Answers

1. The string 42.
2. It lets application code generate the URL by a stable name instead of repeating a hard-coded path.
3. It requires the request to satisfy the application's authentication behavior.
4. No. Authorization and ownership checks are still required.

## Challenge

Create an authenticated route group with a /staff prefix and staff. name prefix. Add a route named reports inside it.

### Sample answer

~~~php
Route::middleware('auth')->prefix('staff')->name('staff.')->group(function () {
    Route::get('/reports', [ReportController::class, 'index'])->name('reports');
});
~~~

Generate its URL with route('staff.reports').

## Key takeaways

- Route parameters capture values from the path.
- Constraints help define which paths match.
- Named routes reduce hard-coded URL strings.
- Groups keep shared middleware and prefixes organized.
- Matching a route is not the same as authorizing its action.

## Further reading

- [Laravel 13 routing](https://laravel.com/docs/13.x/routing)
- [Laravel 13 URL generation](https://laravel.com/docs/13.x/urls)
