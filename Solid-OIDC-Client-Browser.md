The `Session` class provides the functionality for handling authentication in browser-based applications that interact with Solid Pods using Solid OpenID Connect (Solid-OIDC) with DPoP-bound tokens.

## Overview

The Session class manages the entire authentication lifecycle:
- User login via their Identity Provider (IDP)
- Token management (access, refresh)
- Session state tracking
- (Un-)Authenticated HTTP requests
- Automatic token refresh
- Session expiration handling

## API Reference

### Constructor

```typescript
new Session(clientDetails?: ClientDetails, sessionOptions?: SessionOptions)
```

Creates a new session instance.

**Parameters:**
- `clientDetails`: (Optional) Configuration for the client application
- `sessionOptions`: (Optional) Options for session behavior

**Example:**
```typescript
const session = new Session({
  redirect_uris: ['https://app.example/callback'], // mandatory
  // if client profile document
  client_id: 'https://app.example/profile#app', // client_id that can be dereferenced to a client profile document
  // if dynamic registration
  client_name: 'My Application' // optional - see ClientDetails interface below for more details
}, {
  onSessionExpirationWarning: () => {
    console.warn('Your session is about to expire');
    // Show UI notification to user
  }
});
```

### Methods

#### `login(idp: string, redirect_uri: string): Promise<void>`

Initiates the login process by redirecting the user to their Identity Provider.

**Parameters:**
- `idp`: URL of the user's Identity Provider
- `redirect_uri`: URL where the user should be redirected after authentication

**Example:**
```typescript
// Redirect user to their IdP for authentication
await session.login('https://idp.example', 'https://app.example/callback');
```

**Note:**  
The `idp` paramter needs to match `issuer` attribute of the IPD's configuration.   
For example, for [solidcommunity.net](https://solidcommunity.net/.well-known/openid-configuration) `https://solidcommunity.net/` is correct. Note the trailing slash!  
This is the same as the `solid:oidcIssuer` value in WebId profiles. No issues to be expected here.    

#### `handleRedirectFromLogin(): Promise<void>`

Processes the authentication response after redirect from the Identity Provider.
In case the page reload was not actually a redirect, it tries to renew tokens using stored refresh tokens.
If that does not work either, the session remains unauthenticated.

**Example:**
```typescript
// On your callback/redirect page:
await session.handleRedirectFromLogin();
if (session.isActive) {
  // Authentication successful, 
} else {
  // unauthentication session
}
```

#### `logout(): Promise<void>`

Terminates the current session, clearing all tokens and session data.

**Example:**
```typescript
// Log the user out
await session.logout();
```

#### `authFetch(input: string | URL | Request, init?: RequestInit, dpopPayload?: any): Promise<Response>`

Makes an authenticated HTTP request with DPoP-bound tokens.
If the session is unauthenticated, a regular HTTP request is dispatched.

**Parameters:**
- `input`: URL or Request object to fetch
- `init`: Standard fetch RequestInit options
- `dpopPayload`: (Optional) Custom payload for the DPoP token

**Example:**
```typescript
// Basic authenticated GET request
const response = await session.authFetch('https://pod.example/private-resource');

// POST request with custom options
const postResponse = await session.authFetch('https://pod.example/resource', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ key: 'value' })
});
```

See also [Solid Requests](https://github.com/uvdsl/solid-requests) for get, post, put, delete on resources, and even to create resources with the correct LDP link header, and to create containers with the correct link header - for your convenience.

### Properties

#### `isActive: boolean` (readonly)

Indicates whether the session is currently active (authenticated).

**Example:**
```typescript
if (session.isActive) {
  // User is logged in
} else {
  // User is not logged in
}
```

#### `webId: string | undefined` (readonly)

Returns the WebID of the authenticated user, or undefined if not authenticated.

**Example:**
```typescript
console.log(`Logged in as: ${session.webId}`);
```

## Token Refresh and Session Management

The Session class automatically handles token refreshing and session timeout:

1. When a session is established, a timer is set:
   - Token refresh timer (~90 seconds before expiration)

2. The token refresh process attempts to use the refresh token to obtain new tokens without user interaction.

3. If token refresh fails, the `onSessionExpirationWarning` callback is triggered, allowing you to notify the user.

4. When the session expires, it is automatically deactivated.

## Interfaces

### ClientDetails

```typescript
export interface ClientDetails {
  redirect_uris: string[];
// either provide dereferencable client_id
  client_id?: string;
// or for dynamic registration, you can choose any or none of the following
  client_name?: string;
  client_uri?: string;
  logo_uri?: string;
  contacts?: string[];
  tos_uri?: string;
  policy_uri?: string;
  software_id?: string;
  software_version?: string;
}
```

### SessionOptions

```typescript
export interface SessionOptions {
  onSessionExpirationWarning: () => void;
}
```


## Advanced Usage

### Custom DPoP Payload

```typescript
const response = await session.authFetch('https://pod.example/resource', {
  method: 'POST',
  body: data
}, {
  // Custom DPoP payload
  htu: 'https://custom-uri.example',
  htm: 'PATCH',
  extraClaim: 'custom-value'
});
```

### Handling Session Expiration

```typescript
const session = new Session(clientDetails, {
  onSessionExpirationWarning: () => {
    // Show modal to user
    const userWantsToStay = confirm("Your session is about to expire. Stay logged in?");
    
    if (userWantsToStay) {
      // Trigger manual re-login
      performLogin();
    }
  }
});
```