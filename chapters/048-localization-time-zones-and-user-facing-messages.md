# Chapter 048: Localization, Time Zones, and User-Facing Messages

Localization organizes an application's language and regional formatting. Laravel provides translation helpers and language files so interface text can be translated without scattering strings throughout controllers and views.

## 1. Create translation files

Language files are stored in the application's language directory. Depending on the project setup, you may need to publish or create that directory. A PHP translation file can return an array:

~~~php
// lang/en/messages.php
return [
    'welcome' => 'Welcome to the reading list.',
    'books_count' => 'There are :count books.',
];
~~~

Use the translation helper:

~~~blade
<h1>{{ __('messages.welcome') }}</h1>
<p>{{ __('messages.books_count', ['count' => $books->count()]) }}</p>
~~~

Add a second locale file such as lang/es/messages.php with translated values. Translation keys should remain stable even as translated wording changes.

## 2. Select a locale

Set the locale for a request with the supported application mechanism:

~~~php
app()->setLocale($userLocale);
~~~

Validate or allowlist locale choices before setting them. Do not use an arbitrary locale string from a URL or request parameter without checking that the application supports it.

A middleware can select the authenticated user's preference. If no preference exists, use a safe application default. Do not persist a locale choice without validating it.

## 3. Pluralization and replacement values

Use trans_choice for plural-aware messages:

~~~php
$message = trans_choice('messages.books', $count, ['count' => $count]);
~~~

A language file can define plural forms according to Laravel's translation syntax. Ask translators to preserve replacement keys such as :count. Avoid concatenating translated fragments because word order varies between languages.

## 4. Dates, time zones, and storage

Store timestamps consistently, commonly in UTC, and convert them to the user's selected time zone for display. A date-time object can be converted before rendering:

~~~php
$localTime = $book->published_at?->timezone($user->timezone ?? 'UTC');
~~~

Validate timezone identifiers against PHP's supported list before storing a user preference. Daylight-saving changes mean a local clock time can be ambiguous or skipped. For scheduled business events, store the intended zone and time semantics, not only a formatted string.

Use locale-aware formatting where it improves clarity. Avoid formatting dates in a controller when the same value needs multiple formats.

## 5. Translate validation and notifications

Laravel validation messages can be translated through language files. Translate user-facing notification text and email templates as well. Use the authenticated user's preferred locale where supported, and keep logs and technical diagnostics separate from translated UI copy.

## Practice

1. Create a translation key for a welcome message.
2. Display it from Blade.
3. Restrict a locale setting to supported values.
4. Why should timestamps be stored consistently?
5. Why should a number be passed into a pluralization helper rather than concatenated into a sentence?

### Answers

1. Add a key such as welcome to a language file.
2. Call __('messages.welcome') in Blade.
3. Check the requested locale against a fixed list before calling setLocale.
4. Consistent storage makes cross-time-zone comparisons and ordering reliable.
5. Different languages have different plural rules and word order; translators need the complete message context.

## Challenge: show a publication date in the visitor's locale

Add English and another locale translation for the page title, allow users to choose only supported locales, store timestamps in UTC, and display a publication date in the user's validated timezone.

### Sample answer

~~~php
$supportedLocales = ['en', 'es'];

$locale = in_array($user->locale, $supportedLocales, true)
    ? $user->locale
    : 'en';

app()->setLocale($locale);

$timezone = in_array($user->timezone, timezone_identifiers_list(), true)
    ? $user->timezone
    : 'UTC';

$publishedAt = $book->published_at?->timezone($timezone);
~~~

Render the date with a localized format appropriate to the product. Do not accept arbitrary format strings or timezone identifiers from an untrusted request.

## Key takeaways

- Keep translated text in language files and use translation helpers.
- Validate locale preferences against supported choices.
- Pass complete messages to translation and pluralization systems.
- Store timestamps consistently and convert them for display.
- Treat time zones as validated user preferences and account for daylight-saving behavior.

## Further reading

- [Laravel localization](https://laravel.com/docs/13.x/localization)
- [PHP date and time zones](https://www.php.net/manual/en/timezones.php)
