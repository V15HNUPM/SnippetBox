# SnippetBox

![Go](https://img.shields.io/badge/Go-1.26.5-00ADD8?style=flat-square&logo=go&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![HTTPS](https://img.shields.io/badge/HTTPS-TLS%201.3-2E8B57?style=flat-square)

A server-rendered web application for creating, storing, and sharing text and code snippets, built with Go and MySQL. Users can register, sign in, and publish snippets with configurable expiration dates, while visitors can browse and view active snippets without an account.

This project is part of my Go backend development journey and is based on [Let's Go](https://lets-go.alexedwards.net/) by Alex Edwards. It explores practical backend engineering using Go's standard HTTP library, relational databases, authentication, middleware, and automated testing.

## Features

- Create snippets with a title, content, and an expiration period of 1, 7, or 365 days.
- Browse the 10 most recent non-expired snippets and share individual snippet URLs.
- Register, log in, and log out using session-based authentication.
- Restrict snippet creation to authenticated users.
- Store passwords as bcrypt hashes and persist sessions in MySQL.
- Validate submitted forms and display field-level errors and flash messages.
- Apply CSRF protection, HTTP security headers, HTTPS, request logging, and panic recovery.
- Render server-side templates using embedded templates and static assets.
- Test HTTP handlers using Go's testing tools and mock data models.

Expired snippets are excluded from queries; they are not automatically deleted from the database. Published snippets are public until they expire.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Go 1.26.5 | Application development (version declared in `go.mod`) |
| `net/http` | HTTP server, routing, and handlers |
| MySQL / `database/sql` | Persistent storage and SQL access |
| `go-sql-driver/mysql` | MySQL driver |
| `alexedwards/scs` + `mysqlstore` | Database-backed session management |
| `golang.org/x/crypto/bcrypt` | Password hashing |
| `justinas/alice` | Middleware composition |
| `justinas/nosurf` | CSRF protection |
| `go-playground/form` | Form decoding |
| `text/template`, `embed` | Current template rendering and embedded assets |
| `log/slog` | Structured logging |
| `testing`, `net/http/httptest` | Automated HTTP tests |

## Project Structure

```text
SnippetBox/
├── cmd/
│   └── web/
│       ├── main.go              # Application initialization and HTTPS server
│       ├── routes.go            # HTTP routes and middleware chains
│       ├── handlers.go          # Snippet and account handlers
│       ├── middleware.go        # Authentication, CSRF, logging, recovery
│       ├── templates.go         # Template cache and formatting helpers
│       ├── handlers_test.go     # HTTP handler tests
│       └── testutils_test.go    # Test application and HTTPS server helpers
├── internal/
│   ├── models/
│   │   ├── snippets.go          # Snippet persistence
│   │   ├── users.go             # User persistence and authentication
│   │   └── mocks/               # Mock models for tests
│   ├── validator/              # Form validation
│   └── assert/                 # Test assertions
├── tls/                        # TLS certificate and private key location
├── ui/
│   ├── html/                   # Pages, layout, and partials
│   ├── static/                 # Frontend assets
│   └── efs.go                  # Embedded filesystem
├── go.mod
└── go.sum
```

The tree shows the main application components, not every file.

## Getting Started

### 1. Prerequisites

- Go 1.26.5 or a compatible newer version
- MySQL server and client
- Git
- OpenSSL (if generating a local TLS certificate)

### 2. Clone the repository

```bash
git clone https://github.com/V15HNUPM/SnippetBox.git
cd SnippetBox
go mod download
```

### 3. Configure MySQL

Ensure MySQL is running. Connect as a database administrator (on some Linux installations, use `sudo mysql` instead):

```bash
mysql -u root -p
```

Create the database and tables using the following schema, derived from the application's model queries and MySQL session store requirements. These commands are intended for a fresh local development database.

```sql
CREATE DATABASE snippetbox
    CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE snippetbox;

CREATE TABLE snippets (
    id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    content TEXT NOT NULL,
    created DATETIME NOT NULL,
    expires DATETIME NOT NULL,
    INDEX idx_snippets_created (created)
);

CREATE TABLE users (
    id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    hashed_password CHAR(60) NOT NULL,
    created DATETIME NOT NULL,
    CONSTRAINT users_uc_email UNIQUE (email)
);

CREATE TABLE sessions (
    token CHAR(43) CHARACTER SET ascii COLLATE ascii_bin NOT NULL PRIMARY KEY,
    data BLOB NOT NULL,
    expiry DATETIME(6) NOT NULL,
    INDEX sessions_expiry_idx (expiry)
);

CREATE USER 'web'@'localhost' IDENTIFIED BY 'replace_with_local_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON snippetbox.* TO 'web'@'localhost';
```

The `users_uc_email` constraint name matters because the user model uses it to recognize duplicate-email errors. The sessions table is required by the SCS MySQL store.

Exit the MySQL shell:

```sql
EXIT;
```

### 4. Configure TLS

The application expects `tls/cert.pem` and `tls/key.pem` relative to the project root and serves HTTPS only. Generate your own certificate for local development rather than reusing a shared private key:

```bash
mkdir -p tls
openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 365 \
  -keyout tls/key.pem -out tls/cert.pem \
  -subj '/CN=localhost' \
  -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1'
chmod 600 tls/key.pem
```

If Git already tracks a certificate or key in this directory, generating these files will change the working copy. Do not commit private keys; remove tracked development keys from version control before publishing changes.

### 5. Configure and start the application

The project uses command-line flags rather than automatic `.env` loading.

| Flag | Source default | Purpose |
| --- | --- | --- |
| `-addr` | `:4000` | Server listen address |
| `-dsn` | `web:web@/snippetbox?parseTime=true` | MySQL connection string |

Use the password configured in step 3. For local development, bind the server to the loopback address:

```bash
go run ./cmd/web \
  -addr='127.0.0.1:4000' \
  -dsn='web:replace_with_local_password@tcp(127.0.0.1:3306)/snippetbox?parseTime=true'
```

Keep `parseTime=true` so the driver can decode database date and time values into Go's `time.Time` type. Use your actual MySQL host, port, user, and password if they differ.

Alternatively, if your local MySQL credentials already match the application's defaults, run `go run ./cmd/web` from the repository root. The explicit TCP DSN above is preferable for reproducible local setup.

Open **https://localhost:4000** in your browser. Your self-signed certificate may trigger a browser warning. Only accept it for your own local development instance; use a trusted certificate for a public deployment.

> The current flags are useful for development, but real deployment secrets should be provided through a secure configuration mechanism. The example password is a placeholder, not a production credential.

## HTTP Routes

The application serves HTML pages and processes HTML forms, rather than exposing a JSON REST API.

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| GET | `/` | Public | List recent snippets |
| GET | `/snippet/view/{id}` | Public | View an active snippet |
| GET | `/snippet/create` | Authenticated | Display the creation form |
| POST | `/snippet/create` | Authenticated | Validate and create a snippet |
| GET | `/user/signup` | Public | Display the registration form |
| POST | `/user/signup` | Public | Register an account |
| GET | `/user/login` | Public | Display the login form |
| POST | `/user/login` | Public | Authenticate a user |
| POST | `/user/logout` | Authenticated | End the authenticated session |
| GET | `/ping` | Public | Basic application response check |
| GET | `/static/…` | Public | Serve embedded static assets |

POST routes require valid CSRF tokens. Protected routes redirect unauthenticated visitors to the login page. The ping endpoint returns `OK`; it is not a database readiness check.

## Usage

1. Visit the home page to browse existing snippets.
2. Create an account using the signup page. Passwords must contain at least 8 characters.
3. Log in and open the snippet creation page.
4. Enter a title (up to 100 characters), content, and expiration period.
5. Submit the form and share the resulting snippet URL.

A snippet that has expired or does not exist returns a 404 response.

## Application Architecture

```mermaid
flowchart TD
    A[Browser] -->|HTTPS| B[Go HTTP server]
    B --> C[Request middleware]
    C --> D[HTTP router]
    D --> E[Session, CSRF and authentication middleware]
    E --> F[Page and form handlers]
    D --> G[Static assets and ping]
    F --> H[Snippet and user models]
    H --> I[(MySQL)]
    E -. Session store .-> I
    F --> J[Embedded templates]
    J --> K[HTML response]
```

The web layer handles routing, validation, sessions, and rendering. The model layer encapsulates SQL operations behind interfaces, allowing the HTTP tests to substitute mock implementations.

## Testing

Run the web package's tests:

```bash
go test -v ./cmd/web
```

Run all available tests and static checks:

```bash
go test ./...
go vet ./...
```

Generate a coverage report for the web package:

```bash
go test -coverprofile=coverage.out ./cmd/web
go tool cover -html=coverage.out
```

The HTTP tests use mock user and snippet models, in-memory sessions, and an HTTPS test server. They cover the ping route, snippet lookup, signup validation, duplicate-email handling, and invalid CSRF tokens without requiring a live MySQL database for those tests.

### Build

```bash
go build -o snippetbox ./cmd/web
./snippetbox -addr='127.0.0.1:4000' \
  -dsn='web:replace_with_local_password@tcp(127.0.0.1:3306)/snippetbox?parseTime=true'
```

Run the binary from the repository root so it can find the TLS files. HTML templates and static assets are embedded into the compiled application.

## Security

Implemented controls include bcrypt password hashing, parameterized SQL, session token renewal at login and logout, secure session cookies, a 12-hour session lifetime, CSRF protection, TLS 1.3 minimum, and HTTP security headers.

**Development status:** this is a learning project, not a security-audited production service. The current renderer uses `text/template`; switch to `html/template` in both `main.go` and `templates.go` to enable contextual HTML escaping before exposing user-generated content publicly. Security headers alone do not prevent HTML injection. Avoid publishing secrets in snippets and never commit TLS private keys or real database credentials.

## Future Improvements

- Switch HTML rendering to `html/template` and add escaping regression tests.
- Add database migrations and environment-based secret configuration.
- Add rate limiting for authentication and snippet creation.
- Add automated CI checks and database integration tests.
- Add containerized local development with Docker Compose.
- Add optional snippet ownership, editing, deletion, and search.

These are proposed enhancements, not currently implemented features.

## Acknowledgments

This project follows [Let's Go](https://lets-go.alexedwards.net/) by Alex Edwards as a hands-on way to learn Go web development and backend engineering.

## Author

**V15HNUPM** · [GitHub profile](https://github.com/V15HNUPM)
