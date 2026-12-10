# Chapter 041: Events, Listeners, and Application Decoupling

An event says that something happened. A listener decides what to do in response. This separates the main operation from follow-up work such as sending a notification, writing an audit entry, or updating a search index.

## 1. Create an event and listener

Generate classes:

~~~text
php artisan make:event BookPublished
php artisan make:listener SendBookPublishedNotification --event=BookPublished
~~~

An event can carry the model:

~~~php
namespace App\Events;

use App\Models\Book;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class BookPublished
{
    use Dispatchable, SerializesModels;

    public function __construct(public Book $book)
    {
    }
}
~~~

A listener reacts:

~~~php
namespace App\Listeners;

use App\Events\BookPublished;
use App\Notifications\BookIsPublished;

class SendBookPublishedNotification
{
    public function handle(BookPublished $event): void
    {
        $event->book->author?->notify(new BookIsPublished($event->book));
    }
}
~~~

The event and listener may be discovered automatically in modern Laravel application structures. If they are not, register their mapping in the application's event service provider or the mechanism used by the installed version.

## 2. Dispatch an event

After the book is saved and the state transition is confirmed, dispatch the event:

~~~php
use App\Events\BookPublished;

event(new BookPublished($book));
~~~

Dispatch events only when the domain action actually occurs. An update that saves the same published status repeatedly should not necessarily trigger another announcement. Compare old and new values or centralize the transition in an application service.

## 3. Queue a listener

A listener that sends email or calls an external service can implement ShouldQueue. Then it runs through the queue worker instead of blocking the request.

Make sure queued listeners are dispatched after the transaction commits when they depend on committed data. Retry behavior and duplicate delivery still matter. Use idempotent operations and monitor failed listener jobs.

## 4. Events versus direct calls

A direct service call is often simpler when one operation has one required follow-up. Events become useful when multiple independent listeners may react or when the event is meaningful in the domain. Do not create an event for every internal method call; too many hidden side effects make code difficult to trace.

Use events for application behavior, not as a replacement for clear transaction boundaries. If a listener must run successfully before the main action is considered complete, a queued event may not provide the required guarantee.

## 5. Test event behavior

Laravel provides event fakes to assert dispatch without running listeners:

~~~php
Event::fake();

$this->publishBook($book);

Event::assertDispatched(BookPublished::class);
~~~

You can also assert that an event with specific data was dispatched. In a separate test, exercise the listener directly or verify its resulting notification or job.

## Practice

1. Explain the difference between an event and a listener.
2. Dispatch a BookPublished event after a successful publish transition.
3. Which listener work is a good candidate for queueing?
4. Why could dispatching after every update send duplicate notifications?
5. How can a test assert event dispatch without invoking listeners?

### Answers

1. The event represents what happened; the listener performs a response to it.
2. Dispatch only when the book's state changes to published.
3. Email delivery, slow API requests, or other background work.
4. Re-saving an already-published book could repeat the side effect.
5. Use Event::fake(), trigger the operation, and assert the event was dispatched.

## Challenge: publish event with a queued listener

When a draft becomes published, dispatch an event after commit. Queue a listener that notifies the author, and write a test for the event.

### Sample answer

~~~php
if ($book->status !== 'published' && $validated['status'] === 'published') {
    DB::afterCommit(fn () => event(new BookPublished($book)));
}
~~~

A queued listener can implement ShouldQueue and send a notification in handle(). Verify the exact after-commit API in the installed Laravel version and avoid capturing stale model state; re-fetch the record in the listener if it needs the committed version.

~~~php
Event::fake();

$service->publish($book);

Event::assertDispatched(BookPublished::class);
~~~

Also test that editing an already-published book does not produce a second publication event.

## Key takeaways

- Events represent meaningful things that happened; listeners react to them.
- Dispatch after the actual business transition, not for every incidental save.
- Queue slow follow-up work and dispatch it after a database commit when required.
- Events can make side effects flexible but also harder to trace if overused.
- Use event fakes and test listeners separately.

## Further reading

- [Laravel events](https://laravel.com/docs/13.x/events)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
