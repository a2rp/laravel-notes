# Chapter 016: Forms, CSRF Protection, and Method Spoofing

Forms let a visitor submit data to your application. A safe Laravel form has a destination route, an HTTP method, a CSRF token, and clear input names. Laravel then lets you validate the submitted values before saving anything.

## 1. A form that creates a record

Define routes using named paths:

~~~php
use App\Http\Controllers\BookController;
use Illuminate\Support\Facades\Route;

Route::get('/books/create', [BookController::class, 'create'])->name('books.create');
Route::post('/books', [BookController::class, 'store'])->name('books.store');
~~~

The form page can be resources/views/books/create.blade.php:

~~~blade
<form action="{{ route('books.store') }}" method="POST">
    @csrf

    <label for="title">Title</label>
    <input id="title" name="title" type="text">

    <label for="summary">Summary</label>
    <textarea id="summary" name="summary"></textarea>

    <button type="submit">Save book</button>
</form>
~~~

The name attributes are important: they become keys in the submitted request. The form sends a POST request to the named store route.

## 2. What the CSRF token does

CSRF means cross-site request forgery. It describes a trick where an attacker causes a signed-in browser to submit an unwanted request to a site. Laravel protects state-changing web routes with CSRF verification. The @csrf directive inserts a hidden token field that Laravel can verify.

Include @csrf in every HTML form that submits to a protected web route, including login, search-with-side-effects, update, and delete forms. It is not a substitute for authorization: the application must still check whether the current user may perform the action.

## 3. Browser forms and method spoofing

HTML forms natively support GET and POST. Laravel applications often use PUT, PATCH, or DELETE for updates and deletion. Blade's @method directive adds a hidden _method field so Laravel can interpret the POST as the intended method.

Update form:

~~~blade
<form action="{{ route('books.update', $book) }}" method="POST">
    @csrf
    @method('PUT')

    <label for="title">Title</label>
    <input id="title" name="title" value="{{ $book->title }}">

    <button type="submit">Update book</button>
</form>
~~~

Route:

~~~php
Route::put('/books/{book}', [BookController::class, 'update'])->name('books.update');
~~~

A PATCH route is useful for a partial update. Choose one convention and use it consistently.

Delete form:

~~~blade
<form action="{{ route('books.destroy', $book) }}" method="POST">
    @csrf
    @method('DELETE')
    <button type="submit">Delete</button>
</form>
~~~

Do not use a plain anchor link for a destructive action. A link makes a GET request, and GET requests should not change application state.

## 4. Read input and validate before saving

In a controller, validate the request before creating a model:

~~~php
public function store(Request $request)
{
    $validated = $request->validate([
        'title' => ['required', 'string', 'max:160'],
        'summary' => ['nullable', 'string', 'max:5000'],
    ]);

    Book::create($validated);

    return redirect()
        ->route('books.index')
        ->with('status', 'Book created.');
}
~~~

Validation is covered in detail in the next chapters. For now, notice the order: accept the request, validate it, save only the validated values, then redirect. A model's mass-assignment settings must allow the attributes you intend to create.

## 5. Forms should be accessible and clear

Connect each label to the corresponding input using matching for and id values. Use a button for form submission. Keep an explicit input type. Later, after validation errors are displayed, add aria-describedby or an error message next to the field so people using assistive technology can identify the problem.

Do not trust a hidden input just because visitors do not see it. A user can edit every form field in a browser. Validate and authorize values on the server.

## Practice

1. Create a POST form for adding a book and name its inputs title and summary.
2. Add CSRF protection.
3. Create an update form that submits to a PUT route.
4. Create a delete form that submits to a DELETE route.
5. Explain why a delete link should not perform deletion.

### Answers

1. Set the form action to the named store route and give the inputs name="title" and name="summary".
2. Put @csrf inside the form.
3. Use method="POST", include @csrf and @method('PUT'), and submit to the named update route.
4. Use method="POST", include @csrf and @method('DELETE'), and submit to the named destroy route.
5. A link makes a GET request. GET should be safe and should not change stored data; deletion needs an explicit state-changing request.

## Challenge: safe edit and delete actions

Build an edit page with a prefilled title input and a delete form. The forms must use named routes, include CSRF protection, and use the correct semantic HTTP methods.

### Sample answer

~~~blade
<form action="{{ route('books.update', $book) }}" method="POST">
    @csrf
    @method('PUT')

    <label for="title">Title</label>
    <input id="title" name="title" value="{{ $book->title }}" required>

    <button type="submit">Save changes</button>
</form>

<form action="{{ route('books.destroy', $book) }}" method="POST">
    @csrf
    @method('DELETE')

    <button type="submit">Delete book</button>
</form>
~~~

The server must still validate the title and authorize both the update and deletion.

## Key takeaways

- Use named routes for form actions.
- Include @csrf in state-changing web forms.
- HTML forms submit GET or POST; @method spoofs PUT, PATCH, or DELETE.
- Do not make destructive changes through GET links.
- Treat every submitted value as untrusted, even hidden fields.

## Further reading

- [Laravel CSRF protection](https://laravel.com/docs/13.x/csrf)
- [Laravel routing](https://laravel.com/docs/13.x/routing)
- [Laravel validation](https://laravel.com/docs/13.x/validation)
