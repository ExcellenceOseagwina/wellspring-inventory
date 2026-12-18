# Wellspring University Inventory Management System

A web application for managing university equipment across departments. Staff can sign up and sign in, review inventory summaries, add and update equipment records, track item condition and acquisition dates, attach images or videos, and review recent inventory activity.

## Features

- Account registration, sign-in, and password recovery through Supabase Auth.
- Dashboard summaries and department-level inventory views.
- Create and remove departments.
- Add, edit, search, and remove equipment records.
- Track quantity, condition, acquisition date, comments, and media.
- Browse equipment media and recent inventory activity.
- Generate inventory reports from the dashboard.
- Responsive pages built with plain HTML, CSS, and JavaScript.

## Technology

- **Frontend:** HTML, CSS, browser JavaScript
- **Backend:** Node.js, Express 5
- **Data and authentication:** Supabase (Postgres, Auth, and Storage)
- **Deployment configuration:** Vercel (`vercel.json`)

## Project structure

```text
.
├── api/                    # Vercel serverless API entry point
├── backend/
│   ├── config/              # Supabase client setup
│   ├── controllers/         # Authentication and inventory handlers
│   ├── data/                # Local JSON fallback data
│   ├── middleware/          # Authentication middleware
│   ├── routes/              # Express API routes
│   ├── sql/                 # Supabase schema update scripts
│   ├── utils/               # Upload configuration
│   ├── app.js               # Express app and static frontend hosting
│   ├── server.js            # Local development server
│   └── .env.example         # Backend environment variable template
├── frontend/
│   ├── assets/              # Images, logo, and web app icons
│   ├── css/                 # Application styles
│   ├── js/                  # Frontend logic and API calls
│   ├── pages/               # Login, dashboard, department, and other pages
│   ├── about.html
│   └── home.html
├── package.json             # Root start command and dependencies
└── vercel.json              # Vercel build and route configuration
```

## Requirements

- Node.js 18 or later and npm.
- A Supabase project for authentication, database access, and media storage.

## Run locally

1. Install the root dependencies:

   ```bash
   npm install
   ```

2. Copy `backend/.env.example` to `backend/.env` and fill in your Supabase project settings:

   ```dotenv
   PORT=5000
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_ANON_KEY=your-supabase-anon-key
   SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
   ```

   The server requires `SUPABASE_URL` and at least one Supabase key. The anon key is used for user-scoped requests; the service role key enables server-side administrative access where configured. Keep the service role key secret: never put it in frontend code or commit your `.env` file.

3. Configure the Supabase database and storage as described below.

4. Start the app from the repository root:

   ```bash
   npm start
   ```

   Or use the backend's development command, which restarts Node when files change:

   ```bash
   npm --prefix backend run dev
   ```

5. Open [http://localhost:5000](http://localhost:5000). The API health endpoint is [http://localhost:5000/api/health](http://localhost:5000/api/health).

The Express app serves the `frontend/` directory and its home page at `/`. For local use, access the site through this server rather than opening the HTML files directly.

## Supabase setup

The application expects a Supabase `inventory_items` table with fields used by the app: `id`, `department`, `name`, `quantity`, `condition`, `acquisition_date`, `comments`, `image_url`, `video_url`, `created_by`, and `created_at`. Authentication uses Supabase Auth. Inventory API routes require a valid Supabase bearer token.

Run these scripts in the Supabase SQL Editor when setting up or updating the database:

| Script | Purpose |
| --- | --- |
| [`backend/sql/add-departments.sql`](backend/sql/add-departments.sql) | Creates department storage and removes the fixed department constraint on inventory items. |
| [`backend/sql/add-acquisition-date.sql`](backend/sql/add-acquisition-date.sql) | Adds the acquisition date field. |
| [`backend/sql/allow-missing-condition.sql`](backend/sql/allow-missing-condition.sql) | Allows `missing` as an equipment condition. |
| [`backend/sql/add-inventory-activity.sql`](backend/sql/add-inventory-activity.sql) | Creates the activity log table. |

The app uploads media to a **public Supabase Storage bucket named `inventory`** and serves uploaded objects using their public URLs. Create the bucket and configure storage policies appropriate to your deployment. The service role key, if used, belongs only in the backend environment.

In local development, department and item data can fall back to JSON files under `backend/data/` in some database fallback cases. This local fallback is disabled on Vercel; use Supabase storage/database for deployed persistence.

## Pages

- `/` or `/home.html` — home page
- `/about.html` — about page
- `/pages/signup.html` — account registration
- `/pages/login.html` — sign-in
- `/pages/forgot-password.html` — request a password reset
- `/pages/reset-password.html` — set a new password
- `/pages/dashboard.html` — dashboard, departments, and reports
- `/pages/departments/department.html?dept=<slug>` — department equipment
- `/pages/all-media.html` — inventory media gallery
- `/pages/recent-activity.html` — recent inventory changes

## API overview

All endpoints are under `/api`. Inventory endpoints require an `Authorization: Bearer <access_token>` header. Authentication endpoints are public.

| Method | Path | Purpose | Auth |
| --- | --- | --- | --- |
| `GET` | `/api` | API information | No |
| `GET` | `/api/health` | Health check | No |
| `POST` | `/api/auth/signup` | Register an account | No |
| `POST` | `/api/auth/login` | Sign in | No |
| `POST` | `/api/auth/forgot-password` | Request a password reset email | No |
| `POST` | `/api/auth/reset-password` | Update password using reset tokens | No |
| `GET` | `/api/inventory` | Inventory API information | No |
| `GET` | `/api/inventory/dashboard` | Dashboard counts and department totals | Yes |
| `GET` | `/api/inventory/report` | Inventory report data | Yes |
| `GET` | `/api/inventory/activity` | Recent inventory activity | Yes |
| `GET` | `/api/inventory/media` | Equipment with media | Yes |
| `GET` | `/api/inventory/departments` | List departments | Yes |
| `POST` | `/api/inventory/departments` | Create a department | Yes |
| `DELETE` | `/api/inventory/departments/:slug` | Remove a department | Yes |
| `GET` | `/api/inventory/department/:dept` | List items for a department | Yes |
| `POST` | `/api/inventory/items` | Create an equipment item | Yes |
| `PUT` | `/api/inventory/items/:id` | Update an equipment item | Yes |
| `DELETE` | `/api/inventory/items/:id` | Delete an equipment item | Yes |
| `POST` | `/api/inventory/upload` | Upload a file (`multipart/form-data`, field `file`) | Yes |

## Deployment

The repository includes Vercel configuration for serving the frontend and routing `/api/*` requests through `api/index.js`. Add the required Supabase environment variables to the Vercel project settings and configure the Supabase schema, auth redirect URLs, and storage bucket for the deployed domain. Vercel's filesystem is not used for persistent fallback JSON data.

## Development notes

- Frontend API calls use the current origin when deployed and `http://localhost:5000` for local development.
- Password reset redirect URLs must be allowed in the Supabase Auth URL configuration.
- `backend/package.json` contains a placeholder test script; no automated test suite is currently configured.
