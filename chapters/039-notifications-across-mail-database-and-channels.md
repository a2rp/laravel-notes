# Chapter 039: Notifications Across Mail, Database, and Channels

A notification communicates an event to a person, such as a book being assigned for review. Laravel's notification system can send through mail, database, broadcast, and other channels. A notification class keeps the event message reusable across controllers and jobs.

## 1. Generate a notification

Create a notification class:

~~~text
php artisan make:notification BookAssigned
~~~

Choose its channels:

~~~php
public function via(object $notifiable): array
{
    return ['mail', 'database'];
}
~~~

A notifiable model such as User uses the Notifiable trait. Laravel's standard user model includes it in many application skeletons; confirm that it is present.

## 2. Send a mail notification

Define a mail representation:

~~~php
use Illuminate\Notifications\Messages\MailMessage;

public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->subject('A book was assigned to you')
        ->greeting('Hello ' . $notifiable->name)
        ->line('You have a new book to review.')
        ->action('Open your review queue', route('reviews.index'))
        ->line('Thank you for contributing.');
}
~~~

Send it to a user:

~~~php
$user->notify(new BookAssigned());
~~~

For queued delivery, make the notification implement ShouldQueue and configure a queue worker. Use the framework's after-commit behavior if the notification depends on data created inside a transaction.

## 3. Store database notifications

Generate and run the database notifications migration:

~~~text
php artisan make:notifications-table
php artisan migrate
~~~

The database representation returns simple data for the application's notification center:

~~~php
public function toDatabase(object $notifiable): array
{
    return [
        'message' => 'A book was assigned to you.',
        'url' => route('reviews.index'),
    ];
}
~~~

The exact generated migration command may vary by framework version. Follow the installed version's notification documentation and check the generated migration.

Read a user's notifications through the relationship:

~~~php
$unread = $user->unreadNotifications;
~~~

Mark one notification as read:

~~~php
$notification->markAsRead();
~~~

Only expose notification data to its owner. Avoid putting sensitive information in notifications that may appear on several devices or channels.

## 4. Choose channels thoughtfully

Mail is appropriate for messages that need to reach the user outside the application. Database notifications support an in-app inbox. Broadcast notifications can update a live interface, but they require broadcasting infrastructure and careful authorization.

A notification can select channels conditionally based on user preferences, the type of event, or urgency. Keep delivery preferences explicit and respect unsubscribe requirements.

## 5. Test without sending real messages

Use Notification::fake() in tests:

~~~php
Notification::fake();

$user->notify(new BookAssigned());

Notification::assertSentTo($user, BookAssigned::class);
~~~

For queued notifications, assert that they were queued as expected. Never send real customer notifications from automated tests.

## Practice

1. Generate a notification for book assignments.
2. Send it by mail and database channels.
3. Create the database notifications table.
4. Mark a notification as read.
5. Explain why notification records must be scoped to the authenticated user.

### Answers

1. Run php artisan make:notification BookAssigned.
2. Return ['mail', 'database'] from via() and implement the channel representations.
3. Generate the notification table migration using the installed version's Artisan command, then migrate.
4. Call markAsRead() on the notification model.
5. Otherwise a user might read another user's private activity.

## Challenge: create an in-app review notification

Notify an assigned reviewer by mail and in-app database channels, then show only that user's unread notifications in a page.

### Sample answer

~~~php
public function via(object $notifiable): array
{
    return ['mail', 'database'];
}

public function toDatabase(object $notifiable): array
{
    return [
        'message' => 'A new book is ready for review.',
        'url' => route('reviews.index'),
    ];
}
~~~

~~~php
$notifications = $request->user()
    ->unreadNotifications()
    ->latest()
    ->paginate(20);
~~~

The view should use the authenticated user's relationship, escape all text, authorize any destination action, and avoid exposing notification payloads from other users.

## Key takeaways

- Notifications encapsulate an event message and its delivery channels.
- Mail and database channels support email and in-app inboxes.
- Queue slow notifications and dispatch them after commit when needed.
- Scope notification reads to the authenticated owner.
- Use notification fakes to prevent real delivery during tests.

## Further reading

- [Laravel notifications](https://laravel.com/docs/13.x/notifications)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
