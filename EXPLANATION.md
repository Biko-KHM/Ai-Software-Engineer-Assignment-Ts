# EXPLANATION.md

## What was the bug?

The OAuth2 token refresh logic in `HttpClient.request()` failed to handle plain object tokens. The `TokenState` type allows `OAuth2Token | Record<string, unknown> | null`, but the refresh condition only checked for `null` or expired `OAuth2Token` instances, completely ignoring plain objects.

## Why did it happen?

The original condition was:
```typescript
if (!this.oauth2Token || 
    (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)) {
```

When `oauth2Token` was a plain object like `{ accessToken: "stale", expiresAt: 0 }`:
- `!this.oauth2Token` → `false` (object is truthy)
- `instanceof OAuth2Token` → `false` (plain objects aren't class instances)
- Overall condition → `false`, so no refresh occurred

This represents a common production bug when tokens are deserialized from APIs, databases, or JSON storage, returning plain objects instead of class instances.

## Why does your fix solve it?

The fix treats any non-`OAuth2Token` as invalid:
```typescript
if (!this.oauth2Token || 
    !(this.oauth2Token instanceof OAuth2Token) || 
    this.oauth2Token.expired) {
```

Now refresh happens for: `null` tokens, plain objects, or expired `OAuth2Token` instances. Only valid `OAuth2Token` instances are trusted for authentication.

## One realistic case / edge case your tests still don't cover

The tests don't cover scenarios where `refreshOAuth2()` itself fails due to network timeouts, rate limiting, or authentication server unavailability. Production systems would need retry logic and error handling around the refresh process.