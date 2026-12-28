# Cognito authentication

`POST /data/user/auth/cognito/{accessToken}` supports two operations, selected by the presence of the `X-Cognito-IDToken` header. Use the API key and host provided for your application.

## Resolve an existing TripGo account

Send a valid Cognito user access token in the URL and omit `X-Cognito-IDToken`. Neither an ID token nor a refresh token is required.

```http
POST /data/user/auth/cognito/ACCESS_TOKEN HTTP/1.1
X-TripGo-Key: YOUR_API_KEY
Accept: application/json
```

The access token must belong to the application's configured Cognito user pool and app client, have `token_use: access`, and be unexpired. The server validates its signature before resolving the linked account by its Cognito subject (`sub`).

A successful response is:

```json
{
  "changed": false,
  "userID": "TRIPGO_USER_ID",
  "newUser": false
}
```

`userToken` is absent or null. This operation does not create a TripGo account or session, merge accounts, or update stored Cognito credentials. A supplied TripGo `userToken` does not change which account is resolved.

If no linked TripGo account exists, the endpoint returns HTTP 404 with the error message `No TripGo account is linked to this Cognito user`. Disabled accounts are rejected. Register or link the account through the existing login flow before trying again.

Access tokens are credentials. Redact the token from request URLs in application logs and diagnostics.

## Register or log in

Include `X-Cognito-IDToken` to use the existing registration and login flow. `X-Cognito-RefreshToken` remains optional. Integrations that require `X-AbtCustomerId` must continue to provide it.

This flow can register or link accounts and returns the existing login response, including a TripGo `userToken`.

## Server configuration

Access-token-only resolution requires both `issuer` and `clientId` in the application's Cognito configuration. `issuer` is the trusted user pool issuer URL, for example `https://cognito-idp.REGION.amazonaws.com/USER_POOL_ID`; it is different from the hosted login `domain`. `clientId` must identify the app client used to issue the access token. Missing configuration is a server error. Existing login requests with an ID token do not require the new `issuer` setting.
