# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FastAPI is a modern, high-performance web framework for building APIs with Python based on standard Python type hints. It stands on the shoulders of **Starlette** (web parts) and **Pydantic** (data parts).

Key files:
- `fastapi/` - Core framework code
- `tests/` - Unit tests
- `docs_src/` - Tutorial source code for documentation
- `main.py` - Example FastAPI app
- `pyproject.toml` - Project configuration with PDM

## Development Commands

### Testing
```bash
# Run all tests
pytest

# Run tests with coverage
pytest --cov=fastapi --cov-report=html

# Run a single test
pytest tests/test_example.py::test_example -v

# Run tests with coverage and combine results
pytest --cov=fastapi --cov-context=test
```

### Linting and Type Checking
```bash
# Run ruff (linting + formatting)
ruff check fastapi
ruff format fastapi

# Run mypy (type checking)
mypy fastapi

# Run ty (type hints validation)
ty check fastapi

# Run all checks (via pre-commit)
pre-commit run --all-files
```

### Development Server
```bash
# Start dev server with auto-reload
fastapi dev

# Production start
fastapi run
```

### Build
```bash
# Build distribution for publishing
uv build
```

## Architecture

### Core Components

**FastAPI app** (`fastapi/applications.py`):
- `FastAPI` class - Main application class that builds on Starlette
- Manages routes, middleware, dependencies, exception handlers
- Generates OpenAPI schema automatically from function signatures

**Routing** (`fastapi/routing.py`):
- `APIRouter` - Route grouping for modular applications
- Route matching, path parameter extraction
- Path operation handler wrapping

**Parameters** (`fastapi/params.py`):
- `Param` classes for different parameter locations:
  - `Path` - Path parameters (`/{id}`)
  - `Query` - Query parameters (`?key=value`)
  - `Header` - HTTP headers
  - `Cookie` - Cookie headers
  - `Body` - Request body
  - `Form` - Form data
  - `File` - File uploads
  - `Depends` - Dependency injection

**Dependencies** (`fastapi/dependencies/`):
- Dependency injection system (one of FastAPI's key features)
- `Depends()` decorator for declaring dependencies
- Security dependencies (`fastapi/security/`)
- Header, cookie, form dependencies

**Responses** (`fastapi/responses.py`):
- `Response` - Generic response wrapper
- `ORJSONResponse` - Faster JSON responses
- `UJSONResponse` - Ultrajson responses
- File streaming responses

**Exceptions** (`fastapi/exceptions.py`):
- `HTTPException` - Standard HTTP errors
- `WebSocketException` - WebSocket errors
- Automatic validation errors from Pydantic

**Middleware** (`fastapi/middleware/`):
- CORS middleware
- HTTPSRedirect middleware
- TrustHost middleware
- ... and more

**Code Quality Guidelines:**
- Functions under 30 lines (extract helpers if longer)
- No magic numbers (name all constants)
- Avoid `Any` type; use only when truly needed

### Dependencies on Starlette

FastAPI uses Starlette for:
- Request/response handling (`starlette.requests.Request`, `starlette.responses.Response`)
- WebSocket support
- Session/Cookie handling
- Exception handling
- Static file serving

### Pydantic Integration

Pydantic is used for:
- Data validation and serialization
- Type hints enforcement
- Automatic request/response parsing
- Model definitions (`class Item(BaseModel)`)

### CLI Commands

The `fastapi` CLI (`fastapi/cli.py`) provides:
- `fastapi dev` - Development mode with auto-reload
- `fastapi run` - Production mode
- `fastapi deploy` - Deploy to FastAPI Cloud

## Key Code Patterns

### Route Definition

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

### Dependency Injection

```python
from fastapi import Depends, FastAPI

def get_db():
    # Connect to database
    pass

@app.get("/items/")
def read_items(db = Depends(get_db)):
    pass
```

### Security

```python
from fastapi import Depends, FastAPI, Security
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def get_current_user(token: str = Security(oauth2_scheme)):
    return decode_token(token)

@app.get("/protected")
def protected_route(current_user: User = get_current_user):
    pass
```

## Dependencies

Required:
- `starlette` - Web framework foundation
- `pydantic>=2.9.0` - Data validation
- `typing-inspection` - Type hint inspection
- `annotated-doc` - Docstring parsing

Standard (optional):
- `httpx` - Test client
- `jinja2` - Templates
- `python-multipart` - Form/file uploads
- `uvicorn[standard]` - ASGI server
- `pydantic-settings` - Settings management

## Testing

Tests are in `tests/` directory. Each test file focuses on one feature.

Common test patterns:
- Direct FastAPI test client usage (no mock database by default)
- Using `TestClient` from `fastapi.testclient`
- Testing OpenAPI schema generation
- Testing specific endpoints in isolation

**Testability Checklist:**
- Every function should have a clear unit test case
- Suggest specific test scenarios if none exist:
  - Happy path
  - Boundary values (min/max, empty, null)
  - Error conditions
  - Async cancellation (for streaming endpoints)

## Documentation

Documentation is built from `docs/en/docs/` using MkDocs.

Tutorial examples are in `docs_src/` - these are actual working FastAPI apps.

Release notes are in `docs/en/docs/release-notes.md`.

## CI/CD

GitHub Actions workflows:
- `test.yml` - Runs tests on push and PRs
- `publish.yml` - Publishes to PyPI on release
- `deploy.yml` - Deploys to FastAPI Cloud

Tests run on:
- Python: 3.10, 3.11, 3.12, 3.13, 3.14
- OS: Ubuntu, macOS, Windows

## Scripts

Utility scripts in `scripts/`:
- `scripts/test.sh` - Test runner
- `scripts/docs.py` - Documentation utilities
- `scripts/add_latest_release_date.py` - Update release notes
- `scripts/translation_fixer.py` - Translation management
