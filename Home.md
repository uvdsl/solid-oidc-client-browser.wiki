# Welcome to `@uvdsl/solid-oidc-client-browser`

A library for implementing Solid OpenID Connect (Solid-OIDC) authentication in browser applications. This library handles the complete authentication lifecycle with automatic token refresh, DPoP-bound tokens, and support for both Single-Page Applications (SPAs) and Multi-Page Applications (MPAs).

## What is this library?

`@uvdsl/solid-oidc-client-browser` provides a simple yet powerful `Session` class that manages:

- ✅ User authentication via Solid Identity Providers
- ✅ Automatic token refresh using Web Workers (even in inactive tabs!)
- ✅ DPoP-bound access tokens for enhanced security
- ✅ Session restoration across page reloads
- ✅ Authenticated HTTP requests with `authFetch`

## Quick Start

```bash
npm install @uvdsl/solid-oidc-client-browser
```

```typescript
import { Session } from '@uvdsl/solid-oidc-client-browser';

// Create a session
const session = new Session({
  client_id: 'https://app.example/profile#app'
});

// Try to restore a previous session
// either by handling redirect after login
await session.handleRedirectFromLogin();
// or by trying to restore the session
await session.restore();

if (session.isActive) {
  console.log(`Welcome back, ${session.webId}!`);
} else {
  // Redirect to login
  await session.login('https://solidcommunity.net/', window.location.href);
}

// Make authenticated requests
const response = await session.authFetch('https://pod.example/private-resource');
```

## Documentation

### 📚 [API Reference](./API-Reference)
Complete documentation of the `Session` class, including all methods, properties, and interfaces. Learn about:
- Constructor options and client details
- Authentication methods (`login`, `logout`, `restore`)
- Making authenticated requests with `authFetch`
- Token refresh and session management
- Advanced usage patterns

### 💡 [Usage Examples](./Usage-Examples)
Examples showing how to integrate the library in different scenarios:
- Simple HTML pages with vanilla JavaScript
- Multi-Page Applications (MPAs)
- Single-Page Applications (SPAs) with frameworks like Vue

### 🛠️ [Development Hints](./Development-Hints)
Common setup issues and their solutions, including:
- **Web Worker URL Not Found**: How to configure your build tool (Vite, Webpack, Stencil) to properly load the refresh worker during development
- **RFC 9207**: If you encounter an error along the lines of `Error: RFC 9207 - iss !== idp - null !== https://yourPodServerOrSimilar.org`, then please note the [Security Considerations](#Security) and see [#12](https://github.com/uvdsl/solid-oidc-client-browser/issues/12).

## Key Features

### Two Library Versions

- **`web` (default)**: Full-featured version with automatic token refresh via Web Worker. Perfect for SPAs and MPAs.
- **`core`**: Lightweight version without automatic refresh. Ideal for browser extensions and custom implementations.

### Framework Support

Works seamlessly with all major frameworks:
- React, Vue, Svelte, Angular
- Vanilla JavaScript
- Any modern build tool (Vite, Webpack, Rollup, Parcel)

### Security

- Implements DPoP (Demonstrating Proof-of-Possession) for token binding
- Secure token storage
- Automatic token refresh
- PKCE flow for public clients
- Strict enforcement of RFC 9207

Note: This library strictly enforces the presence of the `iss` (issuer) parameter in the authorization response, as defined by [RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207). If an Identity Provider does not return this parameter alongside the authorization code, the client will reject the response. The strict enforcement policy in this library is intentionally designed to encourage server implementers across the ecosystem to adopt this security-critical control (see also [#12](https://github.com/uvdsl/solid-oidc-client-browser/issues/12) and [solid/solid-oidc#243](https://github.com/solid/solid-oidc/pull/243)). The following servers are known to implement RFC 9207: Community Solid Server (CSS) and Pivot, Node Solid Server (NSS) (as of v6), Enterprise Solid Server (ESS), TrinPod, and the PHP Solid Servers.

## Getting Help

- **Issues**: Found a bug or have a feature request? [Open an issue](../issues)
- **Discussions**: Questions or want to share how you're using the library? [Start a discussion](../discussions)
- **API Docs**: Detailed API documentation is available in the [API Reference](./API-Reference)

## Project Links

- 🔗 [GitHub repository](https://github.com/uvdsl/solid-oidc-client-browser)
- 📦 [npm package](https://www.npmjs.com/package/@uvdsl/solid-oidc-client-browser)
- 🌐 [Solid Project](https://solidproject.org/)


## Related Libraries

- **[@uvdsl/solid-requests](https://github.com/uvdsl/solid-requests)**: Higher-level utilities for working with Solid resources (GET, POST, PUT, DELETE with proper LDP headers)

---

Ready to get started? Check out the [Usage Examples](./Usage-Examples) to see the library in action, or dive into the [API Reference](./API-Reference) for complete documentation.