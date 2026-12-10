# Chapter 018: Form Requests, Old Input, and Validation UX

Controller validation is convenient for a small endpoint. As forms grow, validation rules and authorization checks can make controllers crowded. A Form Request moves those responsibilities into a dedicated class and gives the controller a clean, validated input object.

## 1. Generate a Form Request

Run:

~~~text
php artisan make:request StoreBookRequest
~~~

Laravel creates app/Http/Requests/StoreBookRequest.php. Define whether the request is allowed, then list its rules:

~~~php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreBookRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:160'],
            'summary' => ['nullable', 'string', 'max:5000'],
            'status' => ['required', 'in:draft,published'],
        ];
    }

    public function messages(): array
    {
        return [
            'title.required' => 'Please give this book a title.',
        ];
    }

    public function attributes(): array
    {
        return [
            'status' => 'publication status',
        ];
    }
}
~~~

The authorize method must express access control. Returning true means any visitor who reaches the route is authorized by this request class. That may be fine for a public create form, but it is not enough for a private edit. A later authorization chapter covers policies and gates.

## 2. Inject it into the controller

Replace the generic request parameter with the Form Request:

~~~php
use App\Http\Requests\StoreBookRequest;
use App\Models\Book;

public function store(StoreBookRequest $request)
{
    $book = Book::create($request->validated());

    return redirect()
        ->route('books.show', $book)
        ->with('status', 'Book created.');
}
~~~

Laravel resolves the request class and validates the input before the controller method runs. If validation fails, a browser form is redirected back with errors and old input. For JSON requests, Laravel typically responds with a validation error response.

Use validated() when persisting. The validated payload is the set of fields described by the rules; it avoids accidentally saving unrelated request fields.

## 3. Authorization inside a Form Request

A request can check a simple ownership condition:

~~~php
public function authorize(): bool
{
    $book = $this->route('book');

    return $this->user()?->can('update', $book) ?? false;
}
~~~

This assumes an update policy and a route parameter named book. A dedicated policy is usually clearer for repeated authorization logic. Never trust a submitted owner_id to decide whether the visitor may edit a record.

## 4. Improve the form experience

Show a page-level summary and a field-level message. Preserve previously entered values with old:

~~~blade
@if ($errors->any())
    <div role="alert" aria-labelledby="form-errors-heading">
        <h2 id="form-errors-heading">There are problems with your form</h2>
        <ul>
            @foreach ($errors->all() as $message)
                <li>{{ $message }}</li>
            @endforeach
        </ul>
    </div>
@endif

<label for="title">Title</label>
<input
    id="title"
    name="title"
    value="{{ old('title') }}"
    aria-invalid="{{ $errors->has('title') ? 'true' : 'false' }}"
    aria-describedby="title-error"
>
@error('title')
    <p id="title-error">{{ $message }}</p>
@enderror
~~~

For a select box, compare the old value to each option:

~~~blade
<select id="status" name="status">
    <option value="draft" @selected(old('status', 'draft') === 'draft')>Draft</option>
    <option value="published" @selected(old('status') === 'published')>Published</option>
</select>
~~~

Only repopulate values that are appropriate to show again. Password fields should normally not be repopulated.

## 5. Separate create and update rules

Create and update flows often need different rules. For example, a slug may need to be unique except for the current model. Create separate StoreBookRequest and UpdateBookRequest classes if their rules or authorization differ enough to read clearly.

A simple update unique rule can use Laravel's Rule builder:

~~~php
use Illuminate\Validation\Rule;

'slug' => [
    'required',
    'string',
    Rule::unique('books', 'slug')->ignore($this->route('book')),
],
~~~

The record to ignore must come from trusted route model binding, not from a request field supplied by the browser. Always review database-backed rules and add a unique database index as well.

## Practice

1. Generate a StoreBookRequest with title, summary, and status rules.
2. Use the Form Request in a controller action.
3. Return the validated data from the request and persist only that data.
4. Make the form preserve a title after validation fails.
5. Explain the purpose of authorize().

### Answers

1. Run php artisan make:request StoreBookRequest and implement rules().
2. Type-hint StoreBookRequest in the controller method parameter.
3. Use $request->validated() rather than $request->all().
4. Set the input value to old('title').
5. authorize() decides whether this visitor may make this request. A false result blocks the action before the controller runs.

## Challenge: create and update request classes

Create a store request for a new book and an update request that makes the slug unique while ignoring the current book. Make update authorization delegate to a policy.

### Sample answer

~~~php
// StoreBookRequest rules:
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:160'],
        'slug' => ['required', 'string', 'max:180', 'unique:books,slug'],
    ];
}
~~~

~~~php
// UpdateBookRequest rules:
use Illuminate\Validation\Rule;

public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:160'],
        'slug' => [
            'required',
            'string',
            'max:180',
            Rule::unique('books', 'slug')->ignore($this->route('book')),
        ],
    ];
}

public function authorize(): bool
{
    return $this->user()?->can('update', $this->route('book')) ?? false;
}
~~~

The exact route key and policy name must match your application. Keep a database unique index on the slug column to enforce uniqueness even if two requests race.

## Key takeaways

- Form Requests organize validation, custom messages, attributes, and authorization.
- Laravel validates an injected Form Request before entering the controller action.
- Use validated() instead of saving every submitted field.
- Use old input to help people correct forms, but avoid repopulating sensitive fields.
- Authorization should rely on the current user and trusted route-bound models.

## Further reading

- [Laravel form request validation](https://laravel.com/docs/13.x/validation#form-request-validation)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
