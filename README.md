# Node.js TypeScript & MySQL Boilerplate API

A fully functional authentication API built with Node.js, TypeScript, Express, Sequelize (MySQL), and JWTs.

---

## Features
- User Registration & Email Verification
- JWT Authentication + Refresh Token Rotation
- Role-Based Access Control (Admin / User)
- Forgot Password & Reset Password
- Swagger UI at `/api-docs`

---

## Project Structure

```
node-mysql-api/
├── _helpers/
│   ├── db.ts               # Sequelize DB connection & model init
│   ├── role.ts             # Role enum (Admin, User)
│   ├── send-email.ts       # Nodemailer wrapper
│   └── swagger.ts          # Swagger UI route handler
├── _middleware/
│   ├── authorize.ts        # JWT auth + role check middleware
│   ├── error-handler.ts    # Global error handler
│   └── validate-request.ts # Joi request validation middleware
├── accounts/
│   ├── account.model.ts        # Sequelize Account model
│   ├── refresh-token.model.ts  # Sequelize RefreshToken model
│   ├── account.service.ts      # Business logic
│   └── accounts.controller.ts  # Express routes
├── config.json             # DB, JWT secret, SMTP settings
├── swagger.yaml            # OpenAPI 3.0 specification
├── server.ts               # Entry point
├── tsconfig.json
└── package.json
```

---

## Setup Instructions

### Step 1 — Install Dependencies

```bash
npm install
```

### Step 2 — Configure `config.json`

Edit `config.json` with your own values:

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "user": "root",
    "password": "YOUR_MYSQL_PASSWORD",
    "database": "node_mysql_api"
  },
  "secret": "YOUR_JWT_SECRET",
  "emailFrom": "info@my-node-api.com",
  "smtpOptions": {
    "host": "smtp.ethereal.email",
    "port": 587,
    "auth": {
      "user": "YOUR_ETHEREAL_USER",
      "pass": "YOUR_ETHEREAL_PASS"
    }
  }
}
```

> 💡 Get free SMTP test credentials at https://ethereal.email/

### Step 3 — Run the Server

Development (auto-restart on changes):
```bash
npm run start:dev
```

Production:
```bash
npm start
```

The server runs on **http://localhost:4000**

### Step 4 — View Swagger Docs

Open your browser and go to:
```
http://localhost:4000/api-docs
```

---

## API Endpoints

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | /accounts/authenticate | Public | Login & get JWT |
| POST | /accounts/refresh-token | Cookie | Get new JWT via refresh token |
| POST | /accounts/revoke-token | JWT | Revoke a refresh token |
| POST | /accounts/register | Public | Register new account |
| POST | /accounts/verify-email | Public | Verify email after registration |
| POST | /accounts/forgot-password | Public | Request password reset email |
| POST | /accounts/validate-reset-token | Public | Validate reset token |
| POST | /accounts/reset-password | Public | Set new password |
| GET | /accounts | Admin JWT | Get all accounts |
| GET | /accounts/:id | JWT | Get account by ID |
| POST | /accounts | Admin JWT | Create account (admin) |
| PUT | /accounts/:id | JWT | Update account |
| DELETE | /accounts/:id | JWT | Delete account |

---

## Testing with Postman

### 1. Register
- **POST** `http://localhost:4000/accounts/register`
- Body (JSON):
```json
{
  "title": "Mr",
  "firstName": "Admin",
  "lastName": "User",
  "email": "admin@example.com",
  "password": "Asdf1234",
  "confirmPassword": "Asdf1234",
  "acceptTerms": true
}
```

### 2. Verify Email
- Check Ethereal inbox for verification token
- **POST** `http://localhost:4000/accounts/verify-email`
```json
{ "token": "YOUR_VERIFICATION_TOKEN" }
```

### 3. Authenticate
- **POST** `http://localhost:4000/accounts/authenticate`
```json
{
  "email": "admin@example.com",
  "password": "Asdf1234"
}
```
- Copy the `jwtToken` from the response

### 4. Access Protected Routes
- Add `Authorization: Bearer YOUR_JWT_TOKEN` header

### 5. Refresh Token
- **POST** `http://localhost:4000/accounts/refresh-token`
- Automatically uses the `refreshToken` cookie

### 6. Revoke Token
- **POST** `http://localhost:4000/accounts/revoke-token`
- Authorization: Bearer + body: `{ "token": "REFRESH_TOKEN" }`

---

## Security Notes

- JWT tokens expire in **15 minutes**
- Refresh tokens expire in **7 days** (stored as HTTP-only cookie)
- Each refresh rotates the token (Refresh Token Rotation)
- Passwords hashed with bcrypt (salt rounds: 10)
- HTTP-only cookies prevent XSS attacks
- Refresh token only works on `/accounts/refresh-token` (prevents CSRF)
