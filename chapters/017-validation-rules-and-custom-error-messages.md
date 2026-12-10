# Chapter 017: Validation Rules and Custom Error Messages

A form can send missing, malformed, or unexpectedly large values. Validation checks input on the server before the application uses it. Browser-side checks can improve the experience, but they do not replace server validation because a request can be sent without your page.

## 1. Validate in a controller

The quickest way to validate is the request validate method:

~~~php
use Illuminate\Http\Request;

public function store(Request $request)
{
    $validated = $request->validate([
        'title' => ['required', 'string', 'max:160'],
        'summary' => ['nullable', 'string', 'max:5000'],
        'published_at' => ['nullable', 'date'],
    ]);

    Book::create($validated);

    return redirect()
        ->route('books.index')
        ->with('status', 'Book added.');
}
~~~

Each key names an input field. Its value is a list of rules. Here, title must be present, text, and no longer than 160 characters. Summary may be absent or empty, but if supplied it must be text. The date is optional but must parse as a valid date when present.

Use only the validated result to write data. Avoid passing every request value directly to a model.

## 2. Common rules

Useful rules include:

- required: the field must be present and not empty.
- nullable: null is allowed; other rules apply when a value is present.
- string and integer: require a value of the expected type.
- email: require an email-like address.
- min and max: constrain length, numeric value, or collection size depending on the field.
- in: allow only listed values.
- boolean: accept recognized boolean values.
- date and before_or_equal: validate date values and relationships.
- unique and exists: check database values.

For example, a book status can be restricted:

~~~php
'status' => ['required', 'in:draft,published,archived'],
'pages' => ['nullable', 'integer', 'min:1', 'max:50000'],
~~~

For a create operation, a unique ISBN might be:

~~~php
'isbn' => ['required', 'string', 'max:20', 'unique:books,isbn'],
~~~

For update operations, the existing row should be excluded from the uniqueness check. Use Laravel's Rule::unique builder with ignore and pass a trusted model key, not an ID copied from an untrusted form field.

## 3. Show errors in Blade

When validation fails for a normal web request, Laravel redirects back and makes the errors available in the view. A field can display its own message:

~~~blade
<label for="title">Title</label>
<input
    id="title"
    name="title"
    value="{{ old('title') }}"
    aria-describedby="title-error"
>

@error('title')
    <p id="title-error" role="alert">{{ $message }}</p>
@enderror
~~~

Use old('title') to repopulate the value the visitor already entered. The error message is escaped when printed with Blade's normal output syntax. Keep the error next to its field and make it understandable.

A page-level summary can help visitors find problems:

~~~blade
@if ($errors->any())
    <div role="alert">
        <p>Please fix the following fields:</p>
        <ul>
            @foreach ($errors->all() as $message)
                <li>{{ $message }}</li>
            @endforeach
        </ul>
    </div>
@endif
~~~

## 4. Custom messages and attributes

You can pass a custom message map to validate:

~~~php
$validated = $request->validate(
    [
        'title' => ['required', 'string', 'max:160'],
    ],
    [
        'title.required' => 'Please enter a book title.',
        'title.max' => 'The title must be 160 characters or fewer.',
    ],
    [
        'title' => 'book title',
    ],
);
~~~

The third argument customizes the display name used in messages. For larger forms, validation can be moved into a Form Request; the next chapter covers that structure.

## 5. Conditional and database rules

Sometimes a field is required only when another field has a certain value. Laravel provides conditional rules such as required_if and Rule::requiredIf. Keep conditional logic understandable and test each branch.

Database rules are checks, not a replacement for database constraints. A unique check can pass and then race with another request. Add database unique indexes for important invariants as well as user-friendly validation.

Do not expose internal exceptions or raw SQL details when validation fails. Return clear field errors and log unexpected server errors separately.

## Practice

1. Require a title with a maximum length of 160.
2. Allow summary to be omitted but limit it to 5,000 characters.
3. Limit status to draft or published.
4. Show the title error beside its input and repopulate the old value.
5. Explain why client-side validation alone is not enough.

### Answers

1. Use ['required', 'string', 'max:160'] for title.
2. Use ['nullable', 'string', 'max:5000'] for summary.
3. Use ['required', 'in:draft,published'] for status.
4. Use value="{{ old('title') }}" and an @error('title') block.
5. Requests can be crafted manually or sent without loading the page, so the server must enforce every rule.

## Challenge: validate a book form

Validate title, summary, status, and page count. Use a custom error message for a missing title and show errors accessibly in Blade.

### Sample answer

Controller:

~~~php
$validated = $request->validate(
    [
        'title' => ['required', 'string', 'max:160'],
        'summary' => ['nullable', 'string', 'max:5000'],
        'status' => ['required', 'in:draft,published'],
        'pages' => ['nullable', 'integer', 'min:1'],
    ],
    [
        'title.required' => 'A book title is required.',
    ],
);
~~~

Blade fragment:

~~~blade
<label for="title">Title</label>
<input id="title" name="title" value="{{ old('title') }}" aria-describedby="title-error">
@error('title')
    <p id="title-error" role="alert">{{ $message }}</p>
@enderror
~~~

After validation, persist only the validated data. Add a database constraint for rules such as uniqueness that must hold even during concurrent requests.

## Key takeaways

- Validate all untrusted input on the server before using it.
- Use clear rules that match the field's purpose and expected type.
- Persist the validated data rather than the full request payload.
- Show escaped, field-specific errors and retain old input for a good form experience.
- Pair important validation rules with database constraints when needed.

## Further reading

- [Laravel validation](https://laravel.com/docs/13.x/validation)
- [Laravel database migrations](https://laravel.com/docs/13.x/migrations)
