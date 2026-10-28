Routes the Phase I pages call. They're all under `/api` and take and return JSON. Errors come back as `{ "error": "..." }` with one of the status codes in the tables. `GET /api/health` returns `{ "status": "ok" }` and doesn't need a token.

## Login

Sign up and log in both return a token (JWT). Send it on every other request as `Authorization: Bearer <token>`. Without a valid token those routes return 401. To log out, the client throws the token away.

| Method | Path | Send | Success | Errors |
|---|---|---|---|---|
| POST | `/api/auth/register` | `{ email, password, displayName }` | 201 `{ user, token }` | 400 missing field, 409 email already used |
| POST | `/api/auth/login` | `{ email, password }` | 200 `{ user, token }` | 400 missing field, 401 wrong email or password |
| GET | `/api/me` | | 200 `{ user }` | 401 |

A `user` is `{ id, email, displayName, createdAt }`. Display names are 1 to 40 characters.

## Campaigns

| Method | Path | Send | Success | Errors |
|---|---|---|---|---|
| GET | `/api/campaigns` | | 200 list of your campaigns, each with your `role` | |
| POST | `/api/campaigns` | `{ name, description }` | 201 `{ campaign, role: "GM" }` | 400 missing or too long name |
| POST | `/api/campaigns/join` | `{ inviteCode }` | 201 `{ campaign, role: "PLAYER" }` | 404 unknown code, 409 already a member |
| GET | `/api/campaigns/:id` | | 200 `{ campaign, role }` | 403 not a member, 404 no such campaign |
| POST | `/api/campaigns/:id/invite-code` | | 200 `{ campaign }` with a new code | 403 not the GM |

A `campaign` is `{ id, name, description, inviteCode, createdAt }`. Names are 1 to 80 characters and the description is optional, up to 2000. The server makes the invite code (the seed campaign's is `KEEP42`) and tries a new one if it's taken. Only the GM can replace it, and the old code stops working.

## Dice

| Method | Path | Send | Success | Errors |
|---|---|---|---|---|
| POST | `/api/campaigns/:id/rolls` | `{ expression }` | 201 `roll` | 400 bad notation or over 100 dice, 403 not a member |
| GET | `/api/campaigns/:id/rolls?limit=20` | | 200 list of rolls, newest first | 400 limit outside 1 to 100, 403 not a member |

An expression looks like `2d6+3` or `1d20-1`: up to 100 dice of d4, d6, d8, d10, d12, d20 or d100, plus an optional modifier. A `roll` is `{ id, campaignId, userId, displayName, expression, results, modifier, total, rolledAt }`, and `results` has each die.
