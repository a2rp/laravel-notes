# 010. Route Model Binding and Scoped Resources

## What route model binding does

Route model binding can turn a route parameter into an Eloquent model. Instead of manually finding a record for every request, Laravel can resolve it before the controller action runs.

~~~php
use App\Models\Post;
use Illuminate\Support\Facades\Route;

Route::get('/posts/{post}', function (Post $post) {
    return $post->title;
});
~~~

If a post with that key is not found, Laravel normally returns a 404 response. This is convenient, but it does not decide whether the current user is allowed to view the post.

## Custom keys

A model can use a different route key, such as a slug, through route binding conventions or an explicit route key. Check the routing documentation and model configuration for the exact approach used by your app.

A URL may look like /posts/first-laravel-app. A slug is readable, but it is not secret. Never rely on an obscure ID or slug for access control.

## Nested resources

Suppose a user has many posts. A nested route might be /users/{user}/posts/{post}. Scoped binding can ensure the post belongs to the given user:

~~~php
Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    return $post;
})->scopeBindings();
~~~

Use relationship scoping so a post from another user does not accidentally match. Still perform policy checks when the operation has additional authorization rules.

## Soft-deleted records and missing models

Applications can customize behavior for records that are soft deleted or missing. Decide whether a missing or inaccessible record should return 404 or 403 according to the app's privacy requirements.

## Exercises

1. What response commonly occurs when implicit model binding cannot find a record?
2. Does finding a model prove the user can update it?
3. Why can scoped binding help nested URLs?
4. Is a slug a secret credential?

### Answers

1. 404 Not Found.
2. No. Use authorization policies or another explicit permission check.
3. It ensures the child record is associated with the parent route model.
4. No. It is a public identifier and must not be treated as authorization.

## Challenge

Add a nested route for a team and a project. Ensure the project must belong to that team, then describe where you would check the signed-in user's permission.

### Sample answer

Use a route such as /teams/{team}/projects/{project} with scoped bindings. In the controller or a policy, authorize the current user to view the resolved project and its team before returning private data.

## Key takeaways

- Route model binding resolves route values to models.
- Missing models commonly become 404 responses.
- Scoped bindings help enforce parent-child relationships.
- Model existence and user authorization are separate checks.

## Further reading

- [Laravel 13 routing: route model binding](https://laravel.com/docs/13.x/routing#route-model-binding)
- [Laravel 13 authorization](https://laravel.com/docs/13.x/authorization)
