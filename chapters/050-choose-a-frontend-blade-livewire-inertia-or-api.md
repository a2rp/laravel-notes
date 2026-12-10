# Chapter 050: Choose a Frontend, Blade, Livewire, Inertia, or API

Laravel can serve server-rendered HTML, power interactive server-driven pages, or act as a backend for a separate frontend. Choose an approach based on the product's interactivity, team skills, deployment needs, and accessibility requirements.

## 1. Blade for server-rendered pages

Blade is a good default for content pages, dashboards, and forms where each request can return a complete HTML page. It keeps routing, authorization, validation, and rendering in one Laravel application. Use Vite for CSS and JavaScript where needed.

Advantages include a simple deployment model and direct access to Laravel's session and view features. For highly interactive screens, small JavaScript enhancements can be added without turning every page into a single-page application.

## 2. Livewire for server-driven interactivity

Livewire lets developers build interactive components primarily in PHP and Blade. A user action sends a request to the server, which returns an updated component view. It can work well for forms, search panels, and admin tools when the team wants to stay close to Laravel.

Because interactions involve server requests, pay attention to query performance, validation, loading states, authorization on every action, and network latency. Follow the current Livewire version's documentation and compatible starter kit guidance.

## 3. Inertia for a single-page feel

Inertia connects a Laravel backend to a frontend framework such as React or Vue without requiring a separately designed JSON API for every page. Laravel routes and controllers provide page data; frontend components render it.

This approach can be useful when the team wants a rich frontend framework and a single application deployment model. Keep authorization on the server and send only the props each page needs.

## 4. Separate frontend with a JSON API

A separate frontend application can communicate with Laravel through a JSON API. This is useful when multiple clients consume the backend, such as a web frontend and mobile app. It requires explicit API contracts, authentication, CORS and cookie/token configuration, versioning, and independent deployments.

A separate SPA is not automatically faster or better. It adds more moving parts and operational responsibilities. Build an API when there is a clear client or integration need.

## 5. A simple decision guide

- Choose Blade when pages are mostly server-rendered and simplicity matters.
- Consider Livewire when pages need server-driven interactions and the team prefers PHP/Blade.
- Consider Inertia when the team wants React or Vue with Laravel's routing and controller model.
- Choose a separate API and frontend when multiple clients or independent frontend deployment justify the extra architecture.

Start with a small vertical slice: one page, one form, one validation path, and one authorization rule. Measure the workflow before committing to a complex architecture.

## Practice

1. Pick an approach for a documentation site with mostly static content.
2. Pick an approach for a small internal search form managed by a Laravel team.
3. When is a separate API valuable?
4. Name two responsibilities that remain server-side regardless of frontend approach.
5. Why might adding a SPA be unnecessary complexity?

### Answers

1. Blade is a simple fit for mostly server-rendered content.
2. Blade with a small enhancement or Livewire can fit; choose based on the interaction and team preference.
3. When multiple clients or independently deployed frontends consume the same backend.
4. Authentication and authorization; input validation and persistence also remain server concerns.
5. It adds frontend build, routing, API, authentication, and deployment decisions without necessarily improving the product.

## Challenge: choose a stack for a book library

A team has two developers who know PHP and Blade, needs searchable pages and forms, and has no mobile app or external API clients. Recommend an initial approach and define a condition that would justify revisiting it.

### Sample answer

Start with Blade because the team can build pages and forms with Laravel's views, validation, sessions, and routing. If search later needs richer server-driven interaction, evaluate Livewire. Revisit a separate API if a mobile app, partner integration, or independently deployed frontend becomes a real requirement. Keep domain rules in services and policies so the presentation layer can change later.

## Key takeaways

- Blade is a straightforward server-rendered option.
- Livewire adds server-driven interactivity through components.
- Inertia connects Laravel routes to a modern frontend framework.
- A separate API is useful for multiple clients but adds deployment and security complexity.
- Choose from product needs and team skills, then validate the choice with a small feature.

## Further reading

- [Laravel Blade](https://laravel.com/docs/13.x/blade)
- [Laravel starter kits](https://laravel.com/docs/13.x/starter-kits)
- [Livewire documentation](https://livewire.laravel.com/docs)
