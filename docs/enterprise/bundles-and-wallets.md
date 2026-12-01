# Bundles and wallets

A bundle defines shared wallet information, including its name, description and transport benefits. A wallet assignment records the user's selected bundle, applicable dates and balance. Duration options belong to the shared bundle definition.

## Shared definitions

Bundle detail responses and the wallets embedded in `GET data/user/` read shared information from the current bundle definition. Editing a bundle's name, description or transport modes therefore affects existing assignments, without reassigning those wallets. The assignment's IDs, dates and funds are retained.

Existing duration-based wallets remain supported. If a shared definition is missing, the user profile still returns the assignment and its funds, subject to the account's balance visibility setting; its name and description may be absent, and `transportModes` is empty.

## Response fields

Bundle and wallet responses no longer include these fields:

| Removed field | Client action |
| --- | --- |
| `status` | Stop filtering or displaying bundle state using this field. |
| `subscriptionFee` | Stop using this field for price displays or to infer whether a wallet is free or pay-as-you-go. An absent fee is not a zero fee. |
| `subscriptionDurationInDays` | For assigned wallets, use the available `currentBillingCycle.appliedTimestamp` and `currentBillingCycle.expirationTimestamp` for their actual dates. Do not derive expiry from an option ID. |

These changes apply to `GET data/bundle/`, `GET data/bundle/{id}` and bundle objects embedded in user profile responses. No replacement price or status field is introduced by this change. Duration fees remain part of administrative bundle configuration.

## Bundle and assignment IDs

Treat IDs as opaque strings. `GET data/bundle/` returns one entry per duration option when a bundle has durations. Newly created options can have IDs such as `DURATION#<uuid>`; existing legacy IDs remain valid. A bundle with no durations can appear under its template ID. Recurrences are not listed as separate duration options.

Pass a returned ID unchanged to `GET data/bundle/{id}`, encoding it as a URL path segment. For example:

```text
GET data/bundle/DURATION%2311111111-2222-4333-8444-555555555555
```

The detail endpoint accepts template IDs, duration IDs and existing legacy variant IDs. Do not construct IDs from a template ID and a number of days, or infer a template ID by stripping a suffix.

In user profile wallets, `walletId` identifies the assignment's balance, while `id` identifies its selected bundle. Multiple assignments may share a bundle ID. Existing assignment IDs are preserved rather than replaced with the shared template ID. When requesting a template's details for a user with a current assignment, the response can identify that assignment's selected bundle.
