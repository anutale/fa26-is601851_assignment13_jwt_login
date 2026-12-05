# JWT Login and Calculator API

A web application built with FastAPI that combines JWT-based user authentication with a calculator API. Users can register and log in, then create and manage their own saved calculations. The project includes a browser-based interface, PostgreSQL persistence, Docker support, automated tests, and a GitHub Actions workflow.

## Features

- User registration with email and password validation, duplicate username/email checks, and bcrypt password hashing.
- Login using a username or email address; successful login returns access and refresh JWTs.
- Protected calculation endpoints for creating, listing, retrieving, updating, and deleting a user's calculations.
- Calculator operations for addition, subtraction, multiplication, and division.
- HTML pages for the home page, registration, login, and dashboard.
- PostgreSQL database support and Docker Compose configuration.
- Unit, integration, and end-to-end test suites.
- GitHub Actions CI/CD workflow for testing, container scanning, and Docker Hub deployment.

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── test.yml            # CI tests, image security scan, and deployment
├── app/
│   ├── auth/                   # JWT creation, authentication dependencies, Redis blacklist
│   ├── core/                   # Application settings and configuration
│   ├── models/                 # SQLAlchemy user and calculation models
│   ├── operations/             # Calculator operation implementations
│   ├── schemas/                # Pydantic request and response schemas
│   ├── database.py             # SQLAlchemy engine, sessions, and dependency
│   ├── database_init.py        # Database initialization helpers
│   └── main.py                 # FastAPI application and HTTP routes
├── static/
│   ├── css/                    # Stylesheets
│   └── js/                     # Browser-side JavaScript
├── templates/                  # Jinja2 pages for the web interface
├── tests/
│   ├── e2e/                    # End-to-end tests
│   ├── integration/            # Database, schema, and authentication tests
│   ├── unit/                   # Unit tests for calculator behavior
│   └── conftest.py             # Shared pytest fixtures
├── Dockerfile                  # Application container image
├── docker-compose.yml          # Web app, PostgreSQL, and pgAdmin services
├── init-db.sh                  # Creates the test database on PostgreSQL startup
├── pytest.ini                  # Pytest configuration
└── requirements.txt            # Python dependencies
```

### Main components

- **`app/auth/`** implements access/refresh JWT handling and authentication dependencies. Redis support is provided for token blacklisting.
- **`app/models/`** defines users and persisted calculations, including the association between each calculation and its owner.
- **`app/schemas/`** validates API input and shapes API responses.
- **`app/main.py`** serves the HTML pages and exposes authentication and calculation API routes.
- **`templates/` and `static/`** provide the browser interface and its assets.
- **`tests/`** contains tests at unit, integration, and end-to-end levels.

## Run with Docker Compose

Start the application and its supporting services:

```bash
docker compose up --build
```

The application is available at [http://localhost:8000](http://localhost:8000). PostgreSQL is exposed on host port `5433` by default, and pgAdmin is available at [http://localhost:5050](http://localhost:5050).

Stop the services with:

```bash
docker compose down
```

## Run the Front End

The front end is served by FastAPI and Jinja2; it does not need a separate build step. Start the application and database:

```bash
docker compose up --build web db
```

Open the following pages in your browser:

- Home page: [http://localhost:8000/](http://localhost:8000/)
- Registration: [http://localhost:8000/register](http://localhost:8000/register)
- Login: [http://localhost:8000/login](http://localhost:8000/login)
- Dashboard: [http://localhost:8000/dashboard](http://localhost:8000/dashboard)

Stop the services with `docker compose down`.

## Run Tests

Use Python 3.11, matching the Docker image and CI configuration. Start PostgreSQL first (for example, with `docker compose up -d db`), then create a virtual environment and install dependencies:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the test suite against the test database:

```bash
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/fastapi_test_db \
python -m pytest
```

To run only the end-to-end tests:

```bash
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/fastapi_test_db \
python -m pytest tests/e2e/ -v
```

Tests that use the Playwright browser fixture require Chromium:

```bash
playwright install chromium
```

## Authentication and API Routes

- `POST /auth/register` registers a user and returns the created user.
- `POST /auth/login` authenticates a username or email and returns JWT tokens.
- `POST /auth/token` provides OAuth2 form-based login for tools such as Swagger UI.
- `GET`, `POST`, `PUT`, and `DELETE /calculations` routes manage calculations for the authenticated user. Item operations use `/calculations/{calc_id}`.

Interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs) while the application is running.

## CI/CD

The GitHub Actions workflow in `.github/workflows/test.yml` provisions PostgreSQL, installs the Python and Playwright dependencies, runs the test suites, builds and scans the Docker image, and pushes the image to Docker Hub on eligible pushes to `main`. Docker Hub credentials must be configured as repository secrets.

The published container image is available from the [Docker Hub repository](https://hub.docker.com/r/anutale/fa26-is601851_assignment13_jwt_login).
