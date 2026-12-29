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

### Cognito options and NEC

Cognito authentication and NEC ticket generation are configured independently. Enabling Cognito does not enable NEC. Set `app-config.nec-enabled: true` for NEC applications; this selects the NEC ticket generator and requires `X-AbtCustomerId` during ID-token login, independently of metadata synchronization.

```yaml
app-config:
  nec-enabled: false
  cognito:
    issuer: https://cognito-idp.REGION.amazonaws.com/USER_POOL_ID
    client-id: APP_CLIENT_ID
    domain: https://LOGIN_DOMAIN
    options:
      minimize-private-info: true
      user-info-enabled: true
      sync-user-id-enabled: false
      refresh-tokens-enabled: false
```

| Option | When omitted | Behavior |
| --- | --- | --- |
| `minimize-private-info` | `true` | Limits copied personal data; email remains available. |
| `user-info-enabled` | `false` | Enriches signup data during ID-token login using `/oauth2/userInfo`, provided the access token includes `openid`. Returned attributes depend on scopes and app-client read permissions. |
| `sync-user-id-enabled` | Enabled when `region` and `metadata-user-id` are configured | Reads/writes the TripGo user ID attribute with `GetUser` / `UpdateUserAttributes`. Requires the token scope `aws.cognito.signin.user.admin` and the appropriate attribute permissions. |
| `refresh-tokens-enabled` | `true` | Permits refreshing stored tokens when they expire and a refresh token is available. If disabled, expired tokens require login again. |

Options use nullable booleans so missing values can be inherited while explicit `false` values override parent settings. The flags permit operations; they do not grant Cognito permissions. Disabled operations are skipped, and scope checks avoid calls for tokens lacking the required scope. Failures of optional profile enrichment and user-ID synchronization do not fail an otherwise valid login. Authentication validation remains mandatory.

Profile enrichment feeds the existing signup flow: it does not introduce a general overwrite of existing account profile fields. The access-token-only resolution path remains read-only and does not perform profile enrichment or metadata synchronization.

Before deployment, migrate NEC apps (or their shared configuration parent) to `nec-enabled: true`. Move `cognito.minimize-private-info` to `cognito.options.minimize-private-info`; the old location is no longer read. Existing apps that configured it as `true` retain that behavior through the default even before moving it. Other operation defaults retain the preceding behavior, including metadata synchronization based on the presence of its configuration.
