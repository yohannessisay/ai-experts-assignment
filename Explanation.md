## What was the bug?
`Client.request(..., api=True)` did not refresh tokens when `oauth2_token` was a dictionary instead of an `OAuth2Token`.

## Why did it happen?
The refresh condition only handled two cases:
- token missing (`None`)
- token is an expired `OAuth2Token`

For a dict token, both checks were false, so refresh was skipped and no `Authorization` header was set.

## Why does your fix actually solve it?
The condition now refreshes when the token is:
- missing,
- not an `OAuth2Token`,
- or an expired `OAuth2Token`.

After refresh, the token is always a valid `OAuth2Token`, so the request includes a correct bearer header.

## What’s one realistic case / edge case your tests still don’t cover?
They do not cover refresh failures (for example, token endpoint/network errors). In a real client, that should be tested to ensure errors are surfaced predictably.
