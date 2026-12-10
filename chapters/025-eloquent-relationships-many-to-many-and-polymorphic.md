# Chapter 025: Eloquent Relationships, Many-to-Many and Polymorphic

A many-to-many relationship connects records from both sides. A book can have several categories, and each category can contain several books. A polymorphic relationship lets one child model belong to more than one parent model type, such as a comment attached to either a post or a video.

## 1. Many-to-many tables

A many-to-many relationship uses a pivot table containing both foreign keys. For books and categories, the conventional table name is category_book, with the model names in alphabetical order:

~~~php
Schema::create('category_book', function (Blueprint $table) {
    $table->foreignId('book_id')->constrained()->cascadeOnDelete();
    $table->foreignId('category_id')->constrained()->cascadeOnDelete();
    $table->primary(['book_id', 'category_id']);
});
~~~

The composite primary key prevents attaching the same category to the same book twice. If the pivot has its own ID or extra attributes, design the indexes to preserve the uniqueness rule.

## 2. Define belongsToMany on both models

Book model:

~~~php
public function categories(): BelongsToMany
{
    return $this->belongsToMany(Category::class);
}
~~~

Category model:

~~~php
public function books(): BelongsToMany
{
    return $this->belongsToMany(Book::class);
}
~~~

Attach and detach existing categories:

~~~php
$book->categories()->attach($categoryId);
$book->categories()->detach($categoryId);
~~~

Synchronize to exactly the selected set:

~~~php
$book->categories()->sync([2, 5, 8]);
~~~

Use sync only after validating that submitted category IDs exist and the current user may assign them. It removes associations not included in the supplied list. Use syncWithoutDetaching when you want to add links without removing existing ones.

## 3. Store pivot attributes

A pivot table can include extra information, such as when a member joined a team. Add the field and tell the relationship to include it:

~~~php
public function teams(): BelongsToMany
{
    return $this->belongsToMany(Team::class)
        ->withPivot('role')
        ->withTimestamps();
}
~~~

Attach a team with extra pivot data:

~~~php
$user->teams()->attach($teamId, ['role' => 'editor']);
~~~

Read it through the pivot property:

~~~php
foreach ($user->teams as $team) {
    echo $team->pivot->role;
}
~~~

If the pivot table has domain behavior, custom lifecycle needs, or many attributes, consider promoting it to a dedicated model and an explicit association design.

## 4. Polymorphic relationships

Suppose both posts and videos can have comments. The comments table stores commentable_id and commentable_type:

~~~php
Schema::create('comments', function (Blueprint $table) {
    $table->id();
    $table->text('body');
    $table->morphs('commentable');
    $table->timestamps();
});
~~~

Each parent defines morphMany:

~~~php
// In Post.php and Video.php
public function comments(): MorphMany
{
    return $this->morphMany(Comment::class, 'commentable');
}
~~~

The child defines morphTo:

~~~php
public function commentable(): MorphTo
{
    return $this->morphTo();
}
~~~

Create a comment for either parent:

~~~php
$post->comments()->create(['body' => 'Helpful explanation.']);
$video->comments()->create(['body' => 'Great demonstration.']);
~~~

Eloquent stores the parent type and key. For long-lived systems, consider a morph map so database values use stable aliases rather than PHP class names. This makes refactoring model namespaces less likely to change stored values.

## 5. Choose relationships deliberately

A normal foreign key is easier to constrain than a polymorphic key because the database cannot use one standard foreign key constraint for several possible parent tables. Use polymorphism when the flexibility is useful, and add application-level validation, indexes, and deletion behavior deliberately.

For many-to-many data, keep pivot operations behind authorization and validation. Never trust submitted IDs simply because they are integers.

## Practice

1. Create a pivot table for books and categories.
2. Attach category 4 to a book.
3. Replace the book's category list with IDs 2 and 5.
4. Design a comments table that supports posts and videos.
5. Explain one tradeoff of a polymorphic relationship.

### Answers

1. Create category_book with book_id and category_id foreign keys and a unique composite key.
2. Call $book->categories()->attach(4).
3. Call $book->categories()->sync([2, 5]) after validating and authorizing those IDs.
4. Include commentable_id and commentable_type, often created with morphs('commentable').
5. The database cannot enforce a conventional foreign key from a polymorphic key to multiple parent tables, so integrity needs additional application design.

## Challenge: assign categories safely

Build a controller update that accepts a validated array of category IDs, updates the book's categories, and redirects back. State the authorization check that must happen first.

### Sample answer

~~~php
public function updateCategories(Request $request, Book $book)
{
    $this->authorize('update', $book);

    $validated = $request->validate([
        'categories' => ['array'],
        'categories.*' => ['integer', 'exists:categories,id'],
    ]);

    $book->categories()->sync($validated['categories'] ?? []);

    return redirect()
        ->route('books.show', $book)
        ->with('status', 'Categories updated.');
}
~~~

The policy must decide whether the current user can update this book. If categories belong to a tenant or organization, also scope the existence check to the current tenant so an ID from another tenant cannot be attached.

## Key takeaways

- Many-to-many relations use a pivot table with foreign keys for both sides.
- attach, detach, sync, and syncWithoutDetaching change associations in different ways.
- withPivot exposes extra pivot fields; withTimestamps tracks association updates.
- Polymorphic relations use a type and ID pair to support several possible parent models.
- Validate and authorize all relationship changes; consider database integrity limitations.

## Further reading

- [Laravel many-to-many relationships](https://laravel.com/docs/13.x/eloquent-relationships#many-to-many)
- [Laravel polymorphic relationships](https://laravel.com/docs/13.x/eloquent-relationships#polymorphic-relationships)
