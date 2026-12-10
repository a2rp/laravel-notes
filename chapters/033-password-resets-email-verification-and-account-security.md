# Chapter 033: Password Resets, Email Verification, and Account Security

People forget passwords and may register with an address they do not control. Password reset and email verification flows solve these common problems without exposing account secrets. A Laravel starter kit supplies much of this behavior; inspect the generated routes and views for the installed framework version.

## 1. Password reset lifecycle

A typical reset process has four steps:

1. The visitor requests a reset link using an email address.
2. The application sends a time-limited link if a matching account is eligible.
3. The visitor opens the link and submits a new password.
4. The application validates the token and password, stores a secure hash, and invalidates the reset token.

Laravel's password broker and starter-kit routes implement the important token and notification behavior. Do not create your own predictable token or email a password to the user.

Avoid revealing whether an email address exists. A generic response can say that reset instructions will be sent if the account exists.

## 2. Reset password rules and storage

Require a strong, confirmed password using the framework's password rule configuration. The new password must be hashed before storage; framework-provided reset flows do this. Do not log reset tokens, password values, or full reset URLs.

Reset tokens should expire and be rate-limited. Ensure the production mail system is configured and test the full flow in a non-production environment. An application should not print a reset token into a public page or console log.

## 3. Require verified email addresses

Laravel supports email verification through its notification and middleware system. The User model can implement MustVerifyEmail:

~~~php
use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable implements MustVerifyEmail
{
    // User model properties and methods.
}
~~~

Protect a route with the verified middleware:

~~~php
Route::get('/billing', BillingController::class)
    ->middleware(['auth', 'verified'])
    ->name('billing');
~~~

The starter kit may already register verification routes and screens. Check before adding duplicates. If an email changes, verification status should be reconsidered so the new address is confirmed.

## 4. Account security beyond verification

Email verification helps confirm control of an address, but it does not prove the person's real-world identity. High-impact actions may require recent password confirmation or multi-factor authentication. Add rate limits to sign-in and recovery endpoints and monitor suspicious activity without logging secrets.

Keep account enumeration in mind: login and reset responses should not reveal private account existence unless there is a deliberate product decision and abuse controls.

## 5. Test recovery flows

Test successful and failed token cases, expired tokens, password confirmation errors, mail notifications, and verification redirects. Use notification fakes in automated tests so no real email is sent.

Never test account recovery against real customer addresses. Use a local mail viewer, test inbox, or a fake transport.

## Practice

1. Describe the four steps in a password-reset flow.
2. Why should the application not tell every visitor whether an email is registered?
3. Add verified middleware to a route that requires a confirmed email.
4. What should happen if a user changes their email address?
5. Name two tests for the reset flow.

### Answers

1. Request link, send expiring token, verify token and new password, then save a secure hash and invalidate the token.
2. That response can let attackers enumerate accounts.
3. Put both auth and verified middleware on the route.
4. Treat the new address as unverified until the owner confirms it.
5. Test a valid reset, invalid or expired token, password mismatch, and whether a notification was sent.

## Challenge: protect a sensitive account page

Require authentication and verified email for a billing page. Add a test that a verified user can reach it and an unverified user is redirected to verification.

### Sample answer

Route:

~~~php
Route::get('/billing', BillingController::class)
    ->middleware(['auth', 'verified'])
    ->name('billing');
~~~

Test outline:

~~~php
public function test_verified_user_can_view_billing(): void
{
    $user = User::factory()->create(['email_verified_at' => now()]);

    $this->actingAs($user)
        ->get(route('billing'))
        ->assertOk();
}

public function test_unverified_user_must_verify_email(): void
{
    $user = User::factory()->unverified()->create();

    $this->actingAs($user)
        ->get(route('billing'))
        ->assertRedirect(route('verification.notice'));
}
~~~

The route names may differ if a starter kit or application customizes them. Test the actual names and response behavior in your project.

## Key takeaways

- Use Laravel's password broker and maintained auth scaffolding for recovery.
- Reset tokens must be unpredictable, short-lived, and kept out of logs.
- Email verification protects routes with the verified middleware.
- Changing an email address should trigger verification of the new address.
- Test success, failure, expiration, rate limits, and notification behavior.

## Further reading

- [Laravel password reset](https://laravel.com/docs/13.x/passwords)
- [Laravel email verification](https://laravel.com/docs/13.x/verification)
- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
