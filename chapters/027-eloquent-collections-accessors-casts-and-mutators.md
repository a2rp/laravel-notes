# Chapter 027: Eloquent Collections, Accessors, Casts, and Mutators

Eloquent returns model objects for individual records and Eloquent collections for groups of models. Casts convert database values into useful PHP types. Accessors shape values when reading a model; mutators transform values when assigning them.

## 1. Work with an Eloquent collection

A query that returns multiple models produces a collection:

~~~php
$books = Book::query()->where('status', 'published')->get();

$titles = $books->pluck('title');
$firstBook = $books->first();
$count = $books->count();
~~~

Collections provide methods such as filter, map, sortBy, and pluck. These methods operate on the rows already loaded into PHP memory. For large data sets, filter in the database or use pagination instead of loading every row first.

Transform a small result:

~~~php
$labels = $books->map(fn (Book $book) => strtoupper($book->title));
~~~

Do not use a collection operation when the same filter should have been applied in SQL; otherwise, the application may download far more data than necessary.

## 2. Cast stored values to PHP types

Define casts on a model:

~~~php
protected function casts(): array
{
    return [
        'published_at' => 'datetime',
        'is_featured' => 'boolean',
        'metadata' => 'array',
    ];
}
~~~

A date column becomes a date-time object; a JSON column can become an array; a boolean-like value becomes a boolean. Casts make it easier to work with the model consistently.

An enum can represent a finite set of application states:

~~~php
enum BookStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';
}
~~~

~~~php
protected function casts(): array
{
    return [
        'status' => BookStatus::class,
    ];
}
~~~

Make sure the database values match the enum cases. A value outside the enum can cause a casting error.

## 3. Accessors and mutators

A modern accessor uses Attribute::make:

~~~php
use Illuminate\Database\Eloquent\Casts\Attribute;

protected function titleLabel(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) =>
            trim($attributes['title']) . ' — Reading List',
    );
}
~~~

If the model has title set to Learning Laravel, reading title_label returns a formatted label. Accessors should normally derive presentation-friendly values without changing the stored data.

A mutator can normalize input when assigning it:

~~~php
protected function slug(): Attribute
{
    return Attribute::make(
        set: fn (string $value) => strtolower(trim($value)),
    );
}
~~~

Now assigning a slug passes through the normalization. The database should still enforce uniqueness and the request should validate allowed input.

Avoid surprising transformations. If a value is important to a domain rule, make the rule explicit in an application service or validated command instead of hiding it in a clever accessor.

## 4. Sensitive casts

Laravel provides casts for encrypted and hashed values. Encrypted values can be decrypted by the application but are not searchable in the same way as ordinary plaintext columns. Hashed values are one-way and are appropriate for values such as passwords, which should normally use Laravel's authentication and hashing tools.

Do not store a password in plain text. Avoid logging personal data or encrypted values. Encryption does not remove the need to protect APP_KEY and backups.

## 5. Serialization and hidden fields

When a model is converted to JSON or an array, selected attributes can be hidden:

~~~php
protected $hidden = [
    'internal_notes',
];
~~~

This controls serialization, not authorization. Do not assume that hiding a field makes it safe to expose every other model property. For API responses, use dedicated API resources to choose exactly what leaves the server.

## Practice

1. Retrieve the titles from a collection of books.
2. Cast published_at as a date-time value and is_featured as a boolean.
3. Create a mutator that trims and lowercases a slug.
4. Explain why collection filtering is a poor choice for millions of rows.
5. Explain why hidden fields are not an authorization system.

### Answers

1. Use $books->pluck('title').
2. Add published_at => datetime and is_featured => boolean to the model casts.
3. Define an Attribute mutator whose set callback returns strtolower(trim($value)).
4. It loads data into PHP memory and makes the application process every row; filter and paginate in the database instead.
5. Hidden affects array or JSON serialization. Authorization decides whether a user may access the underlying record or action.

## Challenge: normalize and expose a safe label

Add a slug mutator, a date cast for published_at, and a derived title label. Keep internal_notes out of default model serialization and explain why an API resource is still preferable.

### Sample answer

~~~php
protected function casts(): array
{
    return [
        'published_at' => 'datetime',
    ];
}

protected function slug(): Attribute
{
    return Attribute::make(
        set: fn (string $value) => strtolower(trim($value)),
    );
}

protected function titleLabel(): Attribute
{
    return Attribute::make(
        get: fn () => $this->title . ' — Reading List',
    );
}

protected $hidden = ['internal_notes'];
~~~

The exact accessor signature should be checked against the installed Laravel version. Use an API resource to explicitly define the response fields; hiding one field does not guarantee the rest of the model is appropriate to expose.

## Key takeaways

- Eloquent collections are convenient for small sets already loaded from the database.
- Casts convert database values into useful PHP types.
- Accessors format values when reading; mutators transform values when assigning.
- Sensitive attributes require careful storage, serialization, and key management.
- Use API resources to define intentional response shapes.

## Further reading

- [Laravel Eloquent mutators and casting](https://laravel.com/docs/13.x/eloquent-mutators)
- [Laravel Eloquent collections](https://laravel.com/docs/13.x/eloquent-collections)
- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
