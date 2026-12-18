# EventHub – Event Registration System

A complete starter project built with Node.js, Express.js, MongoDB, and vanilla HTML/CSS/JavaScript.

## Requirements
- Node.js LTS
- MongoDB Community Server running locally, or a MongoDB Atlas connection string
- VS Code

## Setup
1. Extract this ZIP and open the `Event_Registration_System` folder in VS Code.
2. Open Terminal in VS Code.
3. Install packages:
   ```bash
   npm install
   ```
4. Copy `.env.example` to a new file named `.env`.
5. Update `JWT_SECRET` with a long random secret. Set `MONGODB_URI`:
   - Local MongoDB: `mongodb://127.0.0.1:27017/event_registration_db`
   - Atlas: paste your Atlas connection string.
6. Create the admin account details in `.env` (`ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_NAME`).
7. Create the admin:
   ```bash
   npm run create-admin
   ```
8. Start the app:
   ```bash
   npm run dev
   ```
   Or use `npm start`.
9. Open `http://localhost:5000`.

## Pages
- `/` – event listing
- `/register.html` – create account
- `/login.html` – login
- `/my-registrations.html` – view/cancel your registrations
- `/admin.html` – admin dashboard and event creation (admin only)
- `/event.html?id=EVENT_ID` – event detail

## API endpoints
| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Login |
| GET | `/api/auth/me` | Logged-in | Current user |
| GET | `/api/events` | Public | List upcoming events |
| GET | `/api/events/:id` | Public | Event details |
| POST | `/api/events` | Admin | Create event |
| PUT | `/api/events/:id` | Admin | Update event |
| DELETE | `/api/events/:id` | Admin | Delete event |
| POST | `/api/registrations/:eventId` | Logged-in | Register for event |
| GET | `/api/registrations/mine` | Logged-in | My registrations |
| DELETE | `/api/registrations/:id` | Owner | Cancel registration |
| GET | `/api/admin/dashboard` | Admin | Dashboard counts |
| GET | `/api/admin/registrations` | Admin | All active registrations |

For protected API calls, send `Authorization: Bearer YOUR_TOKEN`.
The frontend stores the login token in localStorage for this classroom demo.

## Notes
- Passwords are hashed with bcryptjs.
- JWT protects private routes.
- Admin role is assigned only by the admin creation script; public signup always creates a regular user.
- Registration uniqueness is enforced by a MongoDB unique index.
- Seat decrement is an atomic MongoDB update. For a high-traffic production booking system, use transactions and idempotent booking workflows on a replica set, plus rate limiting, secure cookies, and stronger operational controls.
- Configure MongoDB network access and credentials securely. Never commit `.env` or real credentials to GitHub.
