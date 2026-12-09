# Al Safa Hotel Apartments

## Project Overview

Al Safa Hotel Apartments is a bilingual hotel-apartment website and Laravel-backed content-management application. The public website presents serviced apartments in Doha, their listed prices and amenities, and ways to contact the property. Visitors can filter apartment cards by booking plan and apartment type, then send inquiries through WhatsApp.

The site helps prospective guests compare available accommodation options and contact the property. The administrative area provides authenticated users with tools for maintaining site content and settings.

## Screenshots

The supplied screenshots are stored alongside this README in `documentation/`.

### English — light theme

![English home page in light theme](Screenshot%20From%202026-12-09%2004-56-06.webp)

![Apartment options in light theme](Screenshot%20From%202026-12-09%2004-56-32.webp)

![Property features and availability prompt in light theme](Screenshot%20From%202026-12-09%2004-56-38.webp)

### English — dark theme

![English home page in dark theme](Screenshot%20From%202026-12-09%2004-57-00.webp)

![Apartment options in dark theme](Screenshot%20From%202026-12-09%2004-57-03.webp)

### Arabic — dark theme

![Arabic home page in dark theme](Screenshot%20From%202026-12-09%2004-57-10.webp)

![Arabic apartment options in dark theme](Screenshot%20From%202026-12-09%2004-57-12.webp)

![Arabic property features and availability prompt in dark theme](Screenshot%20From%202026-12-09%2004-57-17.webp)

## Features

- Public landing page with property introduction, facilities, apartment cards, and contact prompts.
- Apartment catalog loaded from a local JSON file, with localized names, descriptions, features, images, and prices.
- Filters for monthly or daily rates and for apartment type; cards without a price for the selected plan are excluded.
- Apartment carousel with pagination, built with Swiper.
- Booking inquiry form that validates required contact and stay details in the browser, then opens a prefilled WhatsApp message. It does not create or store a booking in the application.
- Direct WhatsApp inquiry links and an external map link.
- English and Arabic interface translations, locale-aware routes, and right-to-left layout for Arabic.
- Light and dark display themes.
- User registration, login, email verification code flow, password reset code flow, and account profile/password updates.
- Admin-protected tools for editing site metadata, pages, social links, and translation strings.
- User account session listing and an action to remove other active sessions.

## Technologies Used

### Frontend

- Blade-rendered HTML templates, CSS, and JavaScript.
- Static public assets in `public/frontend/`, including the main stylesheet, scripts, fonts, and property images.
- Apartment data in `public/data/apartments.json`.

### Backend

- PHP 8.2 or newer.
- Laravel 12, including routing, middleware, Blade, validation, authentication, mail, filesystem, and Eloquent ORM.
- Laravel session-based authentication; the admin middleware permits users whose role value is `1`.

### Database

- SQLite is the configured default connection. Laravel configuration also includes MySQL, MariaDB, PostgreSQL, and SQL Server connections.
- Database schema is managed by Laravel migrations.

### Frameworks & Libraries

- Bootstrap 5.3.3 and Bootstrap Icons 1.11.3, loaded from jsDelivr.
- Swiper 11, loaded from jsDelivr, for the apartment carousel.
- jQuery 3.6.0, loaded from code.jquery.com.
- TinyMCE, included in the repository under `public/frontend/js/tinymce/` for the page editor.
- Jenssegers Agent for presenting session user-agent information.
- Vite 6 and the Laravel Vite plugin, with Tailwind CSS 4 configured in the frontend build files. The shared public layout currently references the static `public/frontend` assets and CDN dependencies rather than a Vite entry point.

### Tools & APIs

