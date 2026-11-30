# LinkCraft

A secure URL shortener REST API built with Node.js, Express 5, and PostgreSQL. LinkCraft allows users to create short links, customize their slugs, manage destinations, generate QR codes, and track link engagement through detailed click analytics.

**Live API:** https://linkcraft-backend.vercel.app/

**Repository:** https://github.com/uzzylala/linkcraft-backend

## Features

- **User Authentication:** Register and log in securely using JWT authentication and bcrypt password hashing.
- **URL Shortening:** Generate short links with automatically generated or custom slugs.
- **Link Management:** Create, retrieve, update, and delete links.
- **Custom Labels:** Add labels to organize and identify links.
- **QR Code Generation:** Generate downloadable QR codes in PNG or SVG format.
- **Click Analytics:** Track clicks and analyze engagement.
- **Analytics Breakdown:** View clicks per day, referring platforms, countries, devices, browsers, and operating systems.
- **Pagination:** Retrieve links through paginated API responses.
- **Access Control:** Users can only access and manage their own links.
- **API Security:** Helmet security headers, input validation, and route-specific rate limiting.
- **Persistent Storage:** PostgreSQL stores users, links, and click records.

## Tech Stack

| Category | Technologies |
|---|---|
| Runtime | Node.js |
| Backend Framework | Express 5 |
| Database | PostgreSQL |
| Database Client | node-postgres (`pg`) |
| Authentication | JSON Web Tokens (JWT) |
| Password Hashing | bcryptjs |
| Security | Helmet, express-rate-limit |
| Analytics | ua-parser-js, geoip-lite |
| QR Codes | qrcode |
| Deployment | Vercel |

## Architecture

LinkCraft follows a modular REST API architecture.

- **Routes:** Handle authentication, link management, and URL redirection.
- **Middleware:** Handles authentication and rate limiting.
- **Database Layer:** Centralizes PostgreSQL queries and data operations.
- **Utilities:** Handle short-code generation, QR-related functionality, and click analytics.

The Express application is exported for Vercel deployment while retaining the ability to run as a conventional Node.js server locally.

## API Documentation

**Base URL**

```text
https://linkcraft-backend.vercel.app
```

Protected endpoints require a JWT access token in the request header:

```http
Authorization: Bearer <token>
```

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | No |
| POST | `/api/auth/login` | Authenticate an existing user | No |

### Link Management

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/links` | Create a short link | Yes |
| GET | `/api/links` | Retrieve the authenticated user's links | Yes |
| PUT | `/api/links/:code` | Update a link's destination or label | Yes |
| DELETE | `/api/links/:code` | Delete a link and its click records | Yes |
| GET | `/api/links/:code/stats` | Retrieve link analytics | Yes |
| GET | `/api/links/:code/qr` | Generate a QR code | Yes |

### Redirection

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/:code` | Redirect to the original destination and record the click | No |

## Example API Requests

### 1. Register

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "email": "you@example.com",
  "password": "your-password"
}
```

### 2. Log In

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "you@example.com",
  "password": "your-password"
}
```

The authentication endpoints return a JWT token for subsequent protected requests.

### 3. Create a Short Link

```http
POST /api/links
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "url": "https://example.com",
  "slug": "my-link",
  "label": "My Website"
}
```

The `slug` and `label` fields are optional.

### 4. Retrieve Links

```http
GET /api/links?page=1&limit=10
Authorization: Bearer <token>
```

Supports pagination, with a maximum page size of 50 links.

### 5. Update a Link

```http
PUT /api/links/my-link
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "url": "https://new-destination.com",
  "label": "Updated Website"
}
```

### 6. Delete a Link

```http
DELETE /api/links/my-link
Authorization: Bearer <token>
```

Deleting a link also removes its associated click records.

### 7. Retrieve Link Analytics

```http
GET /api/links/my-link/stats
Authorization: Bearer <token>
```

Analytics include:

- Total clicks
- Clicks per day
- Top referring platforms
- Visitor countries
- Device types
- Browsers
- Operating systems

