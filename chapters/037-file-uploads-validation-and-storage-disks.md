# Chapter 037: File Uploads, Validation, and Storage Disks

File uploads bring untrusted content into an application. A safe upload flow validates what is received, stores it in the right location, limits size, and checks authorization before a user can retrieve it.

## 1. Build a multipart form

An HTML form must use multipart encoding to send a file:

~~~blade
<form method="POST" action="{{ route('books.cover.store', $book) }}" enctype="multipart/form-data">
    @csrf

    <label for="cover">Cover image</label>
    <input id="cover" name="cover" type="file" accept="image/*">

    <button type="submit">Upload cover</button>
</form>
~~~

The browser's accept attribute is a convenience only. A client can ignore it, so the server must validate the file.

## 2. Validate the upload

A Form Request or controller can apply file rules:

~~~php
$validated = $request->validate([
    'cover' => ['required', 'image', 'mimes:jpg,jpeg,png,webp', 'max:5120'],
]);
~~~

The max value for files is expressed in kilobytes. The image rule checks that Laravel can identify an image; the mimes list restricts acceptable formats. Choose supported formats and size limits based on product needs. Consider image dimension limits for large files.

Do not trust a filename or extension supplied by the browser. Avoid allowing executable formats. If a file is sensitive, do not store it in a publicly served directory.

## 3. Store on a configured disk

Use Laravel's filesystem abstraction:

~~~php
$path = $request->file('cover')->store(
    'book-covers',
    'public',
);
~~~

This returns a generated path and stores the upload on the selected disk. The exact local or cloud destination comes from config/filesystems.php. Keep the generated path in the database rather than a client-provided path.

For the public disk, create the public storage link when your application is configured for it:

~~~text
php artisan storage:link
~~~

Then an asset helper can generate a URL for a public file. For private documents, choose a private disk and serve them through an authorized controller or a temporary signed URL supported by the storage provider.

## 4. Replace and delete files carefully

When replacing a file, store the new upload successfully before deleting the old one. If storage fails, keep the old file path so the record does not point to a missing file. Delete a file through the Storage facade using the trusted path stored by your application.

Authorize the operation before changing either the model or file. Do not allow a request to supply an arbitrary filesystem path.

## 5. Serve files safely

A private download route should authenticate the visitor, authorize access to the record, and then return the file from the configured disk. Do not rely on a hidden URL for privacy. If public files can contain user-generated content, consider serving them from a separate domain with restrictive content handling.

Back up uploaded files as well as the database if the application needs them. A database backup without the corresponding storage objects may not be a complete recovery plan.

## Practice

1. Set the form encoding required for file uploads.
2. Validate an image with a 5 MB maximum and only JPG or PNG formats.
3. Store the file on the public disk and save the returned path.
4. Explain why accept="image/*" is not server-side validation.
5. How should private documents be delivered?

### Answers

1. Use enctype="multipart/form-data".
2. Use image, mimes:jpg,jpeg,png, and max:5120 rules.
3. Call store with a directory and the public disk; save the returned path.
4. A client can modify or bypass browser controls, so the server must validate the upload.
5. Store it privately and serve it only after authorization, or use a short-lived signed URL where appropriate.

## Challenge: replace a book cover safely

Validate and store a new cover, update the model with the generated path, then remove the previous file only after the new upload succeeds. Explain what additional policy check is required.

### Sample answer

~~~php
public function store(Request $request, Book $book)
{
    $this->authorize('update', $book);

    $validated = $request->validate([
        'cover' => ['required', 'image', 'mimes:jpg,jpeg,png,webp', 'max:5120'],
    ]);

    $oldPath = $book->cover_path;
    $newPath = $request->file('cover')->store('book-covers', 'public');

    $book->update(['cover_path' => $newPath]);

    if ($oldPath) {
        Storage::disk('public')->delete($oldPath);
    }

    return redirect()->route('books.show', $book);
}
~~~

For storage/database consistency, handle failures deliberately: the file store and database are not one transaction. Consider cleanup if the database update fails, and ensure the user may update this particular book.

## Key takeaways

- Use multipart form encoding for browser uploads.
- Validate file type, format, and size on the server.
- Store generated paths on a configured disk; do not trust original filenames.
- Keep private files private and authorize each download.
- Plan how file storage and database updates recover from partial failures.

## Further reading

- [Laravel file storage](https://laravel.com/docs/13.x/filesystem)
- [Laravel validation](https://laravel.com/docs/13.x/validation)
