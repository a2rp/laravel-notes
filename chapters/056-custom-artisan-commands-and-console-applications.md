# Chapter 056: Custom Artisan Commands and Console Applications

Artisan commands help developers and operators run repeatable tasks from a terminal. A custom command can import data, prune old records, or rebuild a report. Keep commands predictable, provide clear output, and protect destructive work.

## 1. Generate a command

~~~text
php artisan make:command ReportPublishedBooks
~~~

Laravel creates a command class under app/Console/Commands in a standard application structure. Define its name and description in the generated signature and implement handle:

~~~php
protected $signature = 'books:report {--status=published}';
protected $description = 'Report the number of books by status';

public function handle(): int
{
    $status = $this->option('status');

    $count = Book::query()
        ->where('status', $status)
        ->count();

    $this->info("There are {$count} {$status} books.");

    return self::SUCCESS;
}
~~~

The console kernel or command discovery loads application commands according to the project's Laravel structure. Use php artisan list to confirm that your command is registered.

## 2. Accept arguments and options

An argument is usually a required or optional positional value. An option is named and often has a default. Define them in the signature and validate their values inside handle.

Never assume a terminal argument is safe. Restrict choices, check that files exist, and confirm the current environment before destructive changes.

## 3. Provide helpful output and exit codes

Use line, info, comment, warn, and error methods to communicate progress. Return SUCCESS when the task finishes and FAILURE when it cannot complete. A scheduled command or deployment script can use the exit code to detect failure.

For long operations, show progress. Avoid printing passwords, tokens, or full personal records.

## 4. Make destructive commands safe

A command that deletes or changes many records should support a dry-run option:

~~~php
protected $signature = 'books:prune {--dry-run}';
~~~

When dry-run is enabled, report what would happen without changing data. For a destructive live operation, ask for confirmation when appropriate, but do not rely on interactive prompts in scheduled automation. Provide a force option only with clear safeguards and environment checks.

Use chunking for large datasets and make the operation repeatable. Prefer soft deletion or archival when the product needs recovery.

## 5. Test command behavior

Laravel can invoke commands through Artisan in tests:

~~~php
$this->artisan('books:report --status=published')
    ->expectsOutputToContain('published books')
    ->assertExitCode(0);
~~~

Test the output, exit status, and resulting database changes. A command with a dry run should be tested to ensure it does not mutate data.

## Practice

1. Create a command named books:report.
2. Add a status option with published as its default.
3. Print the count and return success.
4. Add a dry-run option to a cleanup command.
5. Why should commands return a non-zero exit code on failure?

### Answers

1. Run php artisan make:command and set the signature to books:report.
2. Define an option such as {--status=published}.
3. Query the count, print an informative message, and return self::SUCCESS.
4. Check the option before performing deletion; print intended changes without modifying records.
5. Scripts, schedulers, and operators need to detect that the command did not complete successfully.

## Challenge: prune stale drafts with dry-run

Create a command that identifies old draft books, reports how many would be affected, and deletes them only when a dry-run flag is absent and the environment is explicitly safe.

### Sample answer

~~~php
protected $signature = 'books:prune {--days=90} {--dry-run}';
protected $description = 'Remove old draft books';

public function handle(): int
{
    $days = max(1, (int) $this->option('days'));
    $query = Book::query()
        ->where('status', 'draft')
        ->where('created_at', '<', now()->subDays($days));

    $count = $query->count();

    if ($this->option('dry-run')) {
        $this->info("Would remove {$count} draft books.");
        return self::SUCCESS;
    }

    if (! app()->environment('local', 'testing')) {
        $this->error('This command is restricted to safe environments.');
        return self::FAILURE;
    }

    $query->delete();
    $this->info("Removed {$count} draft books.");

    return self::SUCCESS;
}
~~~

For a real production cleanup, replace the local-only guard with an approved operational process, backup strategy, audit trail, and explicit confirmation or controlled deployment permission.

## Key takeaways

- Artisan commands package repeatable terminal tasks.
- Use clear signatures, descriptions, output, and exit codes.
- Validate arguments and options like any other external input.
- Add dry-run behavior and environment safeguards to destructive operations.
- Test output, exit status, and side effects.

## Further reading

- [Laravel Artisan](https://laravel.com/docs/13.x/artisan)
- [Laravel console tests](https://laravel.com/docs/13.x/console-tests)
