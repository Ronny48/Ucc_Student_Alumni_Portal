# UCC Alumni Web Portal Backend

REST API for the University of Cape Coast (UCC) alumni portal, built with Node.js, Express, Prisma, and PostgreSQL. It supports institutional email verification, account registration and login, alumni profiles, and a social feed with images and likes.

## Features

- **Account verification:** six-digit email OTPs stored in Redis for 10 minutes, followed by a registration token valid for one hour.
- **Authentication:** bcrypt password hashing and JWT access tokens valid for seven days.
- **UCC email restriction:** OTP requests and registration accept `stu.ucc.edu.gh` and `ucc.edu.gh` addresses.
- **Alumni directory:** view all profiles, fetch a profile by user ID, and update your own profile.
- **Image uploads:** profile photos and up to five images per post, stored in Cloudinary.
- **Social feed:** create posts, list active posts newest first with author details and like counts, toggle likes, and soft-delete your own posts.

Connections, messages, and user settings have database models but do not yet have API routes.

## Technology

| Component | Implementation |
| --- | --- |
| Runtime and API | Node.js ES modules, Express 5 |
| Database | PostgreSQL, Prisma 7, PostgreSQL driver adapter |
| OTP storage | Redis via ioredis |
| Authentication | jsonwebtoken, bcryptjs |
| Email | Nodemailer with Gmail transport |
| Image storage | Cloudinary, Multer, multer-storage-cloudinary |
| Bot detection and rate limiting | Arcjet configuration and middleware exist; middleware is not currently attached to routes |

## Local setup

### 1. Prerequisites

- Node.js 22.12+ on the 22.x line, or Node.js 24+, and npm. Prisma also supports Node.js 20.19+ on the 20.x line.
- A PostgreSQL database and a Redis instance reachable from the application.
- Gmail credentials for sending OTP emails.
- A Cloudinary account for uploads and an Arcjet key for the imported Arcjet configuration.

### 2. Install dependencies

From the project root:

```sh
npm install
```

### 3. Configure the environment

Create a `.env` file in the project root using the template below. Replace the placeholders with your own values. The repository does not currently include an `.env.example` file.

```dotenv
PORT=3000
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/alumni_portal
REDIS_URL=redis://localhost:6379
JWT_SECRET=replace-with-a-long-random-secret
EMAIL_USER=your-sender@gmail.com
EMAIL_PASS=your-gmail-app-password
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
ARCJET_KEY=your-arcjet-key
```

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port; defaults to `3000` |
| `DATABASE_URL` | PostgreSQL connection string used by the Prisma CLI and application |
| `REDIS_URL` | Redis connection string used to store OTPs; use your provider's connection URL for hosted Redis |
| `JWT_SECRET` | Signs and verifies access tokens and registration tokens |
| `EMAIL_USER`, `EMAIL_PASS` | Sender credentials for the Gmail transport |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary credentials for image uploads |
| `ARCJET_KEY` | Arcjet key read during module initialization, even though its middleware is not attached to routes |

Keep real credentials out of version control. `.env` is already ignored by Git.

### 4. Initialize the database and generate the client

Apply the committed migrations to your configured database, then generate the Prisma client:

```sh
npx prisma migrate deploy
npx prisma generate
```

The client is generated into `src/generated/prisma`, which is ignored by Git and must be generated on a fresh checkout. The connection URL is configured in `prisma.config.ts`; the database provider and models are defined in `prisma/schema.prisma`.

When changing the schema during development, create a migration with:

```sh
npx prisma migrate dev --name describe_your_change
npx prisma generate
```

### 5. Start the server

```sh
npm run dev
```

This runs `src/app.js` with Node's watch mode and loads `.env`. For a run without watch mode:

```sh
node --env-file=.env src/app.js
```

The default API origin is `http://localhost:3000`. Visit `http://localhost:3000/health` to check the HTTP server:

```json
{
  "status": "OK",
  "message": "UCC Alumni Server is running"
}
```

The health endpoint does not check PostgreSQL, Redis, email delivery, or Cloudinary connectivity.

## API reference

Send JSON requests with `Content-Type: application/json`, except for image uploads, which use `multipart/form-data`.

**The email field is currently named `emall` throughout the API and database.** Use that exact spelling in requests. Registration and OTP requests check the domain exactly as supplied; use lowercase institutional domains.

Protected routes require the access token returned by registration or login:

```http
Authorization: Bearer <access-token>
```

### Authentication

| Method | Endpoint | Request body | Success |
| --- | --- | --- | --- |
| `POST` | `/api/auth/request-otp` | `emall` | `200`: email sent |
| `POST` | `/api/auth/verify-otp` | `emall`, `otp` as a string | `200`: returns `registrationToken` |
| `POST` | `/api/auth/register` | `emall`, `password`, `fullname`, `graduation_year`, `registrationToken`; optional `department`, `program`, `contact_info` | `201`: returns `token` and user with profile |
| `POST` | `/api/auth/login` | `emall`, `password` | `200`: returns `token` and basic user details |

