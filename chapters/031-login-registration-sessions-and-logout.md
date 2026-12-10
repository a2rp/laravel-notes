# Chapter 031: Login, Registration, Sessions, and Logout

A login flow verifies credentials and starts an authenticated session. Registration validates a new account, securely hashes its password, and signs the user in or asks them to verify their email. A logout flow ends the session and rotates its token.

For production projects, prefer Laravel's maintained starter kit for the installed framework version. The examples below teach the core ideas and are not a complete replacement for the framework's full authentication flows.

## 1. Validate credentials and sign in

A simplified login action can use Auth::attempt:

~~~php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Validation\ValidationException;

public function store(Request $request)
{
    $credentials = $request->validate([
        'email' => ['required', 'email'],
        'password' => ['required', 'string'],
    ]);

    if (! Auth::attempt($credentials, $request->boolean('remember'))) {
        throw ValidationException::withMessages([
            'email' => 'The provided credentials do not match our records.',
        ]);
    }

    $request->session()->regenerate();

    return redirect()->intended(route('dashboard'));
}
~~~

The credentials must use a password that Laravel can verify against its stored hash. The remember option should be offered only when the application is prepared to manage remember tokens safely.

Regenerating the session ID after login helps prevent session fixation. Use HTTPS and secure cookie settings in production.

## 2. Register a user safely

A minimal registration action should validate unique identity fields and confirm the password. Create the user through Laravel's hashing facilities:

~~~php
use App\Models\User;
use Illuminate\Support\Facades\Hash;

$validated = $request->validate([
    'name' => ['required', 'string', 'max:120'],
    'email' => ['required', 'email', 'max:255', 'unique:users,email'],
    'password' => ['required', 'string', 'min:12', 'confirmed'],
]);

$user = User::create([
    'name' => $validated['name'],
    'email' => $validated['email'],
    'password' => Hash::make($validated['password']),
]);
~~~

The confirmed rule expects a password_confirmation field. Laravel's password configuration can provide stronger policy rules. Consider email verification before granting sensitive account capabilities.

Do not store a submitted password directly, place it in a log, or return it in a response. Do not reveal whether an email address exists when that information should remain private.

## 3. Sign out and invalidate the session

A logout action should clear the authenticated identity, invalidate the session, and rotate the CSRF token:

~~~php
public function destroy(Request $request)
{
    Auth::logout();

    $request->session()->invalidate();
    $request->session()->regenerateToken();

    return redirect()->route('home');
}
~~~

A logout form should use POST and include CSRF protection:

~~~blade
<form method="POST" action="{{ route('logout') }}">
    @csrf
    <button type="submit">Log out</button>
</form>
~~~

Avoid logging out through a GET link because GET should not change application state.

## 4. Session basics

Laravel's session stores small pieces of per-user state between requests, such as a flash message:

~~~php
return redirect()
    ->route('dashboard')
    ->with('status', 'You are signed in.');
~~~

Read a flash message in Blade:

~~~blade
@if (session('status'))
    <p role="status">{{ session('status') }}</p>
@endif
~~~

Do not use a session as a substitute for durable business records. Session drivers and expiration settings are configured for the app; production may use a database or a shared cache for multi-server deployments.

## 5. Security details that a real flow needs

A production authentication system also needs rate limiting, secure password reset, email verification, account recovery, session cookie settings, and tests for edge cases. It should avoid account enumeration and protect against brute-force attacks. Use the supported starter kit whenever possible, then adapt its interface and policy to the application.

## Practice

1. Validate email and password before attempting authentication.
2. What should happen to the session after a successful login?
3. Hash a new user's password.
4. What three session actions should happen on logout?
5. Why should logout use POST rather than GET?

### Answers

1. Use request validation with email and string rules.
2. Regenerate the session ID to reduce session fixation risk.
3. Use Hash::make or the framework's standard user creation flow.
4. Call Auth::logout(), invalidate the session, and regenerate the CSRF token.
5. GET should not change state; logout is a state-changing action.

## Challenge: implement a minimal sign-in cycle

Implement a POST login action that validates and attempts credentials, regenerates the session on success, redirects to the intended destination, and returns a generic error on failure. Add a POST logout action that invalidates session state.

### Sample answer

~~~php
public function login(Request $request)
{
    $credentials = $request->validate([
        'email' => ['required', 'email'],
        'password' => ['required', 'string'],
    ]);

    if (! Auth::attempt($credentials)) {
        throw ValidationException::withMessages([
            'email' => 'The provided credentials do not match our records.',
        ]);
    }

    $request->session()->regenerate();

    return redirect()->intended(route('dashboard'));
}

public function logout(Request $request)
{
    Auth::logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();

    return redirect()->route('home');
}
~~~

This example omits rate limiting, password reset, email verification, and starter-kit conveniences. Use the official authentication scaffolding for a real public application.

## Key takeaways

- Validate credentials before attempting sign-in.
- Regenerate the session after authentication.
- Hash passwords with framework tools and never store them as plain text.
- Logout should invalidate the session and rotate the CSRF token.
- Production authentication needs rate limiting, account recovery, verification, secure cookies, and thorough testing.

## Further reading

- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel sessions](https://laravel.com/docs/13.x/session)
- [Laravel hashing](https://laravel.com/docs/13.x/hashing)