- Composer for PHP dependencies and npm for the configured frontend build dependencies.
- WhatsApp click-to-chat links for apartment and general inquiries. Inquiry details are passed to WhatsApp; no booking API or payment integration is present.
- External Google Maps, Instagram, Facebook, and TikTok links are included in the interface.
- One authenticated JSON endpoint is present for translation-editor data; see [API Documentation](#api-documentation).

## Project Structure

```text
app/
  Helpers/                 Locale helper functions
  Http/Controllers/        Public, account, authentication, and admin request handlers
  Http/Middleware/         Locale selection and admin access checks
  Mail/                    Account verification email
  Models/                  User, page, site settings, and social-link models
  Providers/                Application and view setup
bootstrap/                  Laravel application initialization
config/                      Laravel service configuration
database/
  migrations/               Application and framework table definitions
  seeders/                  Initial development data seeder
lang/
  ar/ and en/               Arabic and English translation strings
public/
  data/apartments.json      Public apartment catalog data
  frontend/                 Browser JavaScript, CSS, fonts, images, and TinyMCE
  storage/                  Public storage link target
resources/views/             Blade templates for the site, authentication, and admin
routes/
  web.php                   Route registration entry point
  web/                      Public, account, authentication, and admin route groups
storage/                     Application logs, cache, sessions, and uploaded files
tests/                       PHPUnit test suites
documentation/               This README and supplied screenshots
composer.json                PHP requirements and Artisan/Composer scripts
package.json                 npm scripts and Vite/Tailwind dependencies
vite.config.js               Vite and Laravel frontend build configuration
```

## Application Architecture

The application is a Laravel monolith. Requests are registered in `routes/web.php`, which includes separate route files for public pages, authentication, signed-in accounts, and admin functions. The `LanguageMiddleware` applies the selected locale; the `admin` middleware restricts admin routes to authenticated users with the admin role.

Controllers validate requests and coordinate Eloquent models, Laravel authentication, mail, filesystem, and translation files. They return Blade views or redirects. The shared Blade layout provides navigation, metadata, theme controls, and common scripts. Site metadata is made available to views by a view composer in the application service provider.

The public apartment section is client-rendered from `public/data/apartments.json`: JavaScript fetches the JSON, applies the selected plan and type filters, and constructs the carousel. WhatsApp actions open external click-to-chat URLs; the booking form is not submitted to a server endpoint.

## How It Works

1. A visitor opens the localized home route. Laravel renders the landing page using the current locale and site settings.
2. The browser loads apartment data from the public JSON file and displays units with prices matching the selected booking plan. Visitors can also filter the cards by apartment type.
3. Selecting an apartment inquiry action either opens WhatsApp with apartment details or opens a browser-side booking form. Submitting that form composes a WhatsApp message containing the selected apartment and guest-provided details.
4. Visitors can switch between English and Arabic and toggle the light/dark theme.
5. Account and admin functions use Laravel's session authentication. Registration and email verification depend on the configured mail transport.

The application does not check live inventory, calculate availability, accept payments, or persist the public inquiry form as a reservation.

## Installation & Setup

### Prerequisites

- PHP 8.2 or later with the extensions required by Laravel and the selected database driver.
- Composer.
- Node.js and npm for the configured Vite build tooling.
- SQLite for the default database setup, or another database supported by `config/database.php`.

### Local setup

From the project root:

```bash
composer install
cp .env.example .env
php artisan key:generate
```

For the default SQLite connection, create the database file if it does not already exist:

```bash
touch database/database.sqlite
```

Confirm that the `.env` database settings use SQLite and point to `database/database.sqlite`, or configure the variables for another supported database. Then run the migrations:

```bash
php artisan migrate
```

The `DatabaseSeeder` creates initial site settings and an administrator account using credentials embedded in the seeder. Review and replace that account's credentials before running `php artisan db:seed`; do not use the seeded credentials in a public or production environment.

For user registration and verification email, configure a working mail transport in `.env`. Uploaded logos, favicons, and avatars use Laravel's public storage disk. The application service provider attempts to create the storage link automatically; it can also be created with:

```bash
php artisan storage:link
```

Install npm dependencies and build the configured frontend bundle if needed:

```bash
npm install
npm run build
```

The main public layout currently loads its static frontend files from `public/frontend/` and third-party UI libraries from CDNs; the Vite build is configured separately.

To serve the application locally:

```bash
php artisan serve
```

The project also defines `composer run dev`, which starts the Laravel server, queue listener, log viewer, and Vite development server concurrently.

Run the configured test suite with:

```bash
php artisan test
```

## Configuration

Configuration is read through Laravel's `.env` file. Important settings include:

- `APP_NAME`, `APP_ENV`, `APP_DEBUG`, and `APP_URL` for application identity and runtime behavior.
- `APP_KEY`, generated with `php artisan key:generate`.
- `APP_LOCALE` and `APP_FALLBACK_LOCALE`; the available locale directories currently include Arabic (`ar`) and English (`en`).
- `DB_CONNECTION` and the matching database variables such as `DB_DATABASE`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, and `DB_PASSWORD`.
- `SESSION_DRIVER` and related session settings. The configured default is database-backed sessions.
- `MAIL_MAILER` and, for SMTP, `MAIL_SCHEME`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, and `MAIL_PASSWORD`. `MAIL_FROM_ADDRESS` and `MAIL_FROM_NAME` configure the sender.

Never commit real environment values, passwords, or keys. Site titles, descriptions, logos, and related metadata are maintained through the site-settings model and stored in the database; these are distinct from framework environment variables.

## Main Features Explained

### Apartment browsing

The page's apartment cards are generated in the browser from `public/data/apartments.json`. Entries contain translated names, descriptions, feature lists, image paths, and prices by plan. The interface filters by monthly or daily plan and by apartment category, then displays matching cards in a Swiper carousel.

### Inquiry and booking request

Apartment-specific WhatsApp links include the selected unit, plan, price, description, and features. The request form checks required fields and that departure follows arrival, then opens WhatsApp with the guest's contact and stay details. This is a handoff to an external messaging service, not an in-app booking, availability check, or reservation record.

### Languages and display themes

Locale directories provide English and Arabic strings. Locale-aware GET routes accept an optional language suffix, and middleware also updates the active locale from session state. The Blade layout sets the document language and switches to right-to-left direction for Arabic. Theme state and theme controls are handled by the frontend scripts.

### Accounts and administration

Guest routes provide registration, login, email verification, and password reset flows. Verified authenticated users can manage account details and passwords, review active sessions, and remove other sessions. Admin routes add management screens for site metadata, custom pages, social icons, and translations. The translation editor supports searching and paginating translation entries.

## Database Design

The migrations define the following tables:

| Table | Purpose and notable columns |
| --- | --- |
| `users` | User identity and authentication: `name`, unique `email`, optional `phone` and `avatar`, `password`, integer `role`, `email_verified_at`, and verification-code fields. |
| `sessions` | Session records: primary key `id`, nullable indexed `user_id`, IP address, user agent, payload, and last activity. |
| `setting_sites` | Site metadata: JSON `title` and `description`, optional favicon and logo paths, keywords, sending-mail address, and custom head content. |
| `pages` | Custom content pages: JSON `name`, nullable JSON `content`, and `link` slug. |
| `social_icons` | Social link records: `link` and `icon`. |
| `cache`, `cache_locks` | Laravel database cache and lock storage. |
| `jobs`, `job_batches`, `failed_jobs` | Laravel queue jobs, batches, and failed-job records. |

Migrations are stored in `database/migrations/`. The `users` and `sessions` tables are created by the same migration. The `sessions.user_id` column is indexed but is not declared as a foreign key. No foreign-key relationships are defined between the application tables in the checked-in migrations. The apartment catalog is a static JSON asset rather than a database table.

## API Documentation

### `GET /api/admin/translation/items`

Returns paginated translation strings for the admin translation editor. This route is inside the `web`, `auth`, `verified`, and `admin` middleware group; a signed-in, email-verified admin session is required.

Optional query parameters:

| Parameter | Description |
| --- | --- |
| `translation_lang` | Locale to read. Values are normalized against the available locale directories. |
| `q` | Search text matched against each flattened translation label and value. |
| `page` | Page number; defaults to `1`. The endpoint returns up to 50 entries per page. |

The JSON response has this shape:

```json
{
  "items": [
    {
      "label": "section / key",
      "input_name": "translations[section][key]",
      "error_key": "translations.section.key",
      "value": "Translated text",
      "variables": [],
      "is_long": false
    }
  ],
  "has_more": false,
  "next_page": 2
}
```

The route is implemented by `TranslationController::items`. Other application routes primarily render pages or process form submissions and redirects; the public apartment catalog is served as a static JSON file, not through an application API.

## Future Improvements

These are suggestions, not implemented functionality:

- Add a server-side reservation and availability workflow if the site needs confirmed bookings rather than WhatsApp inquiries.
- Replace hard-coded seeded administrator credentials with a secure, configurable bootstrap process.
- Add automated coverage for account verification, admin authorization, localized routes, and apartment filtering.
- Add end-to-end testing across mobile viewports and supported browsers.
- Consider serving the frontend libraries locally or pinning and integrity-checking CDN assets for deployments that require controlled third-party dependencies.

## Author

No individual author attribution is specified in the project files inspected.

## Verification Notes

- The supplied screenshots document the public English and Arabic pages in light and dark themes. No admin, account, or authentication screenshots were supplied.
- The screenshots show desktop-width page views; responsive layout rules are present in the source, but mobile behavior was not verified from screenshots.
- No live database, mail transport, WhatsApp interaction, or production deployment was exercised while preparing this documentation.
