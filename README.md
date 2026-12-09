# Sers Chborng — Content Management System

A full-stack web application for Sers Chborng, an educational mentoring initiative that helps students connect with experienced seniors and alumni. This repository contains the web-based content management system for the platform.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | PHP, Laravel |
| Frontend | Vue 3, Inertia.js, JavaScript |
| Styling and build | Tailwind CSS, Vite |
| Dependency management | Composer, npm |

## Repository structure

| Path | Purpose |
|---|---|
| `app/` | Application logic and backend classes |
| `routes/` | Application routes |
| `resources/` | Frontend source and views |
| `database/` | Database migrations and related files |
| `config/` | Application configuration |
| `public/` | Public web assets |
| `tests/` | Test suite |

## Local development

Install PHP, Composer, Node.js, npm, and a database compatible with the project's configuration. Check `composer.json` and `package.json` for version requirements.

```bash
git clone https://github.com/punrong/cms-website-serschborng.git
cd cms-website-serschborng
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Configure database and application settings in `.env`, then run:

```bash
php artisan migrate
php artisan serve
```

In a separate terminal:

```bash
npm run dev
```

Open the local URL printed by Artisan. For frontend production assets, use `npm run build`.

## Related project

[Sers Chborng mobile application](https://github.com/punrong/react-native-mobile-serschborng)

## Configuration and security

Keep environment files, database credentials, and service keys out of source control. This repository reflects an existing project implementation; verify dependencies and security settings before deploying publicly.
