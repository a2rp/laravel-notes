# Chapter 034: Cookies, Sessions, CSRF, and Secure Browser Flows

Browsers send cookies with later requests to the same site. Laravel uses cookies to support sessions, CSRF protection, and other web behavior. These mechanisms help applications remember state, but they must be configured and used carefully.

## 1. How a session works

A server-side session stores values across requests. The browser usually holds a session identifier in a cookie; the actual session data is held by the configured session driver. Drivers may store session data in files, a database, or a shared cache, depending on the project.

Use the session for temporary per-user state:

~~~php
$request->session()->put('preferred_view', 'grid');

$view = $request->session()->get('preferred_view', 'list');
~~~

Flash values last for a short request transition, such as a success message:

~~~php
return redirect()->route('books.index')->with('status', 'Book saved.');
~~~

Do not store large files or durable business records in the session. Keep session content small and do not put raw passwords, API secrets, or unnecessary sensitive information there.

## 2. Cookie security attributes

Production session cookies should use HTTPS and appropriate attributes:

- Secure limits transmission to HTTPS connections.
- HttpOnly prevents ordinary JavaScript from reading the cookie.
- SameSite reduces some cross-site request scenarios while allowing expected navigation flows.

Laravel exposes cookie and session settings through configuration and environment values. Review config/session.php and your deployment HTTPS configuration. Cookie choices can affect third-party sign-in, embedded pages, and cross-site workflows, so test the user journeys you actually support.

Never weaken cookie security to hide an application bug. Fix the origin, proxy, HTTPS, or cookie-domain configuration instead.

## 3. CSRF protection for browser forms

A malicious site may attempt to make a signed-in browser submit an unwanted request. Laravel's web middleware verifies CSRF tokens for state-changing form submissions. Include @csrf in forms, and do not make destructive changes through GET requests.

CSRF protection is distinct from authentication. A valid CSRF token does not mean the user is authorized to edit the target record. Check both the request's legitimacy and the user's permissions.

For a browser form:

~~~blade
<form method="POST" action="{{ route('books.store') }}">
    @csrf
    <!-- inputs -->
    <button type="submit">Save</button>
</form>
~~~

API requests may use different authentication and CSRF arrangements depending on how clients authenticate and whether cookies are automatically attached. Follow Laravel's API and Sanctum documentation for the specific architecture.

## 4. HTTPS, proxies, and domains

Use HTTPS for every production page that handles accounts or private information. Configure trusted proxies and hostnames correctly when the application runs behind a load balancer. Incorrect proxy configuration can cause Laravel to think a secure request is plain HTTP, resulting in unsafe redirects or cookie behavior.

Set a deliberate cookie domain only when required. A broad parent-domain cookie can expose it to more subdomains. Use the narrowest scope that supports the application.

## 5. Session lifecycle and deployment

Regenerate a session after login. Invalidate it during logout and rotate the CSRF token. In a multi-server deployment, choose a shared session store so a user's next request can be handled by another server. Set a reasonable expiration and clean up old session data.

When changing session settings, clear or rebuild configuration cache as required. Test login, logout, password reset, form submissions, and any external identity flow in the deployed environment.

## Practice

1. Where is session data stored in a typical server-side session setup?
2. Explain Secure and HttpOnly cookie attributes.
3. Why does a valid CSRF token not prove the user may update a book?
4. What should happen to the session at login and logout?
5. Why might a shared session store be needed for multiple application servers?

### Answers

1. On the server in the configured session driver; the browser generally holds a session identifier cookie.
2. Secure restricts sending to HTTPS; HttpOnly prevents normal client-side scripts from reading the cookie.
3. CSRF verifies request intent in a browser flow; a policy or authorization check still decides whether the user may update that model.
4. Regenerate the session identifier after login; logout the user, invalidate the session, and regenerate the CSRF token.
5. Any server should be able to load the user's session, even when requests are routed to different servers.

## Challenge: review a browser session flow

Audit a login, form submission, and logout flow. Check HTTPS, CSRF tokens, cookie attributes, session regeneration, logout invalidation, and authorization of the submitted record.

### Sample answer

- Serve the app over HTTPS in production and configure trusted proxy behavior.
- Use the framework's secure, HttpOnly session cookie settings and a deliberate SameSite policy.
- Include @csrf in every state-changing web form.
- Regenerate the session after successful login.
- Authorize the current user against the target model before update or deletion.
- Invalidate the session and rotate its CSRF token at logout.
- Test the complete flow using the production-like host and cookie domain.

## Key takeaways

- A browser cookie commonly identifies a server-side session.
- Secure, HttpOnly, and SameSite attributes help limit cookie exposure and cross-site use.
- CSRF protection, authentication, and authorization solve different problems.
- Use HTTPS and configure proxies, domains, and shared session storage deliberately.
- Regenerate sessions at login and invalidate them at logout.

## Further reading

- [Laravel sessions](https://laravel.com/docs/13.x/session)
- [Laravel CSRF protection](https://laravel.com/docs/13.x/csrf)
- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
