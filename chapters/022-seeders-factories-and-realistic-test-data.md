# Chapter 022: Seeders, Factories, and Realistic Test Data

A database starts empty, which makes it hard to explore pages and test application behavior. Seeders insert repeatable starting data. Factories describe how to create model instances with realistic values, and can be reused by seeders and tests.

## 1. Generate a model factory

Create a factory for Book:

~~~text
php artisan make:factory BookFactory --model=Book
~~~

Edit database/factories/BookFactory.php:

~~~php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;

class BookFactory extends Factory
{
    public function definition(): array
    {
        return [
            'title' => fake()->sentence(4),
            'summary' => fake()->paragraph(),
            'status' => fake()->randomElement(['draft', 'published']),
        ];
    }
}
~~~

The factory definition returns default model attributes. Laravel's Faker integration supplies generated values. Ensure the fields match the actual model and migration. Do not place real personal data or production secrets in seeds.

## 2. Create records with a factory

In Tinker, create a single book or a collection:

~~~text
php artisan tinker
~~~

~~~php
App\Models\Book::factory()->create();
App\Models\Book::factory()->count(20)->create();
~~~

The create method persists records. The make method creates unsaved model instances, useful when code needs an object without writing to the database.

If Book uses HasFactory, Laravel can discover its factory:

~~~php
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Book extends Model
{
    use HasFactory;
}
~~~

## 3. Add named factory states

Factories can describe intentional variations:

~~~php
public function published(): static
{
    return $this->state(fn () => [
        'status' => 'published',
        'published_at' => now(),
    ]);
}
~~~

Use the state like this:

~~~php
Book::factory()->published()->count(5)->create();
~~~

A named state is clearer than repeating an array of override values in many tests.

## 4. Organize repeatable seed data

Create a seeder:

~~~text
php artisan make:seeder BookSeeder
~~~

~~~php
namespace Database\Seeders;

use App\Models\Book;
use Illuminate\Database\Seeder;

class BookSeeder extends Seeder
{
    public function run(): void
    {
        Book::factory()->published()->count(8)->create();
        Book::factory()->count(3)->create(['status' => 'draft']);
    }
}
~~~

Register it in DatabaseSeeder:

~~~php
public function run(): void
{
    $this->call(BookSeeder::class);
}
~~~

Run the seeders:

~~~text
php artisan db:seed
~~~

During local development, migrations and seeds can be run together:

~~~text
php artisan migrate --seed
~~~

A command that resets the database and seeds it is convenient for local practice, but it deletes data. Confirm your environment before running it.

## 5. Keep seeders deterministic where it matters

Random data is useful for browsing and load tests, but tests should arrange the exact records they need. Prefer explicit factory values in a test instead of depending on a large random seed database.

For repeatable application demo content, fixed records may be more appropriate than random values. Use stable identifiers or firstOrCreate when a seeder should avoid duplicating a known record.

## Practice

1. Create a BookFactory that generates a title and status.
2. Use it to create 20 books.
3. Add a published state that sets status and a publication timestamp.
4. Create a BookSeeder and register it in DatabaseSeeder.
5. Explain why production data should not be used as a learning fixture.

### Answers

1. Return an array from definition() using Faker values for title and status.
2. Run Book::factory()->count(20)->create() in Tinker or a seeder.
3. Add a state method that returns status=published and a published_at value.
4. Call the seeder from DatabaseSeeder and run php artisan db:seed.
5. Production data may contain sensitive personal information and should not be copied into development or public repositories.

## Challenge: build a small demo library

Create a factory state for published books and seed eight published and three draft books. Add one fixed example book that can be found reliably in a demo.

### Sample answer

~~~php
// BookFactory state:
public function published(): static
{
    return $this->state(fn () => [
        'status' => 'published',
        'published_at' => now(),
    ]);
}
~~~

~~~php
// BookSeeder:
public function run(): void
{
    Book::factory()->published()->count(8)->create();
    Book::factory()->count(3)->create(['status' => 'draft']);

    Book::firstOrCreate(
        ['slug' => 'laravel-for-beginners'],
        [
            'title' => 'Laravel for Beginners',
            'status' => 'published',
            'published_at' => now(),
        ],
    );
}
~~~

This assumes the books table has a unique slug column and published_at column. Seed only local or intentionally managed demo databases.

## Key takeaways

- Factories describe reusable model attributes; seeders orchestrate persistent sample data.
- Factory states give a name to common variations.
- Use explicit arrangements in tests and avoid depending on random seed data.
- Keep real personal data and secrets out of development fixtures.
- Database-reset commands can destroy data; use them only in a confirmed safe environment.

## Further reading

- [Laravel database seeding](https://laravel.com/docs/13.x/seeding)
- [Laravel model factories](https://laravel.com/docs/13.x/eloquent-factories)
