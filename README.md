# Voltera Plus

Website for Voltera Plus, a Red Seal certified Electrical, general contracting and handy man company.

Server-rendered Node.js site using Express and EJS. Every page is real HTML for SEO.

Quote photos are stored as private MySQL attachments, not in the source tree or public assets. Admin users can view them from the quote details page. Uploads are limited to three JPG, PNG or WebP files at 2 MB each.

Service and product quote forms support Cloudflare Turnstile when `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` are set. Both are required to enable verification; product quote challenges use the `product-quote` action and are verified server-side before requests are saved. Without either key, the existing honeypot and rate limit remain active.

Product quote submissions send a request summary to `abe@volteraplus.ca` and a confirmation to the customer using the configured `MAIL_FROM` address. Set `MAIL_FROM` to a verified no-reply sender and configure `RESEND_API_KEY` for delivery. Initial setup seeds five sample electrical products and stores their image bytes in the MySQL media table; existing products with the same slugs are left unchanged.

## Appointments

Customers can request appointments at `/book-appointment`. Appointments are two hours, offered every day (including weekends) at 8:00 a.m., 10:00 a.m., noon, 2:00 p.m., and 4:00 p.m. local time. Pending and confirmed appointments reserve their time. Customers receive a private link to view, reschedule, or cancel without creating an account; rescheduling and cancellation close 24 hours before the appointment. Customer reschedule requests for confirmed appointments keep the current time reserved until an admin approves the change.

Manage appointments and unavailable date ranges in `/admin/appointments`. Blocking a range that contains any pending or confirmed booking is prevented; move or cancel those appointments first. Appointment email uses the existing Resend settings. Set `APPOINTMENT_TOKEN_SECRET` to a persistent 64-character hexadecimal key (generate one with the command in `.env.example`) so management-link tokens can be encrypted for future email notifications. Keep this secret in the hosting environment and do not rotate it while appointments are active.

Cloudflare Turnstile is reused for appointment submissions when both Turnstile keys are configured. Confirmation emails include a Google Calendar add link for customers. Admin Google Calendar synchronization is not enabled, so no Google Workspace API or paid scheduling provider is required.

## Run locally

```
npm install
npm run dev     # http://localhost:3000
```

The root URL redirects to `/book-appointment`; the marketing homepage is available at `/home`.
Requires Node 20+. Set `BASE_URL` (e.g. `https://www.volteraplus.ca`) in production for canonical URLs and the sitemap.

## Tests and pull requests

Run the unit and HTTP integration tests from `site/` with `npm test`. The tests use Node's built-in test runner and do not require database credentials. GitHub Actions runs them on pull requests targeting `main` or `master`.

Coverage includes public page and detail rendering, product filtering/pagination, cart and direct-quote flows, product quote validation and line-item snapshots, sitemap/robots/static assets, existing quote-form validation and rate limiting, and unit tests for product rich-text sanitizing, authentication/CSRF, appointment helpers, and Turnstile verification. HTTP tests use fixture data and mocked persistence/email instead of MySQL and external services; they do not yet cover migrations, real database transactions, admin route authorization/CRUD, or live email and Turnstile calls.

To prevent merging until they pass, an administrator must configure repository branch protection or a ruleset for each target branch (`main` and/or `master`) and require the **Test website / test** status check. The check appears after the workflow runs once. The workflow reports this check but cannot enable GitHub's repository-level merge rules by itself.

## Production database and migrations

Configure `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` in the Node.js application's environment. On startup, the application applies numbered SQL files from `migrations/` in order and records each completed migration in `schema_migrations`. This includes `008_products.sql`; no separate shell command is required, but the configured database user must be allowed to create and alter tables.

Initial content is seeded only when its corresponding table is empty. Existing database content is not overwritten during deployment. Back up the database before deploying schema changes, and keep the database credentials in the hosting environment rather than in source control.

## Structure

- `server.js`: routes, security headers, legacy `.html` redirects, sitemap and robots
- `src/store.js`: database-backed public content access
- `src/products.js`: public product catalogue and quote-request routes
- `src/setup.js`: startup migrations and initial content seeding
- `migrations/`: ordered MySQL/MariaDB schema migrations
- `src/data/*.json`: initial seed content
- `src/admin/`: admin authentication, CRUD routes, and content handling
- `views/`: EJS pages; `views/partials/`: header, footer, cards, forms
- `public/`: CSS, client JS, and images

Manage products and their categories at `/admin/products`, and review submissions at `/admin/product-quotes`. The marketing homepage at `/home` features the first three published products in catalog order above the blog section. Customers browse `/products`, search product titles, descriptions, details, categories, and tags, and filter/paginate the results at 12 products per page. Product cards let customers toggle products in the browser-local quote cart and choose quantities before submitting their contact details. Product photos use the database-backed media store; submitted requests and product snapshots are stored in MySQL. There is no purchase or payment flow. These features sit alongside the existing service, team, blog, review, and site settings administration.
