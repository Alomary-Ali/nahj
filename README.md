<!--
  NAHJ — Project README
  Keep this document aligned with the implementation on the default branch.
-->

<p align="center">
  <img src="public/images/nahj-horizontal.png" alt="NAHJ" width="360">
</p>

<h1 align="center">NAHJ</h1>

<p align="center">
  <strong>A global knowledge hub for learning, discovery, and meaningful progress.</strong>
</p>

<p align="center">
  <a href="README.ar.md">العربية</a>
  ·
  <a href="#product-overview">Product</a>
  ·
  <a href="#current-academy-capabilities">Capabilities</a>
  ·
  <a href="#technology">Technology</a>
  ·
  <a href="#getting-started">Get started</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.2+">
  <img src="https://img.shields.io/badge/Vue.js-3-4FC08D?logo=vuedotjs&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/Inertia.js-2-9553E9?logo=inertia&logoColor=white" alt="Inertia 2">
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/License-MIT-64748b" alt="MIT License">
</p>

---

## Product overview

**NAHJ (نهج)** is being shaped as a unified knowledge hub that helps people move from discovering useful opportunities and learning resources to building skills and making progress.

The product is organized around two complementary tracks:

- **Academy** — a structured learning experience with centrally managed courses, learning paths, assessments, progress, and certificates.
- **Discovery** — a discovery experience intended to surface relevant external resources and opportunities, then direct people to their original destinations. NAHJ is not intended to re-host or claim ownership of those external resources.

A unified search experience is intended to connect these tracks while keeping their underlying data and responsibilities distinct.

> **Implementation status:** The current codebase primarily implements the Academy learning experience. Discovery, federated search, and AI-assisted discovery are part of the product direction and must not be mistaken for shipped functionality in this repository snapshot.

## Current Academy capabilities

The repository currently contains implementation for the following learning workflows:

| Area | Current implementation |
| --- | --- |
| Learning catalog | Public course catalog, course details, categories, and specializations |
| Curriculum | Courses organized into ordered modules and lessons |
| Learning player | Lesson viewing, preview lessons, lesson progress, and learner notes |
| Learning resources | Lesson resources and subtitle records |
| Assessments | Quizzes, question types, submissions, scores, and pass results |
| Enrollment | Course enrollment and checkout flow |
| Learner area | Authenticated learner dashboard and enrolled-course progress |
| Learning community | Course discussions, replies, upvotes, and instructor-endorsed replies |
| Feedback | Course reviews and ratings |
| Certificates | Certificate records and a public verification page |
| Administration | Filament resources for managing core learning records |
| Localization | Locale-switching endpoint and localized application support |

The application also includes authentication, email verification flows, profile management, and role-aware access foundations.

## Product principles

- **One coherent experience:** learning and discovery should feel connected without collapsing their data models into one.
- **Trust over volume:** information should be useful, relevant, and maintainable.
- **Clear ownership:** Academy content is managed within NAHJ; Discovery points to the original external source.
- **Honest status:** documentation distinguishes implemented functionality from planned product capabilities.
- **Responsible AI:** AI-assisted features should support relevance, organization, and quality controls rather than replace product governance.

## Technology

The current repository is built with:

| Layer | Technology |
| --- | --- |
| Backend | PHP 8.2+ and Laravel 12 |
| Administration | Filament 5 |
| Frontend bridge | Inertia.js 2 |
| UI | Vue 3 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Build tooling | Vite 7 |
| Authorization | Spatie Laravel Permission |
| Authentication API foundation | Laravel Sanctum |
| Testing | PHPUnit 11 and Laravel's test runner |

Versions above describe the dependency constraints declared by the repository; they are not a claim that every dependency is pinned to that exact patch release.

## Getting started

### Requirements

- PHP 8.2 or later
- Composer
- Node.js and npm
- A database supported by the configured Laravel environment

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Alomary-Ali/nahj.git
   cd nahj
   ```

2. Install PHP dependencies:

   ```bash
   composer install
   ```

3. Create the local environment file and application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Configure the database connection and other required values in `.env`, then run migrations:

   ```bash
   php artisan migrate
   ```

5. Install frontend dependencies and compile assets:

   ```bash
   npm install
   npm run build
   ```

6. Start the application:

   ```bash
   php artisan serve
   ```

For local frontend development, run the Vite development server in a separate terminal:

```bash
npm run dev
```

The repository also defines Composer shortcuts:

- `composer run setup` — installs dependencies, creates the environment file when missing, generates the key, runs migrations, and builds frontend assets.
- `composer run dev` — starts the Laravel server, queue listener, log tail, and Vite together.
- `composer run test` — clears the configuration cache and runs the Laravel test suite.

Review the Composer scripts and your local environment before using the setup shortcut, especially when working with an existing database.

## Running tests

Run the automated test suite with:

```bash
php artisan test
```

Or use the Composer shortcut:

```bash
composer run test
```

These commands describe how to run the suite. They do not imply that tests have been executed or passed for the latest commit.

## Repository structure

A few important locations:

```text
app/
  Filament/       Administration resources
  Http/            Controllers and request handling
  Models/          Eloquent domain models
database/
  migrations/      Database schema
  seeders/         Development seed data
resources/
  js/Pages/        Inertia and Vue pages
  views/           Laravel application shell
routes/            Web and authentication routes
tests/             Feature and unit tests
public/images/     NAHJ brand assets
```

## Project direction

The next product stages include the Discovery track, unified search across Academy and Discovery, and AI-assisted workflows. These capabilities will be documented as available only when their implementation is present and verified in the repository.

## Contributing

Contributions should preserve the product boundaries and the distinction between implemented behavior and planned work.

1. Open an issue or discussion describing the proposed change.
2. Keep changes focused and explain their user-facing impact.
3. Add or update tests for behavior changes.
4. Update documentation when workflows, setup, or architecture change.
5. Submit a pull request with a concise summary and verification notes.

## Security

Please do not report security vulnerabilities in public issues. Use GitHub's private vulnerability reporting for this repository when available, or contact the repository owner privately.

## License

The project currently declares the MIT license in its Composer metadata. A repository-level license file should be kept in sync before treating the project as formally distributed under that license.
