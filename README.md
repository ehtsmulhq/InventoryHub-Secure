# InventoryHub Secure API

**Production-ready**, security-hardened inventory management REST API built with Node.js, Express, and MongoDB.

## Security Features Implemented

| Vulnerability | Solution | Implementation |
|---------------|----------|----------------|
| **Weak JWT Secret** | Strong 256-bit secrets | `.env` with 64-char hex strings |
| **Token Theft (XSS)** | HttpOnly Secure cookies | `cookie-parser` + secure cookie flags |
| **Missing Security Headers** | Helmet middleware | CSP, X-Frame-Options, HSTS, etc. |
| **Brute Force Attacks** | Rate limiting | `express-rate-limit` (10 auth/15min, 100 global/15min) |
| **Input Injection (XSS/SQLi)** | Input validation & sanitization | `express-validator` on all routes |
| **Privilege Escalation** | Field whitelisting | Only allowed fields can be updated |
| **Long-lived Tokens** | Short access tokens + refresh | 15min access, 7-day refresh |

## Stack

- **Runtime:** Node.js, Express.js v5
- **Database:** MongoDB + Mongoose
- **Authentication:** JWT (access + refresh tokens)
- **Security:**
  - `helmet` - Secure HTTP headers
  - `express-rate-limit` - DDoS/brute-force protection
  - `express-validator` - Input validation & sanitization
  - `cookie-parser` - Secure cookie handling
  - `bcryptjs` - Password hashing (12 rounds)

## Setup

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
# Edit .env with your MongoDB URI and new secrets:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# 3. Start server
npm start        # Production
npm run dev      # Development with nodemon
```

## API Endpoints

### Auth

| Method | Endpoint         | Description                                    | Rate Limit |
|--------|------------------|------------------------------------------------|------------|
| POST   | `/auth/register` | Create user `{ name, email, password, role? }` | 10/15min   |
| POST   | `/auth/login`    | Login (sets HttpOnly cookies)                  | 10/15min   |
| POST   | `/auth/refresh`  | Refresh access token                           | 10/15min   |
| POST   | `/auth/logout`   | Logout (clears cookies)                        | 10/15min   |
| GET    | `/auth/me`       | Get current user                               | 100/15min  |

### Products (Protected)

| Method | Endpoint        | Access | Description                                               |
|--------|-----------------|--------|-----------------------------------------------------------|
| GET    | `/products`     | User   | List products (filters: `category`, `q`, `page`, `limit`) |
| POST   | `/products`     | Admin  | Create product `{ name, sku, price, stock, category? }`   |
| PATCH  | `/products/:id` | Admin  | Update product (whitelisted fields only)                  |
| DELETE | `/products/:id` | Admin  | Delete product                                            |

### Orders (Protected)

| Method | Endpoint      | Description                                             |
|--------|---------------|---------------------------------------------------------|
| GET    | `/orders`     | List user's orders (filters: `status`, `page`, `limit`) |
| POST   | `/orders`     | Create order `{ items: [{ product, quantity }] }`       |
| GET    | `/orders/:id` | Get single order                                        |

## Security Details

### 1. Helmet Configuration

```javascript
helmet({
  contentSecurityPolicy: { directives: { defaultSrc: ["'self'"] } },
  frameguard: { action: "deny" },
  hsts: { maxAge: 31536000, includeSubDomains: true },
  // ... and more
})
```

### 2. Rate Limiting

- **Auth endpoints:** 10 requests per 15 minutes (prevents credential stuffing)
- **All endpoints:** 100 requests per 15 minutes per IP

### 3. Input Validation Examples

```javascript
// Password requirements enforced:
body("password")
  .isLength({ min: 8 })
  .matches(/[a-z]/).matches(/[A-Z]/).matches(/[0-9]/)

// All string inputs sanitized:
body("name").trim().escape()
```

### 4. Secure Cookie Settings

```javascript
{
  httpOnly: true,      // Not accessible via JavaScript
  secure: true,        // HTTPS only (in production)
  sameSite: "strict",  // CSRF protection
  maxAge: 15 * 60 * 1000  // 15 minutes
}
```

### 5. Token Strategy

- **Access Token:** 15 minutes, stored in HttpOnly cookie
- **Refresh Token:** 7 days, stored in HttpOnly cookie (path: `/auth/refresh`)
- **Rotation:** New refresh token issued on each refresh

## Example Usage

```bash
# Register admin
curl -X POST http://localhost:5000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@example.com","password":"SecurePass123","role":"admin"}'

# Login (saves cookies)
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"email":"admin@example.com","password":"SecurePass123"}'

# Create product (uses cookies)
curl -X POST http://localhost:5000/products \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"name":"Widget","sku":"WGT-001","price":29.99,"stock":100}'

# List products
curl http://localhost:5000/products -b cookies.txt

# Refresh token
curl -X POST http://localhost:5000/auth/refresh -b cookies.txt -c cookies.txt

# Logout
curl -X POST http://localhost:5000/auth/logout -b cookies.txt
```

## Comparison: Before vs After

| Aspect | InventoryHub-API (Before) | InventoryHub-Secure (After) |
|--------|---------------------------|------------------------------|
| Headers | No security headers | Helmet with full CSP |
| Rate Limiting | None | Global + Auth-specific |
| Input Validation | Manual, incomplete | express-validator on all routes |
| Token Storage | Client's choice (often localStorage) | HttpOnly Secure cookies |
| Token Expiry | 1 day | 15 min access + 7d refresh |
| Password Rules | None enforced | Min 8 chars, upper/lower/number |
| Field Updates | Direct body pass | Whitelisted fields only |

## License

MIT
