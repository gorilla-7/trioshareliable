# Running and publishing

This is a static HTML redirect page. `index.html` redirects visitors to
`https://www.google.com`, preserving the URL fragment (the text after `#`).
No dependencies, secrets, or external service configuration are required.

## Preview

Use the **Start application** workflow. It copies `index.html` into `dist/`
and serves that directory with Python's development HTTP server on port 5000.
The browser immediately leaves the page for Google; there is no local UI.

## Publishing

Publish as a **Static** deployment. The build command copies only `index.html`
into `dist/`, which is the public directory. This avoids exposing repository
files. Python is used only for preview, not in production.

The user must click **Publish** to make the site live.
