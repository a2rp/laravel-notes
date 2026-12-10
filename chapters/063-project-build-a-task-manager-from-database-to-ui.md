# Chapter 063: Project, Build a Task Manager from Database to UI

This project combines routing, validation, Eloquent, relationships, authorization, Blade, tests, and deployment. Build a task manager where signed-in users can create, view, complete, edit, and delete their own tasks.

## 1. Define the data model

Each task belongs to one user. A task needs a title, optional description, due date, and completion time. Generate the model and migration:

~~~text
php artisan make:model Task -m
~~~

Migration:

~~~php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('title', 160);
    $table->text('description')->nullable();
    $table->timestamp('due_at')->nullable();
    $table->timestamp('completed_at')->nullable();
    $table->timestamps();
});
~~~

Add a Task model with fillable fields and a belongsTo User relationship. Add a tasks hasMany relationship to User. Run migrations only against a confirmed safe database.

## 2. Create authenticated routes

Use resource routes inside auth middleware:

~~~php
Route::middleware('auth')->resource('tasks', TaskController::class)
    ->except(['show']);
~~~

The controller should scope queries to the signed-in user. Do not load a task by global ID and assume its owner is authorized.

## 3. Validate and persist tasks

Create a Form Request with rules for title, description, and due date. In the controller, create through the authenticated user's relationship so user_id cannot be spoofed:

~~~php
$task = $request->user()->tasks()->create($request->validated());
~~~

For updates and deletes, authorize the task and update only validated fields. A simple ownership policy can compare user_id with the current user's ID.

Mark a task complete with an explicit action or validated update. Do not trust a submitted user_id or completed_at to grant ownership.

## 4. Build the user interface

Create an index view that lists the current user's tasks, separates incomplete and completed records, and paginates results. Use escaped Blade output and a layout/component structure from earlier chapters.

Forms should include CSRF tokens, method spoofing for updates/deletes, labels, old input, and field-level validation messages. Use a POST action to complete a task and redirect with a flash message.

## 5. Add tests

Test at least these behaviors:

- A guest is redirected from task pages.
- A signed-in user sees their own tasks.
- One user cannot update or delete another user's task.
- Invalid titles produce validation errors.
- Creating a task stores it for the signed-in user.
- Completing a task sets completed_at.
- Pagination and empty states render correctly.

Use factories and RefreshDatabase. Never connect the test suite to production data.

## 6. Improve the project

Add search by title, filters for due dates, and sorting by due date. Validate query parameters and allowlist sort columns. Add a database index if measurement shows it helps. Queue reminder emails rather than sending them synchronously in a page request.

## Practice

1. Add a tasks table with a user foreign key.
2. Create tasks through the authenticated user's relationship.
3. Implement ownership authorization.
4. Name three tests for access control and validation.
5. Why should task lists be paginated?

### Answers

1. Create a migration with foreignId('user_id')->constrained() and the task fields.
2. Use request user tasks relationship create with validated data.
3. Use a policy or user-scoped query that ensures the current user owns the task.
4. Guest denied, owner allowed, other user denied, and invalid title rejected.
5. Pagination limits memory and database work and keeps the interface manageable.

## Challenge: deliver a complete task workflow

Implement list, create, edit, complete, and delete actions. A user can only access their own tasks. Include beginner-friendly validation messages, tests for another user's record, and a README section explaining setup.

### Sample answer

A safe ownership query can begin with:

~~~php
$task = $request->user()
    ->tasks()
    ->whereKey($taskId)
    ->firstOrFail();
~~~

A policy is more reusable for route model binding:

~~~php
public function update(User $user, Task $task): bool
{
    return $task->user_id === $user->id;
}
~~~

Create via the relationship:

~~~php
$task = $request->user()->tasks()->create($request->validated());
~~~

Complete via an authorized POST action:

~~~php
$this->authorize('update', $task);
$task->update(['completed_at' => now()]);
~~~

Test that User A receives the application's chosen forbidden or not-found response when attempting to update User B's task. Also test validation and database state after each successful action.

## Key takeaways

- Model task ownership in the database with a foreign key.
- Create records through the current user's relationship.
- Enforce authorization on every read and mutation.
- Use accessible Blade forms, validation, flash messages, and pagination.
- Feature-test guest, owner, non-owner, invalid input, and successful workflows.

## Further reading

- [Laravel Eloquent relationships](https://laravel.com/docs/13.x/eloquent-relationships)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel testing](https://laravel.com/docs/13.x/testing)
