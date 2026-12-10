# Chapter 035: Password Hashing, Encryption, and Application Security

Passwords and confidential data need different protections. Password hashing is one-way: the application verifies a candidate password without recovering the original. Encryption is reversible: the application can decrypt the protected value when it has the key.

## 1. Hash passwords with Laravel

Laravel's Hash facade uses a password hashing algorithm configured by the framework:

~~~php
use Illuminate\Support\Facades\Hash;

$hash = Hash::make($plainPassword);

if (Hash::check($candidatePassword, $hash)) {
    // The password matches.
}
~~~

Passwords should never be stored as plain text or encrypted for later retrieval. Use Laravel's authentication flows so password hashing, verification, and rehash behavior are handled consistently.

Do not create your own password hashing algorithm. A general hash such as SHA-256 is not designed to slow down password guessing.

## 2. Encrypt data that must be recovered

Some data has to be read again by the application, such as a private integration credential. Laravel provides encryption helpers:

~~~php
use Illuminate\Support\Facades\Crypt;

$encrypted = Crypt::encryptString($sensitiveValue);
$decrypted = Crypt::decryptString($encrypted);
~~~

Encryption protects the value only while the key remains secret. Keep APP_KEY out of source control, restrict access to deployment secrets, protect backups, and avoid logging decrypted values.

Encrypted data is not normally searchable with ordinary equality queries. If a feature requires lookup by a sensitive field, design a separate keyed digest or tokenization strategy with security review; do not store a plain copy merely for convenience.

## 3. Key management and rotation

APP_KEY supports encryption and other framework features. Generate and manage it through Laravel's deployment process. Losing or changing the key may make existing encrypted data unreadable and invalidate encrypted cookies. Back up the key securely and plan key rotation before production use.

Never paste a production key into an issue, shell history, chat, or a public repository. If a key is exposed, treat it as compromised. Rotate it and assess encrypted data, sessions, and any affected credentials.

## 4. Avoid common application security mistakes

- Validate input on the server and escape output in templates.
- Use parameterized query builder methods rather than SQL concatenation.
- Enforce authorization on every private action.
- Keep dependencies updated and secrets out of repositories.
- Avoid returning stack traces or internal details in production.
- Limit database and deployment account privileges.
- Use HTTPS for credentials and private data.
- Review file uploads, redirects, and external URLs carefully.

Security is layered. Hashing a password does not make an entire application secure, and encryption does not compensate for weak authorization.

## Practice

1. Should a password be encrypted or hashed?
2. Use Laravel to hash a password and verify a candidate.
3. Encrypt and decrypt a value that must be recovered.
4. What can happen if APP_KEY is lost?
5. Name two controls that are separate from encryption.

### Answers

1. Hash it with a password hashing tool; it should not be recoverable.
2. Use Hash::make($password) and Hash::check($candidate, $hash).
3. Use Crypt::encryptString and Crypt::decryptString.
4. Existing encrypted values and encrypted cookies may become unreadable or invalid.
5. Authorization, input validation, output escaping, HTTPS, rate limits, and least privilege are examples.

## Challenge: protect an integration credential

Store a third-party API credential so the application can recover it when making requests, but never expose it in a view or log. Document how key rotation affects the data.

### Sample answer

~~~php
use Illuminate\Support\Facades\Crypt;

$integration->credential = Crypt::encryptString($validated['credential']);
$integration->save();

$credential = Crypt::decryptString($integration->credential);
$client->withToken($credential);
~~~

Do not serialize the credential into a public API response or log the decrypted value. Protect APP_KEY with the deployment secret manager. Before rotating the key, plan how existing encrypted records will be decrypted and re-encrypted with the new key; otherwise, old values may become unusable.

## Key takeaways

- Hash passwords; encrypt confidential values that must later be recovered.
- Use Laravel's Hash and Crypt facilities instead of custom cryptography.
- Protect APP_KEY because encrypted data depends on it.
- Do not log secrets or expose them through model serialization.
- Security requires multiple controls: validation, escaping, authorization, HTTPS, and least privilege.

## Further reading

- [Laravel hashing](https://laravel.com/docs/13.x/hashing)
- [Laravel encryption](https://laravel.com/docs/13.x/encryption)
- [Laravel security](https://laravel.com/docs/13.x/security)
