# Chapter 023: Eloquent Models and CRUD Operations

Eloquent is Laravel's object-relational mapper (ORM). It lets you work with database rows through PHP model objects while still using SQL databases. CRUD means create, read, update, and delete: the four basic operations used by many applications.

## 1. Create a model

Generate a model:

~~~text
php artisan make:model Book
~~~

A model conventionally maps to a plural snake_case table. Book maps to books. Eloquent expects a primary key named id and timestamps named created_at and updated_at unless you configure different conventions.

A model can protect mass assignment:

~~~php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    use HasFactory;

    protected $fillable = [
        'title',
        'summary',
        'status',
    ];
}
~~~

fillable lists fields that may be assigned in bulk. Use it with validated input, not as a reason to accept arbitrary fields. Another strategy is guarded, but understand its effect before changing model protection.

## 2. Create and read records

Create a record using validated data:

~~~php
$book = Book::create($validated);
~~~

Or assign values explicitly:

~~~php
$book = new Book();
$book->title = 'Learning Laravel';
$book->status = 'draft';
$book->save();
~~~

Retrieve records with a query:

~~~php
$books = Book::query()->latest()->get();
$book = Book::findOrFail($id);
~~~

findOrFail returns a model or raises a not-found exception, which Laravel converts into a 404 response. For route model binding, type-hint the model in the controller:

~~~php
public function show(Book $book): View
{
    return view('books.show', ['book' => $book]);
}
~~~

The route parameter name should match the argument name for implicit binding.

## 3. Update records

After validating input, update only allowed fields:

~~~php
$book->update($validated);
~~~

Explicit assignment is also possible:

~~~php
$book->title = $validated['title'];
$book->save();
~~~

For security, authorize the action before changing the record. A record ID in a URL does not prove the visitor is allowed to edit it. Use a policy or another clear authorization check.

## 4. Delete records

Delete an authorized model:

~~~php
$book->delete();
~~~

A soft delete is different: it marks the row as deleted while preserving it in the database. Soft deletes require the SoftDeletes trait and a deleted_at column. Use them only when the product needs restoration or retention; do not treat them as a replacement for backups.

Deletion rules also interact with database foreign keys. Decide whether related records should be restricted, cascaded, detached, or retained before defining the schema.

## 5. Query safely and efficiently

Build queries using Eloquent's query methods:

~~~php
$publishedBooks = Book::query()
    ->where('status', 'published')
    ->orderBy('title')
    ->get();
~~~

Avoid building SQL by concatenating visitor input. Query builder bindings protect values, but dynamic column names and sort directions must be chosen from an allowlist.

Do not load every row in a large table just to display a page. Use pagination for large lists. Eager loading and query performance are covered in later chapters.

## Practice

1. Generate a Book model.
2. Add a fillable list for title, summary, and status.
3. Query the latest books.
4. Find a book or return a 404.
5. Explain why a URL containing a record ID does not grant permission to edit that record.

### Answers

1. Run php artisan make:model Book.
2. Add those trusted application fields to the model's fillable property.
3. Use Book::query()->latest()->get().
4. Use Book::findOrFail($id) or implicit route model binding.
5. IDs identify data; authorization determines whether the current user may access or modify it.

## Challenge: implement CRUD controller actions safely

Implement store, show, update, and destroy actions. Validate data before writing, use route model binding, redirect after mutations, and leave a note where authorization should run.

### Sample answer

~~~php
public function store(StoreBookRequest $request)
{
    $book = Book::create($request->validated());

    return redirect()->route('books.show', $book);
}

public function show(Book $book): View
{
    return view('books.show', ['book' => $book]);
}

public function update(UpdateBookRequest $request, Book $book)
{
    // Authorize the current user to update this book.
    $book->update($request->validated());

    return redirect()->route('books.show', $book);
}

public function destroy(Book $book)
{
    // Authorize the current user to delete this book.
    $book->delete();

    return redirect()->route('books.index');
}
~~~

The request classes should enforce validation and may also authorize the user. Ensure the route parameter name matches the model argument.

## Key takeaways

- Eloquent models represent records and provide query methods.
- Use validated fields and a deliberate mass-assignment policy for writes.
- findOrFail and route model binding provide a clean not-found response.
- Validate and authorize before updates or deletes.
- Use pagination and eager loading as tables grow.

## Further reading

- [Laravel Eloquent](https://laravel.com/docs/13.x/eloquent)
- [Laravel route model binding](https://laravel.com/docs/13.x/routing#route-model-binding)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
