# Chapter 038: Mail, Markdown Emails, and Queued Delivery

Applications send email for account verification, receipts, alerts, and other workflows. Laravel's mail API lets you define a message once and deliver it through a configured mail transport. For slow or unreliable delivery, queue the message so the web request can respond quickly.

## 1. Configure a mail transport

Mail settings come from configuration and environment values. Use a local mail catcher or test transport during development. Production credentials belong in the deployment secret store, not in source control.

Verify configuration without printing passwords. Send a test message only to an address you control and monitor the mail provider's delivery status.

## 2. Generate a Mailable

Create a Markdown mailable and template:

~~~text
php artisan make:mail BookPublished --markdown=mail.books.published
~~~

A modern Laravel mailable may define an envelope and content:

~~~php
namespace App\Mail;

use App\Models\Book;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;

class BookPublished extends Mailable
{
    use Queueable, SerializesModels;

    public function __construct(public Book $book)
    {
    }

    public function envelope(): Envelope
    {
        return new Envelope(
            subject: 'A book was published',
        );
    }

    public function content(): Content
    {
        return new Content(
            markdown: 'mail.books.published',
        );
    }
}
~~~

Check the generated class in the installed Laravel version; APIs can evolve. The template can display the passed model:

~~~blade
@component('mail::message')
# {{ $book->title }} is published

A new book is now available.

@component('mail::button', ['url' => route('books.show', $book)])
Read the book
@endcomponent

Thanks,<br>
{{ config('app.name') }}
@endcomponent
~~~

Mail templates should be readable on mobile and should not expose private data to unintended recipients.

## 3. Send a message

Send synchronously for a small operation:

~~~php
use App\Mail\BookPublished;
use Illuminate\Support\Facades\Mail;

Mail::to($user->email)->send(new BookPublished($book));
~~~

Mail is an external side effect. The provider can be slow or temporarily unavailable. For user-facing requests, queue mail when possible:

~~~php
Mail::to($user->email)->queue(new BookPublished($book));
~~~

The Mailable can implement ShouldQueue or use queueing behavior appropriate for the Laravel version. Configure a queue connection and run a worker for queued delivery.

## 4. Queue mail after database commit

If the mail describes a record created inside a transaction, send or enqueue it only after the transaction commits. Otherwise, a worker could process an email about a record that later rolls back. Laravel provides after-commit queue behavior; check the supported configuration and mailable options in your version.

Avoid sending mail for every row in a large loop synchronously. Batch or queue messages, and respect provider rate limits.

## 5. Test mail behavior

Use Laravel's mail fake to assert that a message was sent or queued without contacting a real provider:

~~~php
Mail::fake();

// Perform an application action...

Mail::assertSent(BookPublished::class);
~~~

Use assertQueued when the application queues the message. Keep production recipient addresses out of tests and logs.

## Practice

1. Generate a Markdown mailable.
2. Send it to a known user with Mail.
3. Explain why email may be queued instead of sent synchronously.
4. Why should a notification wait until the transaction commits?
5. Write a test that asserts a Mailable was sent without contacting the provider.

### Answers

1. Run php artisan make:mail BookPublished --markdown=mail.books.published.
2. Use Mail::to($user->email)->send(new BookPublished($book)).
3. A remote mail server can be slow or fail; a queue lets the web request finish and allows retries.
4. The email should not describe data that was rolled back and never committed.
5. Call Mail::fake(), trigger the behavior, then Mail::assertSent(BookPublished::class).

## Challenge: queue a publication email

When a book becomes published, queue a Markdown email to subscribed readers after the database update is committed. Add a test that verifies the message was queued.

### Sample answer

~~~php
Mail::to($reader->email)->queue(new BookPublished($book));
~~~

Configure the mailable or queue to run after commit according to the installed Laravel version. Then test:

~~~php
Mail::fake();

$book->update(['status' => 'published']);

// Trigger the publication action or event.

Mail::assertQueued(BookPublished::class);
~~~

In a real application, use an event or application service to avoid sending duplicate messages on every update. Consider unsubscribe preferences, privacy, provider limits, and failure monitoring.

## Key takeaways

- Configure the mail transport per environment and keep credentials secret.
- Mailables encapsulate subject, content, and template data.
- Queue mail to keep slow external delivery out of the web response.
- Dispatch mail after database commit when it depends on newly written data.
- Use mail fakes to test behavior without sending real messages.

## Further reading

- [Laravel mail](https://laravel.com/docs/13.x/mail)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Laravel testing mail](https://laravel.com/docs/13.x/mail#testing)
