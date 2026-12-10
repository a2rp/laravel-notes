# Chapter 049: Frontend Assets with Vite, CSS, and JavaScript

Laravel uses Vite to build and serve frontend assets in the standard application setup. Vite provides fast local development and creates optimized files for production. The exact starter files depend on the Laravel starter kit and project configuration.

## 1. Understand the asset workflow

A typical Laravel project has a package.json file with scripts for development and production builds. Install JavaScript dependencies with the package manager selected by the project:

~~~text
npm install
~~~

Run the development server while working locally:

~~~text
npm run dev
~~~

Build assets for deployment:

~~~text
npm run build
~~~

Commit the package manifest and lockfile so the dependency graph is reproducible. Do not commit the generated dependency directory.

## 2. Load assets from Blade

The Vite directive loads the configured CSS and JavaScript entry points:

~~~blade
@vite(['resources/css/app.css', 'resources/js/app.js'])
~~~

Place this inside the layout's head or where the starter kit expects it. The Vite plugin configuration defines the inputs in vite.config.js. Keep the Blade inputs and Vite inputs aligned.

In development, Vite serves assets with hot reload. In production, it serves the built and hashed files from the generated build directory.

## 3. Add CSS and JavaScript

Add application styles in resources/css/app.css:

~~~css
.book-card {
    border: 1px solid #d1d5db;
    border-radius: 0.5rem;
    padding: 1rem;
}

.book-card__title {
    font-size: 1.25rem;
}
~~~

Add JavaScript in resources/js/app.js:

~~~javascript
document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('[data-dismiss]').forEach((button) => {
        button.addEventListener('click', () => {
            button.closest('[data-alert]')?.remove();
        });
    });
});
~~~

Keep progressive enhancement in mind: basic content should remain understandable if JavaScript fails. For interactive behavior, use accessible buttons, labels, keyboard support, and clear focus indicators.

## 4. Public files versus compiled assets

Files placed in public are served directly by the web server. Vite-managed source files are processed and versioned for production. Use asset() for a simple static public file and @vite for build inputs.

Do not put private uploads or secrets in public. A public directory is intended for files anyone can request.

## 5. Production build checks

Run the production build in CI or before deployment. A successful local development server does not guarantee that the optimized build succeeds. Review build warnings and ensure generated manifests are present in the deployment artifact.

Do not edit generated output manually; update the source files and rebuild. Keep dependency versions updated and review package scripts before executing them.

## Practice

1. Install frontend dependencies.
2. Run the Vite development server.
3. Include CSS and JavaScript entry files through Blade.
4. Build production assets.
5. Explain the difference between a source asset and a public static file.

### Answers

1. Run npm install from the project root.
2. Run npm run dev.
3. Add @vite with the configured input paths to the Blade layout.
4. Run npm run build.
5. Source assets are processed and bundled by Vite; public files are served as-is by the web server.

## Challenge: style a reusable book card

Add a CSS class for a book card, attach it in the Blade component, include the CSS and JavaScript entries through the application layout, and confirm both development and production builds work.

### Sample answer

Blade component:

~~~blade
<article class="book-card">
    <h2 class="book-card__title">{{ $book->title }}</h2>
    <p>{{ $book->summary }}</p>
</article>
~~~

CSS:

~~~css
.book-card {
    border: 1px solid #d1d5db;
    border-radius: 0.5rem;
    padding: 1rem;
}
~~~

Layout:

~~~blade
@vite(['resources/css/app.css', 'resources/js/app.js'])
~~~

Run npm run dev during development and npm run build before deployment. Check that the entry paths match vite.config.js and that no private data is placed in public assets.

## Key takeaways

- Vite serves assets during development and builds optimized assets for production.
- Keep package manifests and lockfiles in version control.
- Use @vite for processed assets and asset() for direct public files.
- Public files are public; never place private uploads or secrets there.
- Verify the production asset build before deployment.

## Further reading

- [Laravel Vite](https://laravel.com/docs/13.x/vite)
- [Vite guide](https://vite.dev/guide/)
