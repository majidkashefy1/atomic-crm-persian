# Atomic CRM — Persian (فارسی)

A Persian-localized fork of [Atomic CRM](https://github.com/marmelab/atomic-crm) (Marmelab). It adds a full Persian (fa) interface, right-to-left (RTL) layout, and the Vazirmatn font to the original React + Supabase CRM.

## What this fork adds

- **Persian translation** — `src/components/atomic-crm/providers/commons/persianCrmMessages.ts` holds the Persian text for the app, in `fa-IR` style with zero-width joiners.
- **RTL layout** — `src/components/atomic-crm/root/useLocaleDirection.ts` sets `dir="rtl"` and `lang="fa"` on `<html>` when the locale is `fa`, and back to `ltr` for `en` and `fr`.
- **Vazirmatn font** — loaded for Persian through CSS.
- **Locale switch** — pick Persian or English from the locale menu in the top bar.

The rest of the app is the same as upstream. To update it, merge from `marmelab/atomic-crm`.

## Features (from upstream)

- 📇 **Organize contacts** — keep all your contacts in one place.
- ⏰ **Create tasks and reminders** — never miss a follow-up or deadline.
- 📝 **Take notes** — capture details and insights.
- ✉️ **Capture emails** — CC Atomic CRM to save messages as notes.
- 📊 **Manage deals** — track your sales pipeline on a Kanban board.
- 🔄 **Import and export data** — move contacts in and out easily.
- 🔐 **Control access** — log in with Google, Azure, Keycloak, or Auth0.
- 📜 **Track activity** — see all interactions in one log.
- 🔗 **Integrate via API** — connect other systems.
- 🛠️ **Customize** — add custom fields, change the theme, replace components.

## Installation

You need: Make, Node 22 LTS, and Docker (for Supabase).

```sh
git clone https://github.com/majidkashefy1/atomic-crm-persian.git
cd atomic-crm-persian

make install
make start
```

`make install` installs the frontend and backend dependencies, including a local Supabase instance. `make start` starts the Vite dev server, the local Supabase API, and Postgres.

Open [http://localhost:5173/](http://localhost:5173/). The app asks you to create the first user.

Debug services:

- Supabase dashboard: [http://localhost:54323/](http://localhost:54323/)
- REST API: [http://127.0.0.1:54321](http://127.0.0.1:54321)
- Attachments bucket: [http://localhost:54323/project/default/storage/buckets/attachments](http://localhost:54323/project/default/storage/buckets/attachments)
- Inbucket (test email): [http://localhost:54324/](http://localhost:54324/)

## Testing

```sh
make test       # unit tests
make test-e2e   # end-to-end tests
```

## Documentation

The upstream user and developer docs live in [`doc/`](./doc/) and at [marmelab.com/atomic-crm/doc](https://marmelab.com/atomic-crm/doc/).

## Credits and license

Original project: [marmelab/atomic-crm](https://github.com/marmelab/atomic-crm), MIT License, by [Marmelab](https://marmelab.com). Persian localization added by [Majid Kashefi](https://github.com/majidkashefy1).