### 8. Generate a QR Code

```http
GET /api/links/my-link/qr
Authorization: Bearer <token>
```

Use `?format=svg` to request an SVG QR code.

### 9. Access a Short Link

```text
https://linkcraft-backend.vercel.app/my-link
```

Opening a short link redirects the visitor to its original destination and records the click.

## Getting Started

### Prerequisites

- Node.js 20.11 or newer
- npm
- PostgreSQL database (local or hosted)

### Installation

Clone the repository:

```bash
git clone https://github.com/uzzylala/linkcraft-backend.git
```

Navigate into the project:

```bash
cd linkcraft-backend
```

Install dependencies:

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=3000
NODE_ENV=development
JWT_SECRET=your_long_random_secret
DATABASE_URL=your_postgresql_connection_string
```

| Variable | Description |
|---|---|
| `PORT` | Local server port. Defaults to 3000. |
| `NODE_ENV` | Application environment. Use `production` for production deployments. |
| `JWT_SECRET` | Secret used to sign and verify JWT tokens. |
| `DATABASE_URL` | PostgreSQL connection string. |

Never commit your `.env` file or expose your database credentials and JWT secret.

### Initialize the Database

Run the database initialization script:

```bash
npm run db:init
```

This applies the SQL schema and creates the required database tables.

### Run Locally

Start the development server:

```bash
npm run dev
```

Or start the application normally:

```bash
npm start
```

The API will be available at:

```text
http://localhost:3000
```

## Deployment

LinkCraft is deployed on Vercel using its Node.js serverless runtime.

**Live deployment:** https://linkcraft-backend.vercel.app/

### Deployment Configuration

The project uses a root-level `vercel.json` configuration to route incoming requests to the existing Express application in `index.js`.

The Express application:

- Starts a local HTTP server during local development.
- Exports the Express application for Vercel.
- Avoids starting its own HTTP listener in the Vercel environment.

### Deploying to Vercel

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the project using the repository root as the project root.
4. Add the required environment variables:
   - `DATABASE_URL`
   - `JWT_SECRET`
   - `NODE_ENV=production`
5. Deploy the application.
6. Run `npm run db:init` once against the hosted PostgreSQL database if the schema has not already been initialized.
7. Test authentication, link creation, updating, deletion, redirection, QR generation, and analytics.

Vercel provides the deployment environment automatically. The application does not need to run `npm start` as a persistent server on Vercel.

## Security and Design Decisions

- **JWT Authentication:** Protects private API endpoints and identifies authenticated users.
- **Password Hashing:** Passwords are hashed using bcryptjs rather than stored as plain text.
- **Ownership Validation:** Users cannot access or modify links belonging to other accounts.
- **Helmet:** Adds HTTP security headers.
- **Rate Limiting:** Applies different request limits to authentication, link management, and public redirection routes.
- **HTTP 302 Redirects:** Allows destination changes to take effect and ensures subsequent visits can be counted.
- **Database Indexing:** Supports efficient link retrieval and click analytics queries.
- **Cascading Deletes:** Keeps related database records consistent when links or users are deleted.
- **Minimal Visitor Data:** Uses GeoIP lookup for country-level analytics without storing visitor IP addresses.

## Project Structure

```text
linkcraft-backend/
├── db/
│   ├── init.js
│   └── schema.sql
├── middleware/
│   ├── authenticate.js
│   └── rateLimiters.js
├── routes/
│   ├── auth.js
│   ├── links.js
│   └── redirect.js
├── utils/
│   ├── analytics.js
│   ├── code.js
│   ├── db.js
│   └── stats.js
├── index.js
├── vercel.json
├── package.json
└── .gitignore
```

## Future Improvements

- Automated API integration tests.
- Expanded analytics and reporting.
- Improved monitoring and error logging.
- Additional link-management capabilities.

## Author

**Uzezi Onogomuho**

GitHub: https://github.com/uzzylala