Complete registration in this order:

1. Request an OTP for an institutional email address that is not already registered.
2. Read the code from the email and submit it to `/api/auth/verify-otp`. A successfully verified OTP is deleted from Redis.
3. Submit the returned `registrationToken` to `/api/auth/register` within one hour. The email must match the verified address.
4. Use the returned access `token` for profile and post requests.

Example OTP verification body:

```json
{
  "emall": "alumnus@stu.ucc.edu.gh",
  "otp": "123456"
}
```

Example registration body:

```json
{
  "emall": "alumnus@stu.ucc.edu.gh",
  "password": "replace-with-your-password",
  "fullname": "Example Alumnus",
  "graduation_year": 2024,
  "department": "Computer Science",
  "program": "BSc Computer Science",
  "contact_info": "Preferred contact details",
  "registrationToken": "<token-from-verify-otp>"
}
```

### Profiles

All profile endpoints require authentication.

| Method | Endpoint | Behavior |
| --- | --- | --- |
| `GET` | `/api/profile` | Returns the current user's account details and profile |
| `PUT` | `/api/profile` | Creates or updates the current user's profile |
| `GET` | `/api/profile/all` | Returns the alumni directory with associated user email, role, and status |
| `GET` | `/api/profile/user/:userId` | Returns a profile by **user ID**, not profile ID |
| `POST` | `/api/profile/photo` | Uploads one image using the multipart field `photo`; returns `photoUrl` |

Profile updates accept `fullname`, `graduation_year`, `department`, `program`, `bio`, and `contact_info`. Send only the fields you want to update. Upload photos through the dedicated photo endpoint.

### Posts and likes

All post endpoints require authentication.

| Method | Endpoint | Behavior |
| --- | --- | --- |
| `POST` | `/api/posts` | Creates a post with required `title` and `body`, optional `category`, and optional images; returns `201` with the post and media |
| `GET` | `/api/posts` | Returns an array of active posts, newest first, including author details, media, and `_count.likes` |
| `POST` | `/api/posts/:id/like` | Toggles the current user's like; returns `201` when liked or `200` when unliked, with `likeCount` |
| `DELETE` | `/api/posts/:id` | Soft-deletes the current user's own post by changing its status to `deleted` |

For a post without images, send JSON:

```json
{
  "title": "Alumni meetup",
  "body": "Share your ideas for our next alumni gathering.",
  "category": "events"
}
```

For a post with images, send the text fields and up to five files under the repeated multipart field `images`. Both post images and profile photos use the same upload configuration:

- Accepted formats: JPG, JPEG, PNG, and WebP.
- Maximum file size: 5 MiB per image.
- Cloudinary folder: `alumni_profiles`.
- Transformation: 500 x 500 pixels with `crop: fill`.

Deleting a post hides it from the feed and prevents further like toggles. It does not delete its database record or Cloudinary assets.

### Errors

Controllers generally return errors as `{ "error": "message" }`. Common statuses are `400` for missing or invalid input, `401` for authentication failures, `403` for a disallowed email domain or deleting another user's post, `404` for missing resources, and `500` for server failures. Upload middleware errors may use Express's default error response because no custom global error handler is registered.

## Project structure

```text
prisma/
  migrations/          # Committed PostgreSQL migrations
  schema.prisma        # Database models and client generator
src/
  config/              # Prisma, Cloudinary, and Arcjet configuration
  controllers/         # Authentication, profile, and post handlers
  generated/prisma/    # Generated Prisma client (ignored by Git)
  middleware/          # JWT authentication, UCC domain validation, Arcjet
  routes/              # Express route definitions
  utils/               # JWT, OTP/Redis, and email helpers
  app.js               # Express middleware, route mounting, and server startup
prisma.config.ts       # Prisma CLI configuration and database URL
package.json           # Dependencies and npm scripts
```

The schema contains `User`, `Profile`, `Post`, `Media`, `Like`, `Connection`, `Message`, and `Settings`. Likes have a composite unique constraint on `(post_id, user_id)` to prevent duplicate likes by the same user on a post. New users default to role `student` and status `active`.

## Current development notes

- `npm run dev` is the only working application script. There are no `start`, build, or lint scripts. `npm test` is a placeholder that exits with an error; an automated test suite has not been configured.
- Arcjet is configured to block bots and allow at most five requests per hour per IP, but `requireHuman` is currently only imported by the auth router. Those protections are not active on any route.
- CORS uses the default `cors()` configuration. Helmet is installed but is not registered in `src/app.js`.
- The directory and feed currently return all matching records without pagination or search filters.
- There are no routes for password resets, editing posts, connections, messaging, or settings.

## License

`package.json` declares the ISC license. No standalone license file is currently included.
