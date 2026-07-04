# Secure Login System

A self-contained Node.js/Express application demonstrating a secure
username/password login system with optional TOTP two-factor authentication.

## Features

- **Password hashing** — bcrypt with a cost factor of 12. Plaintext
  passwords are never stored or logged.
- **SQL injection protection** — every database query uses
  `better-sqlite3` prepared statements with bound parameters (`?`).
  No SQL string is ever built via concatenation or template literals.
- **Input validation** — `express-validator` enforces username/email/
  password format server-side (defense in depth alongside the HTML5
  `required`/`pattern` attributes on the client).
- **Session management** — `express-session` with an httpOnly, SameSite=Lax
  cookie, server-side session store (SQLite-backed), session regeneration
  on privilege change (login, 2FA success) to prevent session fixation,
  a 30-minute inactivity timeout, and a working logout that destroys the
  session server-side.
- **Account lockout** — 5 failed login attempts locks the account for
  15 minutes; a separate IP-based rate limiter throttles brute-force
  attempts against `/login` and the 2FA endpoints.
- **Optional 2FA (TOTP)** — users can enable time-based one-time-password
  2FA (compatible with Google Authenticator, Authy, 1Password, etc.) from
  their dashboard. A QR code and manual entry key are provided, and 2FA
  is only turned on after the user proves they can generate a valid code.
- **Security headers** — `helmet` sets a restrictive Content-Security-Policy,
  disables framing (`frameAncestors: 'none'`), and sets a `no-referrer`
  policy.
- **Generic error messages** — login failures return the same message
  whether the username doesn't exist or the password is wrong, to avoid
  username enumeration.

## Project structure

```
secure-login-app/
├── server.js               # App entry point, security middleware, sessions
├── config/
│   └── db.js                # SQLite connection + schema (prepared statements only)
├── middleware/
│   ├── auth.js               # requireAuth / requirePendingTwoFactor guards
│   └── validators.js         # express-validator rules
├── routes/
│   └── auth.js               # /register, /login, /2fa/*, /logout, /me
├── public/                  # Static frontend (vanilla HTML/CSS/JS)
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── css/style.css
│   └── js/api.js
├── .env.example
└── package.json
```

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create your environment file:

   ```bash
   cp .env.example .env
   ```

   Then generate a real session secret and paste it into `.env`:

   ```bash
   node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
   ```

3. Start the server:

   ```bash
   npm start
   ```

4. Open `http://localhost:3000/register.html` to create an account, then
   `http://localhost:3000/login.html` to sign in. After logging in you'll
   land on `dashboard.html`, where you can turn on two-factor authentication.

The SQLite database files are created automatically under `data/` on
first run (`data/app.db` for users, `data/sessions.db` for sessions).
Both are gitignored — don't commit them.

## Going to production

Before deploying this beyond local testing:

- Set `USE_HTTPS=true` in `.env` **and** actually serve the app over
  HTTPS (e.g. behind a reverse proxy with a TLS certificate). Session
  cookies are only marked `secure` when this is true.
- Use a real, high-entropy `SESSION_SECRET` and keep it out of version
  control.
- Consider adding CSRF tokens if you add any state-changing form that
  isn't already protected by the `SameSite=Lax` cookie policy and JSON
  content-type checks used here.
- Consider adding email verification and a password-reset flow (not
  included in this starter).
- Point `better-sqlite3` at a more robust database (e.g. Postgres) if
  you expect concurrent write-heavy traffic; SQLite is used here for
  simplicity and zero external setup.
