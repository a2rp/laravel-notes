# Chapter 024: Eloquent Relationships, One-to-One and One-to-Many

Most applications have related records. An author writes many books, while each book belongs to one author. A user may have one profile. Eloquent relationships describe these connections so code can retrieve related data without manually writing every join.

## 1. One-to-one relationship

Suppose each user has one profile. The profiles table stores the foreign key:

~~~php
Schema::create('profiles', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->unique()->constrained()->cascadeOnDelete();
    $table->string('display_name');
    $table->timestamps();
});
~~~

The unique constraint on user_id ensures that one user cannot have multiple profiles.

Define relationships on both models:

~~~php
// In User.php
public function profile(): HasOne
{
    return $this->hasOne(Profile::class);
}
~~~

~~~php
// In Profile.php
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}
~~~

Then access the profile from a user:

~~~php
$displayName = $user->profile?->display_name;
~~~

A missing profile is null, so the null-safe access avoids an error. Create a related profile through the relationship:

~~~php
$user->profile()->create([
    'display_name' => 'Sam',
]);
~~~

The related model must have a suitable mass-assignment policy.

## 2. One-to-many relationship

An author can have many books. Store author_id on each book:

~~~php
Schema::table('books', function (Blueprint $table) {
    $table->foreignId('author_id')->constrained()->cascadeOnDelete();
});
~~~

Author model:

~~~php
public function books(): HasMany
{
    return $this->hasMany(Book::class);
}
~~~

Book model:

~~~php
public function author(): BelongsTo
{
    return $this->belongsTo(Author::class);
}
~~~

Create through the relationship so Laravel fills author_id:

~~~php
$author->books()->create([
    'title' => 'Learning Laravel',
    'status' => 'draft',
]);
~~~

Read the relationship:

~~~php
$books = $author->books()->latest()->get();
$authorName = $book->author?->name;
~~~

The method books() returns a relationship query that can be further filtered. The property books loads related models as a collection. Knowing the difference helps when you need to query in the database versus iterate through already-loaded records.

## 3. Eager load related data

This loop can trigger one query per book when author has not already been loaded:

~~~php
foreach (Book::all() as $book) {
    echo $book->author?->name;
}
~~~

Load the authors with the books up front:

~~~php
$books = Book::with('author')->latest()->get();
~~~

Then use the relation in the view. Eager loading prevents the common N+1 query pattern. A later performance chapter examines this in depth.

## 4. Relationship naming and keys

Eloquent follows conventions such as author_id for a foreign key and id for the referenced primary key. If your schema uses a different name, pass the keys explicitly to the relationship method. Prefer conventional names for new projects because they are easier for other developers to recognize.

Foreign key constraints help the database reject orphaned rows. Choose cascade behavior carefully: cascading a parent deletion may erase every child record.

## Practice

1. Define a User profile one-to-one relationship.
2. Define an Author books one-to-many relationship.
3. Create a book through an author's relationship.
4. Eager load authors for a list of books.
5. Explain why author_id belongs on books in a one-author-to-many-books design.

### Answers

1. User returns hasOne(Profile::class); Profile returns belongsTo(User::class).
2. Author returns hasMany(Book::class); Book returns belongsTo(Author::class).
3. Call $author->books()->create([...]) with validated values.
4. Query with Book::with('author')->get().
5. Every book row needs to point to its one author. The foreign key is stored on the many side.

## Challenge: author profile page

Build a page that loads an author, their profile, and their books. Display the profile name and a list of book titles without generating a query for each book's author.

### Sample answer

Controller:

~~~php
$author = Author::query()
    ->with(['profile', 'books'])
    ->findOrFail($id);

return view('authors.show', ['author' => $author]);
~~~

View:

~~~blade
<h1>{{ $author->profile?->display_name ?? $author->name }}</h1>

<ul>
    @forelse ($author->books as $book)
        <li>{{ $book->title }}</li>
    @empty
        <li>This author has no books yet.</li>
    @endforelse
</ul>
~~~

The page reads only the relationships it needs. If it also prints book authors, eager load that nested relationship using books.author.

## Key takeaways

- A one-to-one relation uses hasOne on the parent and belongsTo on the child.
- A one-to-many relation uses hasMany on the parent and belongsTo on the child.
- The foreign key normally lives on the many side.
- Relationship methods create query builders; relationship properties return loaded values.
- Eager loading prevents repetitive queries when rendering related data.

## Further reading

- [Laravel Eloquent relationships](https://laravel.com/docs/13.x/eloquent-relationships)
- [Laravel migrations](https://laravel.com/docs/13.x/migrations)
