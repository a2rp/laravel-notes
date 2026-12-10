# Chapter 021: Migrations, Schema Changes, and Rollbacks

A migration is a version-controlled description of a database schema change. It lets teammates and deployment environments build the same tables in the same order. Instead of manually changing each database, commit the migration code and run it through Artisan.

## 1. Create a migration

Generate a migration for a books table:

~~~text
php artisan make:migration create_books_table
~~~

Laravel creates a timestamped file in database/migrations. A typical migration looks like this:

~~~php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->string('title', 160);
            $table->text('summary')->nullable();
            $table->string('status')->default('draft');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};
~~~

up describes applying the change. down describes reversing it. The books table now has an ID, a title, an optional summary, a default draft status, and created_at/updated_at timestamps.

## 2. Run and inspect migrations

Run pending migrations:

~~~text
php artisan migrate
~~~

Check migration state:

~~~text
php artisan migrate:status
~~~

Laravel records completed migrations in a migrations table. A migration should be committed with the code that depends on the schema. Review the generated file before running it, especially if it changes or removes data.

## 3. Add an index and a foreign key

Indexes help the database find rows efficiently and can enforce uniqueness. A foreign key expresses a relationship between tables:

~~~php
Schema::create('books', function (Blueprint $table) {
    $table->id();
    $table->foreignId('author_id')->constrained()->cascadeOnDelete();
    $table->string('slug')->unique();
    $table->string('title', 160);
    $table->timestamps();
});
~~~

Use cascade deletion only when deleting the parent should truly delete dependent rows. If the data has legal, accounting, or audit value, a restrictive rule or soft deletion may be more appropriate. Choose constraints based on the application's domain.

For common lookups, add an index:

~~~php
$table->index(['status', 'created_at']);
~~~

Indexes speed some reads but take storage and make writes more expensive. Add indexes for real query patterns rather than indexing every column.

## 4. Evolve a schema safely

When a table already exists, create a new migration rather than rewriting a migration that teammates or production have already run:

~~~text
php artisan make:migration add_published_at_to_books_table
~~~

~~~php
public function up(): void
{
    Schema::table('books', function (Blueprint $table) {
        $table->timestamp('published_at')->nullable();
    });
}

public function down(): void
{
    Schema::table('books', function (Blueprint $table) {
        $table->dropColumn('published_at');
    });
}
~~~

For large production tables, a schema change can lock or rewrite data. Plan an expand-and-contract rollout: add a compatible column first, deploy code that can read both old and new forms if needed, backfill safely, and remove the old column in a later release.

## 5. Rollbacks and destructive commands

A rollback runs down for the most recent migration batch:

~~~text
php artisan migrate:rollback
~~~

A fresh migration rebuilds the schema from scratch and deletes all table data:

~~~text
php artisan migrate:fresh
~~~

Use migrate:fresh only on a disposable local or test database whose data can be lost. Do not run it against production. Back up data before risky changes, and use an explicit deployment process for production schema changes.

## Practice

1. Create a migration for a books table with title, status, and timestamps.
2. Add an optional summary field.
3. Add a unique slug.
4. Explain the difference between up and down.
5. Which command completely drops and recreates tables, and where is it safe?

### Answers

1. Generate a migration and use Schema::create with a Blueprint.
2. Add a text summary column with nullable().
3. Add a string slug column followed by unique().
4. up applies the schema change; down reverses it when Laravel rolls the migration back.
5. migrate:fresh drops and recreates tables; use it only with disposable local or test data.

## Challenge: add publication metadata safely

Create one initial migration for books, then a second migration that adds nullable published_at and a useful index for status and publication date. Describe how you would deploy this if the table already held important production data.

### Sample answer

Initial table:

~~~php
Schema::create('books', function (Blueprint $table) {
    $table->id();
    $table->string('title', 160);
    $table->string('status')->default('draft');
    $table->timestamps();
});
~~~

Follow-up migration:

~~~php
Schema::table('books', function (Blueprint $table) {
    $table->timestamp('published_at')->nullable();
    $table->index(['status', 'published_at']);
});
~~~

For a production table, assess lock and runtime costs, back up data, deploy a backward-compatible nullable column, backfill in manageable batches if needed, and only then deploy code that depends on the new value. Do not rewrite an already-applied migration.

## Key takeaways

- Migrations document schema changes in version control.
- up applies a migration; down reverses it.
- Use new migrations to evolve an established database.
- Constraints and indexes should reflect real data rules and query patterns.
- Destructive commands and rollback operations require a verified target environment and backup plan.

## Further reading

- [Laravel migrations](https://laravel.com/docs/13.x/migrations)
- [Laravel database](https://laravel.com/docs/13.x/database)
