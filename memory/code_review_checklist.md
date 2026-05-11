---
name: code review checklist
description: Comprehensive security, architecture, performance, documentation, and testing checklist for code reviews
type: feedback
---

Rule/Checklist:
**Security**
- Authentication: Every protected endpoint guarded by an auth check
- Input Validation: All parameters (path, query, body) strictly validated and sanitized
- Secrets: No API keys, database passwords, or hardcoded tokens present
- Data Leakage: Response body avoids exposing sensitive internal IDs or stack traces
- Injection: Database queries use parameterized statements

**Architecture & Design**
- Layering: Business logic in service layer, not controllers
- RESTful Standards: Correct HTTP verbs (GET for fetch, POST for create, etc.)
- Consistency: Naming conventions (camelCase vs snake_case) consistent across API
- Versioning: Code allows for API versioning (e.g., /v1/users) to prevent breaking changes

**Performance & Efficiency**
- Resource Management: Rate limits implemented to prevent abuse
- Database: Queries optimized (no N+1 issues), using necessary indexes
- Payload Size: API returns only necessary data to reduce bandwidth

**Documentation & Testing**
- API Spec: Swagger/OpenAPI documentation updated with changes
- Unit Tests: New endpoints covered with at least 80% coverage
- Edge Cases: Code handles Murphy's Law (empty payloads, invalid types)
- Testability: Every function has a clear unit test case; suggest specific test scenarios if none exist (e.g., happy path, boundary values, error conditions, async cancellation for streaming endpoints)
- Comments: Comments explain why complex logic exists, not just what it does

**Code Quality**
- Function Length: Functions under 30 lines; extract helper functions if longer
- Magic Numbers: All constants named (e.g., `MAX_RETRY_COUNT = 3` instead of `3`)
- Type Hints: Avoid `Any` type; use `Any | None` only when truly needed; prefer specific types
- PEP 8: Follow style guide (max 88 chars, proper spacing, type annotations)

**Why:** User provided this comprehensive checklist for code reviews in the FastAPI codebase. It covers critical security concerns, architectural best practices, performance optimizations, and documentation/testing requirements.

**How to apply:** Use this checklist as a framework for reviewing PRs in this repository. Check each item systematically before approving any pull request that affects code quality, security, or API design.
