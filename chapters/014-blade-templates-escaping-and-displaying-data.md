# Chapter 014: Blade Templates, Escaping, and Displaying Data

Blade is Laravel's template language. It lets you write HTML with small, readable directives for displaying data, choosing between HTML fragments, and repeating a list. Blade files usually live in resources/views and end in .blade.php.

Blade is compiled into ordinary PHP behind the scenes. You can use PHP when needed, but a view should mostly describe presentation. Keep database queries and business decisions in controllers, models, or dedicated services.

## 1. Return a view from a route

For a tiny page, a route can return a view directly:

~~~php
use Illuminate\Support\Facades\Route;

Route::get('/welcome', function () {
    return view('welcome');
});
~~~

The name welcome maps to resources/views/welcome.blade.php. Use dots for subfolders: view('pages.about') maps to resources/views/pages/about.blade.php.

For application pages, a controller usually prepares the data:

~~~php
use App\Http\Controllers\BookController;

Route::get('/books', [BookController::class, 'index'])->name('books.index');
~~~

~~~php
namespace App\Http\Controllers;

use App\Models\Book;
use Illuminate\View\View;

class BookController extends Controller
{
    public function index(): View
    {
        return view('books.index', [
            'books' => Book::query()->latest()->get(),
        ]);
    }
}
~~~

Make resources/views/books/index.blade.php:

~~~blade
<h1>Books</h1>

<ul>
    @forelse ($books as $book)
        <li>{{ $book->title }}</li>
    @empty
        <li>No books have been added yet.</li>
    @endforelse
</ul>
~~~

The array key becomes a variable in the view. Prefer clear names such as $books over vague names such as $data.

## 2. Print values safely

Use double curly braces to display ordinary text:

~~~blade
<h1>{{ $book->title }}</h1>
<p>{{ $book->summary }}</p>
~~~

Blade escapes these values by default. That means a title containing a script tag is shown as text instead of being executed as browser code. This protects pages from a common cross-site scripting (XSS) attack.

Do not use unescaped output for user-submitted text:

~~~blade
{{-- Avoid this with user-controlled content: --}}
{!! $book->summary !!}
~~~

Unescaped output is only appropriate when the value is trusted and intentionally contains sanitized HTML. Escaping should be the default.

For optional values, use a fallback:

~~~blade
<p>{{ $book->author?->name ?? 'Unknown author' }}</p>
~~~

The null-safe operator ?-> avoids trying to read name when author is null. For relationship properties, make sure the relationship is loaded efficiently; eager loading is covered later.

## 3. Conditions and loops

Blade's directives make common control flow readable:

~~~blade
@if ($book->is_published)
    <span>Published</span>
@elseif ($book->is_draft)
    <span>Draft</span>
@else
    <span>Archived</span>
@endif
~~~

~~~blade
@foreach ($books as $book)
    <article>
        <h2>{{ $loop->iteration }}. {{ $book->title }}</h2>
    </article>
@endforeach
~~~

The $loop variable provides useful information such as iteration, first, and last. For an empty collection, prefer @forelse:

~~~blade
@forelse ($books as $book)
    <p>{{ $book->title }}</p>
@empty
    <p>There are no books to display.</p>
@endforelse
~~~

You can also include a view fragment:

~~~blade
@include('books.partials.card', ['book' => $book])
~~~

Use includes for small fragments. When a fragment needs a clear interface or reusable behavior, a Blade component is often a better choice; the next chapter covers components.

## 4. Comments and assets

Blade comments are removed from rendered HTML:

~~~blade
{{-- This comment is for developers and will not appear in page source. --}}
~~~

Regular HTML comments are sent to the browser:

~~~blade
<!-- Visitors can see this in View Source. -->
~~~

For a basic public asset, use Laravel's asset helper:

~~~blade
<img src="{{ asset('images/cover.jpg') }}" alt="Book cover">
~~~

Place that file at public/images/cover.jpg. For assets processed by Vite, use the @vite directive; that workflow is introduced in the frontend chapter.

## 5. A complete small view

Controller:

~~~php
public function show(Book $book): View
{
    return view('books.show', ['book' => $book]);
}
~~~

View at resources/views/books/show.blade.php:

~~~blade
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ $book->title }} | Reading List</title>
</head>
<body>
    <main>
        <a href="{{ route('books.index') }}">Back to books</a>
        <h1>{{ $book->title }}</h1>
        <p>{{ $book->summary ?? 'No summary has been written yet.' }}</p>
    </main>
</body>
</html>
~~~

route('books.index') generates a URL from a named route, so the view does not hard-code /books.

## Practice

1. Create a resources/views/books/index.blade.php view that displays a heading and loops over $books.
2. Add an empty-state message for when $books has no rows.
3. Print a book title containing <b>Learning</b>. Observe that Blade shows the markup as text rather than making it bold.
4. Add a conditional label for published versus draft books.

### Answers

1. Use @foreach ($books as $book) and print {{ $book->title }} inside the loop.
2. Replace the loop with @forelse ($books as $book) and add @empty with a helpful message before @endforelse.
3. Use {{ $book->title }}. Escaping is automatic; do not switch to {!! !!}.
4. Use @if ($book->is_published) Published @else Draft @endif.

## Challenge: reading list page

Build a page that receives a collection of books, shows each title and publication status, and displays a helpful message when the collection is empty. Make each title link to its named show route.

### Sample answer

~~~blade
@forelse ($books as $book)
    <article>
        <h2>
            <a href="{{ route('books.show', $book) }}">{{ $book->title }}</a>
        </h2>
        <p>{{ $book->is_published ? 'Published' : 'Draft' }}</p>
    </article>
@empty
    <p>Your reading list is empty. Add your first book to get started.</p>
@endforelse
~~~

This assumes a named books.show route and route-model binding for Book.

## Key takeaways

- A Blade view is a presentation template under resources/views.
- Pass data into a view from a route or, more commonly, a controller.
- {{ }} escapes displayed values; keep it as the default for user-controlled text.
- Blade directives include @if, @foreach, and @forelse.
- Named routes and components help avoid duplicated markup and hard-coded URLs.

## Further reading

- [Laravel views](https://laravel.com/docs/13.x/views)
- [Laravel Blade](https://laravel.com/docs/13.x/blade)
- [Laravel routing](https://laravel.com/docs/13.x/routing)
