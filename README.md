# Users API

A small mock REST API for users, served by a Cloudflare Worker with a D1 database. It is the backend for the [User Management Dashboard](https://github.com/SaharMahmoudDev/AfaaqWare-Crud-Api).

## What it does

- Full CRUD for users (name, email, avatar, createdAt, password)
- Search with `q`, sorting with `_sort` and `_order`, pagination with `_page` and `_limit`
- Filtering by any field, for example `?email=...`
- Total count returned in the `X-Total-Count` response header
- CORS enabled so the dashboard can call it from the browser
- Capped at 300 users to keep the demo data small

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/users` | List users (supports the query parameters above) |
| GET | `/users/:id` | Get one user |
| POST | `/users` | Create a user |
| PUT / PATCH | `/users/:id` | Update a user |
| DELETE | `/users/:id` | Delete a user |

## Tech

Cloudflare Workers, Cloudflare D1, JavaScript.

## Related

- Frontend: https://github.com/SaharMahmoudDev/AfaaqWare-Crud-Api
- Live dashboard: https://user-management-dashboard.webcraft-labs.workers.dev/
