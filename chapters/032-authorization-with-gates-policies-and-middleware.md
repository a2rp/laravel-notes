# Chapter 032: Authorization with Gates, Policies, and Middleware

Authentication confirms who the visitor is. Authorization decides whether that person can perform a specific action. Laravel provides gates for general abilities and policies for actions centered on a model such as viewing, updating, or deleting a book.

## 1. Create a policy

Generate a policy for Book:

~~~text
php artisan make:policy BookPolicy --model=Book
~~~

An update policy can compare the authenticated user with the book's owner:

~~~php
namespace App\Policies;

use App\Models\Book;
use App\Models\User;

class BookPolicy
{
    public function update(User $user, Book $book): bool
    {
        return $book->user_id === $user->id;
    }

    public function delete(User $user, Book $book): bool
    {
        return $book->user_id === $user->id;
    }
}
~~~

Laravel can discover conventional policies automatically. Check the authorization documentation for your installed version and project structure if the policy is not resolved.

## 2. Authorize in a controller

A controller can authorize an action:

~~~php
public function update(UpdateBookRequest $request, Book $book)
{
    $this->authorize('update', $book);

    $book->update($request->validated());

    return redirect()->route('books.show', $book);
}
~~~

If the Form Request already authorizes the policy, avoid scattering redundant checks without a reason. Keep the authorization boundary clear and test it.

## 3. Protect routes and views

Route middleware can require authentication:

~~~php
Route::put('/books/{book}', [BookController::class, 'update'])
    ->middleware('auth')
    ->name('books.update');
~~~

Authorization middleware can check a model ability where that syntax fits the route. For more complicated rules, using a controller authorization call or Form Request often makes the context clearer.

In Blade, hide a control from users who cannot use it:

~~~blade
@can('update', $book)
    <a href="{{ route('books.edit', $book) }}">Edit</a>
@endcan
~~~

This improves the interface, but the controller or route still needs enforcement. A visitor can call an endpoint without seeing the button.

## 4. Gates for general abilities

A gate is useful for an ability not centered on one model, such as entering an administration area. Define it in an authorization service provider or in the application's configured gate location:

~~~php
use Illuminate\Support\Facades\Gate;

Gate::define('view-admin-dashboard', function (User $user): bool {
    return $user->is_admin;
});
~~~

Check it in a controller:

~~~php
Gate::authorize('view-admin-dashboard');
~~~

Or in a Blade view:

~~~blade
@can('view-admin-dashboard')
    <a href="{{ route('admin.dashboard') }}">Administration</a>
@endcan
~~~

Prefer a policy when the decision depends on a model and action. This organizes rules such as view, create, update, and delete in one class.

## 5. Handle unauthorized actions

When authorization fails, Laravel returns a forbidden response by default. Do not reveal private record details in the error message. Decide whether an inaccessible record should appear as forbidden or not found based on the application's privacy requirements.

Authorization should consider tenant or organization boundaries, ownership, roles, and record state. Centralize reusable rules instead of repeating slightly different checks in every controller.

## Practice

1. Write a policy that lets a user update only their own books.
2. Enforce the policy on an update action.
3. Hide the edit link when the visitor cannot update the book.
4. Name a suitable gate ability.
5. Explain why a Blade @can check is not sufficient on its own.

### Answers

1. Compare book.user_id with user.id in BookPolicy.update.
2. Call $this->authorize('update', $book) or use a Form Request that authorizes the same policy.
3. Wrap the link in @can('update', $book).
4. An ability such as view-admin-dashboard is a general gate example.
5. A caller can send a direct HTTP request, so the server endpoint itself must enforce the permission.

## Challenge: enforce owner-only book management

Create a policy for update and delete, protect the routes with authentication, authorize both actions, and only show edit/delete controls to the owner.

### Sample answer

Policy:

~~~php
public function update(User $user, Book $book): bool
{
    return $user->id === $book->user_id;
}

public function delete(User $user, Book $book): bool
{
    return $user->id === $book->user_id;
}
~~~

Controller:

~~~php
public function destroy(Book $book)
{
    $this->authorize('delete', $book);
    $book->delete();

    return redirect()->route('books.index');
}
~~~

Blade:

~~~blade
@can('update', $book)
    <a href="{{ route('books.edit', $book) }}">Edit</a>
@endcan

@can('delete', $book)
    <form method="POST" action="{{ route('books.destroy', $book) }}">
        @csrf
        @method('DELETE')
        <button type="submit">Delete</button>
    </form>
@endcan
~~~

Also ensure the related routes require auth middleware and add tests for both allowed and denied users.

## Key takeaways

- Policies group model-specific permissions; gates express broader abilities.
- Enforce authorization on the server at the route, request, or controller boundary.
- Blade authorization directives improve the interface but do not protect endpoints.
- Consider ownership, roles, tenant boundaries, and privacy in each rule.
- Test both permitted and forbidden cases.

## Further reading

- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel middleware](https://laravel.com/docs/13.x/middleware)
