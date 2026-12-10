# Chapter 055: Contracts, Facades, and Application Services

Laravel Contracts are interfaces that define behavior. Facades provide a convenient static-looking way to call services resolved from the container. Application services can coordinate business operations that do not belong naturally in a controller or a single model.

## 1. Contracts describe behavior

An interface can define a payment gateway boundary:

~~~php
interface PaymentGateway
{
    public function charge(int $amountInCents, string $currency, string $paymentMethod): PaymentResult;
}
~~~

A provider-specific class implements the contract. Application code depends on PaymentGateway instead of a particular vendor SDK. This makes it easier to replace the provider and test the calling code.

## 2. Facades are container proxies

Laravel's facades expose services with a concise syntax:

~~~php
Cache::put('key', 'value', now()->addMinutes(5));
Log::info('A book was published');
Storage::disk('public')->put('file.txt', 'contents');
~~~

These calls look static, but Laravel resolves the underlying service from the container. Facades are convenient for framework services. Constructor injection can be clearer for important application dependencies or when the class should advertise what it needs.

A facade is not the same thing as a domain contract. It is a framework access pattern.

## 3. Build an application service

A service can coordinate an operation that spans multiple models and integrations:

~~~php
class PublishBook
{
    public function __construct(
        private PaymentGateway $payments,
    ) {
    }

    public function handle(Book $book, User $actor): void
    {
        Gate::authorize('publish', $book);

        DB::transaction(function () use ($book, $actor) {
            $book->update([
                'status' => 'published',
                'published_at' => now(),
            ]);

            event(new BookPublished($book, $actor));
        });
    }
}
~~~

This is only an example of orchestration. Do not put unrelated behavior in one service. Keep transaction boundaries and external side effects explicit. If the operation makes an external payment, consider idempotency and do not hold a database transaction open while waiting on the provider.

## 4. Choose the right abstraction

Use a model for behavior tightly connected to one entity. Use a service for a meaningful multi-step application operation. Use a contract when the caller should not depend on one implementation. Use a facade when the framework's concise access to a shared service improves readability.

Abstractions should make change safer or code easier to test. Avoid an empty service class that simply forwards one call without adding a boundary or rule.

## 5. Test through a fake implementation

Bind a fake contract in a test:

~~~php
$this->app->instance(PaymentGateway::class, new FakePaymentGateway());
~~~

Now the service can be exercised without contacting a real provider. Test success, rejection, and retry behavior. A real integration test can exist separately with strict credentials and sandbox accounts.

## Practice

1. Define a contract for a currency exchange service.
2. Give two examples of Laravel facades.
3. Explain the difference between a facade and a contract.
4. Name a responsibility for an application service.
5. Why should an external payment call not casually run inside a database transaction?

### Answers

1. Define methods such as convert(amount, from, to) without choosing a provider.
2. Cache, Log, Storage, DB, Mail, and Http are examples.
3. A contract is an interface; a facade is a static-looking proxy to a container-resolved service.
4. Coordinate a meaningful operation across models, policies, and events.
5. The remote call may be slow or succeed while the database rolls back, leaving inconsistent state.

## Challenge: build a notification delivery boundary

Define a NotificationSender contract, create a Laravel implementation, bind it in a provider, and inject it into an application service. Replace it with a fake in a test.

### Sample answer

~~~php
interface NotificationSender
{
    public function send(User $user, string $message): void;
}
~~~

~~~php
class LaravelNotificationSender implements NotificationSender
{
    public function send(User $user, string $message): void
    {
        $user->notify(new GenericNotice($message));
    }
}
~~~

~~~php
$this->app->bind(NotificationSender::class, LaravelNotificationSender::class);
~~~

A service can receive NotificationSender in its constructor. In a test, bind a fake implementation that records calls and assert the intended user and message. Do not create an abstraction unless the boundary supports testing, provider replacement, or meaningful orchestration.

## Key takeaways

- Contracts define behavior independently of implementation.
- Facades provide concise access to container-resolved services.
- Application services coordinate meaningful multi-step operations.
- Choose abstractions that clarify boundaries rather than adding ceremony.
- Fake external contracts in tests.

## Further reading

- [Laravel contracts](https://laravel.com/docs/13.x/contracts)
- [Laravel facades](https://laravel.com/docs/13.x/facades)
- [Laravel service container](https://laravel.com/docs/13.x/container)
