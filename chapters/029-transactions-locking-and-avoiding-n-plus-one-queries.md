# Chapter 029: Transactions, Locking, and Avoiding N+1 Queries

A database transaction groups related writes so they succeed or fail together. Locks help coordinate concurrent changes to the same data. Eager loading reduces repetitive queries when a page displays related models.

## 1. Why transactions matter

Imagine a purchase that creates an order and decreases inventory. If the order is saved but inventory is not updated, the data is inconsistent. Wrap the operations in a transaction:

~~~php
use Illuminate\Support\Facades\DB;

$order = DB::transaction(function () use ($validated) {
    $order = Order::create($validated);

    foreach ($validated['items'] as $item) {
        $order->items()->create($item);
    }

    return $order;
});
~~~

If an exception occurs inside the closure, Laravel rolls the transaction back. If the closure completes, it commits. Keep transactions focused and do not make slow external HTTP requests while holding one open.

Laravel can retry a transaction after deadlocks by supplying an attempt count where supported by the installed version:

~~~php
DB::transaction(function () {
    // Related database writes.
}, attempts: 3);
~~~

Confirm the supported signature in the Laravel version used by the project.

## 2. Lock rows during critical updates

For a balance or inventory operation, read the row inside a transaction and lock it for the duration of the transaction:

~~~php
DB::transaction(function () use ($productId, $quantity) {
    $product = Product::query()
        ->whereKey($productId)
        ->lockForUpdate()
        ->firstOrFail();

    if ($product->stock < $quantity) {
        throw new RuntimeException('Not enough stock.');
    }

    $product->decrement('stock', $quantity);
});
~~~

The row lock makes another transaction wait before changing the same row, depending on the database engine and isolation level. Always keep the transaction short. Add appropriate constraints and test concurrency with the actual database engine.

A lock does not replace validation or authorization. It protects a concurrent data operation, not the user's permission to perform it.

## 3. Recognize the N+1 query problem

This code can perform one query for books and one additional query for each book's author:

~~~php
$books = Book::all();

foreach ($books as $book) {
    echo $book->author?->name;
}
~~~

For 100 books, the request may perform about 101 queries. Eager load the relationship:

~~~php
$books = Book::with('author')->get();
~~~

Nested relationships can be loaded with dot notation:

~~~php
$books = Book::with('author.profile')->get();
~~~

You can constrain eager-loaded records:

~~~php
$books = Book::with([
    'author' => fn ($query) => $query->select('id', 'name'),
])->get();
~~~

Include the related model's key columns so Eloquent can match each author to its books.

## 4. Load only what the page needs

Select only the columns the page needs:

~~~php
$books = Book::query()
    ->select(['id', 'author_id', 'title'])
    ->with('author:id,name')
    ->latest()
    ->paginate(20);
~~~

The foreign key author_id is necessary for matching the relationship. Profile database performance with query logging or a development tool before optimizing. Prematurely complex queries can make code harder to maintain.

## 5. Keep external work outside transactions

Do not send email, call a payment API, or wait on a remote service inside a database transaction unless the system has a deliberate reliability design. The external side effect may succeed while the database rolls back. A common design commits data first and then dispatches a queued job or uses an outbox pattern for reliable delivery.

## Practice

1. Explain what a transaction does if the second of two writes fails.
2. Use lockForUpdate for a stock update.
3. Fix an N+1 query when a book list displays authors.
4. Why should a transaction remain short?
5. Why is an external email call risky inside a transaction?

### Answers

1. Laravel rolls back the transaction so the first write is not left committed alone.
2. Start a transaction, query the product with lockForUpdate, verify stock, and decrement before committing.
3. Use Book::with('author')->get() or paginate the eager-loaded query.
4. Long transactions hold locks and database resources, increasing contention and timeout risk.
5. The email may be sent even if the database later rolls back; queue it after commit or use a reliable event/outbox approach.

## Challenge: reserve inventory atomically

Reserve a requested quantity from a product. Ensure the row is locked, insufficient stock causes no partial update, and order creation happens in the same transaction.

### Sample answer

~~~php
DB::transaction(function () use ($productId, $quantity, $user) {
    $product = Product::query()
        ->whereKey($productId)
        ->lockForUpdate()
        ->firstOrFail();

    if ($quantity < 1 || $product->stock < $quantity) {
        throw ValidationException::withMessages([
            'quantity' => 'The requested quantity is not available.',
        ]);
    }

    $product->decrement('stock', $quantity);

    Order::create([
        'user_id' => $user->id,
        'product_id' => $product->id,
        'quantity' => $quantity,
    ]);
});
~~~

The code assumes authorization already confirmed the user can order the product and that quantity was validated. Database constraints should also enforce basic invariants. In a real checkout, payment and order state require a broader design than this small example.

## Key takeaways

- Transactions make related database writes all-or-nothing.
- Row locks coordinate concurrent changes but should be used in short transactions.
- Eager loading prevents N+1 queries when displaying related models.
- Select the keys needed to match relationships when narrowing columns.
- Keep external calls out of database transactions unless a reliability pattern accounts for partial success.

## Further reading

- [Laravel database transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [Laravel pessimistic locking](https://laravel.com/docs/13.x/queries#pessimistic-locking)
- [Laravel Eloquent eager loading](https://laravel.com/docs/13.x/eloquent-relationships#eager-loading)
