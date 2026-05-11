# Code Review Skill

## Purpose
Provide comprehensive, automated code reviews for FastAPI projects and related Python applications.

## Review Checklist

### 🔒 Security (Critical)
- **Authentication**: Is every protected endpoint guarded by an auth check?
- **Input Validation**: Are all parameters (path, query, body) strictly validated and sanitized?
- **Secrets**: Ensure no API keys, database passwords, or hardcoded tokens are present.
- **Data Leakage**: Does the response body avoid exposing sensitive internal IDs or stack traces?
- **Injection**: Are database queries using parameterized statements?

### 🏗️ Architecture & Design
- **Layering**: Is business logic kept in a service layer, not the controller?
- **RESTful Standards**: Do endpoints use correct HTTP verbs (GET for fetch, POST for create, etc.)?
- **Consistency**: Are naming conventions (camelCase vs snake_case) consistent across the API?
- **Versioning**: Does the code allow for API versioning (e.g., `/v1/users`) to prevent breaking changes?

### 🚀 Performance & Efficiency
- **Resource Management**: Are rate limits implemented to prevent abuse?
- **Database**: Are queries optimized (no N+1 issues) and using necessary indexes?
- **Payload Size**: Is the API returning only the necessary data to reduce bandwidth?

### 📝 Documentation & Testing
- **API Spec**: Is the Swagger/OpenAPI documentation updated with these changes?
- **Unit Tests**: Are new endpoints covered by tests with at least 80% coverage?
- **Edge Cases**: Does the code handle "Murphy's Law" (e.g., empty payloads, invalid types)?
- **Comments**: Do comments explain why complex logic exists, not just what it does?

### 🧪 Testing (Specific)
- **Testability**: Is this testable?
  - Suggest specific test cases if none exist:
    - Happy path
    - Boundary values (min/max, empty, null)
    - Error conditions
    - Async cancellation (for streaming endpoints)

### 💎 Code Quality
- **Function Length**: Functions under 30 lines; extract helper functions if longer
- **Magic Numbers**: No magic numbers; all constants should be named
- **Type Hints**: No `Any` type unless truly needed; use `Any | None` only when necessary
- **PEP 8**: Follow style guide (max 88 chars, proper spacing, type annotations)

## Usage

When reviewing code, evaluate against each checklist item and provide:
1. **PASS** ✅ - Check passes, no action needed
2. **WARN** ⚠️ - Minor issue, suggest improvement
3. **FAIL** ❌ - Critical issue, must be fixed before merge

## Output Format

```markdown
### 🔒 Security
- Authentication: ✅ PASS
- Input Validation: ✅ PASS
- Secrets: ❌ FAIL - Found hardcoded token in config
- Data Leakage: ✅ PASS
- Injection: ✅ PASS

### 🏗️ Architecture & Design
- Layering: ✅ PASS
- RESTful Standards: ✅ PASS
- Consistency: ✅ PASS
- Versioning: ⚠️ WARN - Consider adding `/v1/` prefix

### 🚀 Performance & Efficiency
- Resource Management: ✅ PASS
- Database: ✅ PASS
- Payload Size: ✅ PASS

### 📝 Documentation & Testing
- API Spec: ✅ PASS
- Unit Tests: ✅ PASS (85% coverage)
- Edge Cases: ✅ PASS
- Comments: ⚠️ WARN - Add comment explaining complex logic

### 🧪 Testing
- Testability: ✅ PASS
  - Suggested test cases: N/A

### 💎 Code Quality
- Function Length: ✅ PASS
- Magic Numbers: ❌ FAIL - Rename `3` to `MAX_RETRIES`
- Type Hints: ⚠️ WARN - Consider removing `Any` type
- PEP 8: ✅ PASS

### Summary
**Result**: 3 issues found (2 fail, 2 warn)
**Status**: ❌ NOT APPROVED - Fix critical issues before merge
```

## Integration

This skill can be invoked when:
- Reviewing a pull request
- Auditing code before merge
- Conducting security audits
- Pre-merge quality checks
