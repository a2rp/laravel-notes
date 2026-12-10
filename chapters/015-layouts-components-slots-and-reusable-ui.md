# Chapter 015: Layouts, Components, Slots, and Reusable UI

Most pages share a header, navigation, footer, and basic document structure. Copying that markup into every view creates duplication: a small change must be repeated, and pages can drift apart. Blade layouts and components let you build a shared shell and reuse smaller UI pieces.

## 1. Create a layout with sections

Create resources/views/layouts/app.blade.php:

~~~blade
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title', 'Reading List')</title>
</head>
<body>
    <header>
        <a href="{{ route('books.index') }}">Reading List</a>
        <nav>
            <a href="{{ route('books.index') }}">Books</a>
        </nav>
    </header>

    <main>
        @yield('content')
    </main>

    <footer>
        <small>Learning Laravel one page at a time.</small>
    </footer>
</body>
</html>
~~~

A page can extend the layout:

~~~blade
@extends('layouts.app')

@section('title', 'All books')

@section('content')
    <h1>Books</h1>
    <p>Browse the reading list.</p>
@endsection
~~~

The @yield directives mark places that child views can fill. A default title is supplied in case a child does not define its own title. @extends, @section, and @endsection connect the child page to the layout.

## 2. Make a reusable component

Create a component with Artisan:

~~~text
php artisan make:component StatusBadge
~~~

Laravel creates a PHP class and a Blade view. An anonymous component can also be created by adding a Blade file under resources/views/components; use a component class when the component needs typed inputs or logic.

For a simple badge, create resources/views/components/status-badge.blade.php:

~~~blade
@props(['status'])

<span class="badge badge-{{ $status }}">
    {{ ucfirst($status) }}
</span>
~~~

Use it with a component tag:

~~~blade
<x-status-badge :status="$book->status" />
~~~

The colon tells Blade that the attribute is a PHP expression. Without it, the attribute value would be treated as a string. Components are useful for repeated pieces such as badges, buttons, alerts, cards, and form fields.

## 3. Use slots for flexible content

A component's default slot is the content between its opening and closing tags. Create resources/views/components/card.blade.php:

~~~blade
<article class="card">
    <div class="card__body">
        {{ $slot }}
    </div>
</article>
~~~

Use it around content:

~~~blade
<x-card>
    <h2>{{ $book->title }}</h2>
    <p>{{ $book->summary }}</p>
</x-card>
~~~

For a named slot, define it with x-slot:

~~~blade
<x-card>
    <x-slot:heading>
        <h2>{{ $book->title }}</h2>
    </x-slot:heading>

    <p>{{ $book->summary }}</p>
</x-card>
~~~

Update the component:

~~~blade
<article class="card">
    <header class="card__heading">{{ $heading }}</header>
    <div class="card__body">{{ $slot }}</div>
</article>
~~~

Named slots make the component structure explicit. Keep component APIs small and predictable; a component with many unrelated options becomes hard to understand.

## 4. Attributes and defaults

A component can declare a default value:

~~~blade
@props([
    'type' => 'button',
    'variant' => 'primary',
])

<button type="{{ $type }}" {{ $attributes->class(['button', 'button--' . $variant]) }}>
    {{ $slot }}
</button>
~~~

Usage:

~~~blade
<x-button>Save</x-button>
<x-button type="submit" variant="danger">Delete</x-button>
~~~

The attribute bag carries additional HTML attributes such as id, disabled, or aria-label. Do not construct class names from untrusted input without checking that the input is an expected value.

## 5. Layouts versus components

Use a layout for the shared page frame: document structure, navigation, and common page regions. Use a component for a smaller reusable element with a clear interface. Use an include for a lightweight view fragment that does not need a component API.

A practical page might extend the application layout, then render a list of book-card components. This keeps the page structure readable while avoiding repeated HTML.

## Practice

1. Add a shared layout with a title section and a content section.
2. Make a page extend the layout and provide its own title.
3. Create a badge component with a status input and display that input safely.
4. Create a card component that accepts a heading slot and default body slot.
5. Add a button component that passes through a disabled attribute.

### Answers

1. Add @yield('title') in the document title and @yield('content') where the page body should render.
2. Use @extends('layouts.app'), then define @section('title', 'My page') and @section('content') ... @endsection.
3. Declare @props(['status']) and print {{ $status }} inside the badge.
4. Render {{ $heading }} in the header and {{ $slot }} in the body; pass heading with x-slot:heading.
5. Print the component attribute bag on the button, or explicitly bind a boolean prop and render disabled only when it is true.

## Challenge: standardize book cards

Build a book-card component that shows the title, author, status badge, and a link to the detail page. Use the component inside an index view that extends the application layout.

### Sample answer

Component at resources/views/components/book-card.blade.php:

~~~blade
@props(['book'])

<article class="book-card">
    <h2>
        <a href="{{ route('books.show', $book) }}">{{ $book->title }}</a>
    </h2>
    <p>By {{ $book->author?->name ?? 'Unknown author' }}</p>
    <x-status-badge :status="$book->status" />
</article>
~~~

Index view:

~~~blade
@extends('layouts.app')

@section('title', 'Books')

@section('content')
    <h1>Books</h1>

    @forelse ($books as $book)
        <x-book-card :book="$book" />
    @empty
        <p>No books yet.</p>
    @endforelse
@endsection
~~~

The sample assumes the named detail route and author relationship exist. If the author is not eager-loaded, add eager loading in the controller to avoid repeated queries.

## Key takeaways

- Layouts provide a shared page frame; child views fill named sections.
- Components package reusable markup behind a small interface.
- A component's default slot holds its inner content; named slots provide labeled regions.
- Use escaped output for text and pass expected values to component props.
- Keep presentation in Blade and prepare data in application code.

## Further reading

- [Laravel Blade templates](https://laravel.com/docs/13.x/blade)
- [Laravel views](https://laravel.com/docs/13.x/views)
