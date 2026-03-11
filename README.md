# AI Software Engineer Assignment - TypeScript Solution

**Author:** bikilakeneni32@gmail.com

This repository contains my completed solution for the AI Software Engineer assignment. I successfully identified and fixed a critical OAuth2 token refresh bug while setting up a robust CI/CD pipeline with Docker.

## Quick Start

### Running Tests Locally

```bash
# Install dependencies
npm install

# Run the test suite
npm test

# Run tests in development mode
npm run dev
```

### Running Tests with Docker

```bash
# Build the Docker image
docker build -t ai-assignment .

# Run tests in Docker
docker run ai-assignment
```

## My Solution Overview

I approached this assignment systematically, focusing on identifying the bug through multiple engineering methods and implementing a minimal, production-ready fix.

### Bug Discovery and Analysis

The bug was discoverable through careful code review. The original code contained a helpful comment that pointed directly to the issue:

```typescript
// BUG: truthiness + instanceof check misses the "plain object" token case.
```

This immediately highlighted that the OAuth2 token refresh logic had a flaw in handling different token types.

### The Problem I Found

The `HttpClient.request()` method had faulty refresh logic. While the `TokenState` type allows three formats:
- `OAuth2Token` (class instance)
- `Record<string, unknown>` (plain object)
- `null`

The original refresh condition only handled two scenarios:
```typescript
if (!this.oauth2Token || 
    (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)) {
  this.refreshOAuth2();
}
```

This completely ignored plain object tokens, which are common when tokens come from APIs, databases, or JSON deserialization.

### My Solution

I implemented a minimal fix that treats any non-`OAuth2Token` as invalid:

```typescript
// My fix - added one condition to handle plain objects
if (!this.oauth2Token || 
    !(this.oauth2Token instanceof OAuth2Token) || 
    this.oauth2Token.expired) {
  this.refreshOAuth2();
}
```

This change required modifying only one line while solving the core authentication issue.

### Why This Fix Works

My solution now properly handles all token states:

| Token State | My Logic | Result |
|-------------|----------|---------|
| `null` | First condition triggers | ✅ Refresh |
| Plain object | Second condition triggers | ✅ Refresh |
| Expired OAuth2Token | Third condition triggers | ✅ Refresh |
| Valid OAuth2Token | All conditions false | ✅ Use existing |

## Technical Implementation Details

### Docker Configuration
I created a production-ready Dockerfile that:
- Uses Node.js 18 Alpine for lightweight deployment
- Installs dependencies via `npm install`
- Runs tests automatically with `CMD ["npm", "test"]`
- Works in clean CI environments without manual intervention

### Dependency Management
I pinned all dependency versions to exact numbers (no ^ or ~):
- `typescript: 5.3.3`
- `vitest: 1.2.0`
- `@types/node: 20.11.0`

I excluded lock files from version control as required.

### Code Quality
I improved the code comments to be more explanatory:
```typescript
// We need to refresh the token in three scenarios:
// 1. No token exists (null)
// 2. Token is a plain object (not a proper OAuth2Token instance)
// 3. Token is an OAuth2Token but has expired
```

## Project Structure

```
├── src/
│   ├── httpClient.ts    # Fixed OAuth2 refresh logic here
│   └── tokens.ts        # OAuth2Token class definition
├── tests/
│   └── httpClient.test.ts # All tests now pass
├── Dockerfile           # CI-ready container
├── package.json         # Pinned dependencies
├── EXPLANATION.md       # Detailed technical analysis
└── README.md           # This documentation
```

## Test Results

All tests now pass successfully:
- ✅ `api=true sets Authorization header when token is valid`
- ✅ `api=true refreshes when token is missing`
- ✅ `api=true refreshes when token is a plain object` (previously failing)

## Engineering Approach

I followed these principles throughout the solution:
- **Systematic Debugging**: Used code review, testing, and type analysis
- **Minimal Changes**: Fixed the core issue without unnecessary refactoring
- **Production Readiness**: Ensured the solution works in real-world scenarios
- **Clear Documentation**: Made the code and process understandable for team collaboration

## Real-World Impact

This bug fix addresses a common production issue where authentication systems must handle tokens from various sources (REST APIs, databases, Redis caches) that return plain JavaScript objects rather than class instances during serialization/deserialization processes.

The solution ensures robust authentication regardless of how tokens are stored or retrieved in distributed systems.

---

*This solution demonstrates my ability to systematically identify bugs, implement minimal fixes, and create production-ready deployment configurations while maintaining clear technical communication.*