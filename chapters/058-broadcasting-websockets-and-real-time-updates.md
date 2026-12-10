# Chapter 058: Broadcasting, WebSockets, and Real-Time Updates

Most web requests follow a request-response cycle: the browser asks for a page and the server responds. Broadcasting lets the server publish an event so connected clients can update without repeatedly polling. WebSockets keep a two-way connection open between the client and a broadcasting server.

## 1. Decide whether real time is needed

Real-time updates are useful for chat, live dashboards, collaborative editing, and status changes that should appear quickly. If a page can refresh every few minutes, polling or a normal page refresh may be simpler.

Broadcasting adds a server or managed provider, frontend client configuration, channel authorization, and operational monitoring. Add it only when the product needs near-real-time behavior.

## 2. Configure a broadcaster

Laravel supports broadcasting integrations, including its Reverb server and compatible providers. Installation commands and configuration can vary by Laravel version. Follow the official broadcasting guide for the exact release, inspect generated changes, and configure credentials through deployment secrets.

The broadcaster backend and browser client both need to be configured. Never expose private server credentials in frontend JavaScript.

## 3. Broadcast an event

A broadcast event can implement ShouldBroadcast and name a channel:

~~~php
use App\Models\Book;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class BookStatusChanged implements ShouldBroadcast
{
    use Dispatchable, SerializesModels;

    public function __construct(public Book $book)
    {
    }

    public function broadcastOn(): array
    {
        return [
            new PrivateChannel('books.' . $this->book->id),
        ];
    }

    public function broadcastWith(): array
    {
        return [
            'id' => $this->book->id,
            'status' => $this->book->status,
        ];
    }
}
~~~

Expose only the data the client needs. The event may be queued, so configure a worker and decide how it should behave around database transactions.

## 4. Authorize private channels

A private channel requires an authorization callback. Define it in the channel routes file according to the application's broadcasting setup:

~~~php
Broadcast::channel('books.{book}', function (User $user, Book $book) {
    return $user->can('view', $book);
});
~~~

The authorization callback should check whether the user may see that particular book. Guessing a channel name must not grant access. Use a public channel only for data that is intentionally available to anyone.

## 5. Listen in the browser

A JavaScript client such as Laravel Echo subscribes to the authorized channel and reacts to the event. Configure the client using the supported starter kit and broadcaster setup:

~~~javascript
Echo.private('books.' + bookId)
    .listen('BookStatusChanged', (event) => {
        updateStatusBadge(event.status);
    });
~~~

Keep JavaScript output safe, handle reconnects, and ensure a page can still recover if the live connection drops. A later API request or refresh should remain the source of truth.

## Practice

1. Name a use case where broadcasting improves the product.
2. What is the difference between public and private channels?
3. Why should broadcastWith return only needed fields?
4. What should a private channel authorization callback check?
5. Why should the page still be usable when the WebSocket disconnects?

### Answers

1. Live chat, collaborative updates, or an operational dashboard are examples.
2. Public channels are intentionally open; private channels require authenticated authorization.
3. Minimizing fields reduces accidental data exposure and keeps payloads small.
4. It should confirm that the authenticated user may view the specific resource or channel.
5. Connections fail; the client should be able to recover current state through a normal request or refresh.

## Challenge: broadcast book status changes privately

Create a broadcast event for a status change, authorize the private channel using a policy, and update only a status badge in the client. Describe a fallback when the connection drops.

### Sample answer

Use a BookStatusChanged event implementing ShouldBroadcast, return a PrivateChannel tied to the book, and broadcast only its ID and new status. The channel callback should return the result of the user's view policy. The browser listens and updates the badge text using a safe DOM text operation. If the connection is lost, fetch the current book status from an authenticated endpoint or reload the page.

## Key takeaways

- Broadcasting pushes events to connected clients for real-time experiences.
- Use it only when near-real-time behavior is valuable enough to justify its infrastructure.
- Private channels need server-side authorization for each resource.
- Broadcast minimal data and keep credentials out of browser code.
- Provide a normal request or refresh path when WebSocket delivery fails.

## Further reading

- [Laravel broadcasting](https://laravel.com/docs/13.x/broadcasting)
- [Laravel Reverb](https://laravel.com/docs/13.x/reverb)
