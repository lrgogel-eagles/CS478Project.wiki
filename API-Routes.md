Every route the server has. They're all under `/api` and take and return JSON unless a row says otherwise. Errors come back as `{ "error": "..." }` with one of the status codes in the tables.

The Who column says who can call a route:

- Anyone: no token needed.
- Logged in: needs a token. Without a valid one the route returns 401.
- Member: logged in and in the campaign, as the GM or a player.
- GM: logged in and the campaign's GM. Players get 403.
- Owner or GM: the player who owns the character, or the GM. Other players get 403.

Every route under `/api/campaigns/:id` also returns 403 if you aren't in the campaign and 404 if it doesn't exist. The tables leave those two out, along with 401. A body that isn't valid JSON gets 400, a body over the size limit gets 413, and an `/api` path that doesn't exist gets 404.

## Login

Sign up and log in both return a token (JWT). Send it on every other request as `Authorization: Bearer <token>`. To log out, the client throws the token away.

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/health` | Anyone | | 200 `{ status: "ok" }` | |
| POST | `/api/auth/register` | Anyone | `{ email, password, displayName }` | 201 `{ user, token }` | 400 missing or bad field, 409 email already used |
| POST | `/api/auth/login` | Anyone | `{ email, password }` | 200 `{ user, token }` | 400 missing field, 401 wrong email or password |
| GET | `/api/me` | Logged in | | 200 `{ user }` | |

A `user` is `{ id, email, displayName, createdAt }`. Emails are up to 254 characters, passwords 6 to 72 and display names 1 to 40.

## Campaigns

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns` | Logged in | | 200 list of your campaigns, each with your `role` | |
| POST | `/api/campaigns` | Logged in | `{ name, description, gameSystem }` | 201 `{ campaign, role: "GM" }` | 400 missing name or bad field |
| POST | `/api/campaigns/join` | Logged in | `{ inviteCode }` | 201 `{ campaign, role: "PLAYER" }` | 400 missing code, 404 unknown code, 409 already a member |
| GET | `/api/campaigns/:id` | Member | | 200 `{ campaign, role }` | |
| POST | `/api/campaigns/:id/invite-code` | GM | | 200 `{ campaign }` with a new code | |
| GET | `/api/campaigns/:id/export` | GM | | 200 campaign file, sent as a download | |
| POST | `/api/campaigns/import` | Logged in | campaign file | 201 `{ campaign, role: "GM" }` | 400 not a campaign file or bad field, 413 over 25 MB |

A `campaign` is `{ id, name, description, gameSystem, inviteCode, sessionStatus, sessionNumber, createdAt }`. Names are 1 to 80 characters. The description (up to 2000) and game system (up to 60) are optional. The server makes the invite code and tries a new one if it's taken. Codes are matched in capitals, so `keep42` works too. Only the GM can replace the code, and the old one stops working.

The campaign file is `{ format: "campaign-keeper-campaign", version: 1, exportedAt, campaign }`. `campaign` holds the name, description, game system, session number, characters with their items and portraits, NPCs, quests with their linked NPCs, notes and events. Importing makes a new campaign with you as the GM, a new invite code and no other members, and you own every character in it. On the campaigns page this is "Restore a saved campaign". `demo-campaigns` in the repo has a file to try.

## Session and party

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/members` | Member | | 200 list of members, GM first | |
| DELETE | `/api/campaigns/:id/members/:userId` | GM | | 204 | 400 removing the GM, 404 not in the campaign |
| PUT | `/api/campaigns/:id/ready` | Member (players only) | `{ ready }` | 200 `{ isReady }` | 400 you're the GM or `ready` isn't true or false, 409 session already started |
| PUT | `/api/campaigns/:id/session` | GM | `{ status }` | 200 `{ campaign }` | 400 bad status, 409 a player isn't ready |
| GET | `/api/campaigns/:id/activity?limit=50` | Member | | 200 list of activity, newest first | 400 limit outside 1 to 200 |

A member is `{ userId, displayName, role, isReady, joinedAt }`. Removing a player takes them out of the campaign, and any open live connection they have gets `campaign:removed`.

`sessionStatus` is `LOBBY` before the first session, `ACTIVE` while one runs and `ENDED` after. The GM sends `{ status: "ACTIVE" }` to start a session, which adds one to `sessionNumber`, and `{ status: "ENDED" }` to end it. `LOBBY` is also accepted. A session can only start once every player is ready, and the 409 names who isn't. Ending a session sets everyone back to not ready.

An activity entry is `{ id, campaignId, userId, displayName, kind, message, isGmOnly, createdAt }`. The server writes one when:

- someone joins, gets removed, or marks themselves ready or not ready
- a session starts or ends
- a campaign is imported
- a character is made, imported or has its hit points changed
- the GM adds a quest, NPC, note or event, or changes a quest's status

Entries about GM-only quests, notes and events are GM-only too, and players don't get them.

## Dice

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| POST | `/api/campaigns/:id/rolls` | Member | `{ expression }` | 201 `roll` | 400 bad notation |
| GET | `/api/campaigns/:id/rolls?limit=20` | Member | | 200 list of rolls, newest first | 400 limit outside 1 to 100 |
| POST | `/api/dice/roll` | Logged in | `{ expression }` | 200 `{ expression, results, modifier, total }` | 400 bad notation |

An expression looks like `2d6+3` or `1d20-1`: 1 to 100 dice of d4, d6, d8, d10, d12, d20 or d100, plus an optional modifier from -10000 to +10000. A `roll` is `{ id, campaignId, userId, displayName, expression, results, modifier, total, rolledAt }`, and `results` has each die. Campaign rolls are saved and sent to everyone watching the campaign. `/api/dice/roll` is a quick roll outside any campaign, and the server doesn't save it.

## Characters

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/characters` | Member | | 200 list of characters, by name | |
| POST | `/api/campaigns/:id/characters` | Member | any sheet fields, with `name` | 201 `character` | 400 missing name or bad field |
| GET | `/api/campaigns/:id/characters/:characterId` | Member | | 200 `character` | 404 no such character |
| PATCH | `/api/campaigns/:id/characters/:characterId` | Owner or GM | any sheet fields | 200 `character` | 400 no fields or bad field, 404 no such character |
| DELETE | `/api/campaigns/:id/characters/:characterId` | Owner or GM | | 204 | 404 no such character |
| POST | `/api/campaigns/:id/characters/:characterId/hit-points` | Owner or GM | `{ action, amount }` | 200 `character` | 400 bad action or amount, 404 no such character |
| GET | `/api/campaigns/:id/characters/:characterId/portrait` | Member | | 200 the image | 404 no such character or no portrait |
| PUT | `/api/campaigns/:id/characters/:characterId/portrait` | Owner or GM | the image bytes, with `Content-Type: image/png`, `image/jpeg` or `image/webp` | 200 `character` | 400 not a PNG, JPEG or WebP, 404 no such character, 413 over 1 MB |
| DELETE | `/api/campaigns/:id/characters/:characterId/portrait` | Owner or GM | | 204 | 404 no such character |
| GET | `/api/campaigns/:id/characters/:characterId/export` | Member | | 200 character file, sent as a download | 404 no such character |
| POST | `/api/campaigns/:id/characters/import` | Member | character file | 201 `character` | 400 not a character file or bad field, 413 over 2 MB |

A `character` is `{ id, campaignId, ownerId, name, race, charClass, level, hitPoints, maxHitPoints, tempHitPoints, armorClass, speed, abilityScores, gold, background, alignment, features, description, portraitUpdatedAt, updatedAt }`. Whoever creates or imports a character owns it. `portraitUpdatedAt` is null when there's no portrait.

| Field | Limits |
|---|---|
| `name` | required, up to 60 characters |
| `race`, `charClass` | up to 40 characters |
| `background` | up to 60 characters |
| `alignment` | up to 30 characters |
| `features`, `description` | up to 5000 characters |
| `level` | 1 to 20 |
| `hitPoints` | -999 to 9999 |
| `maxHitPoints`, `tempHitPoints` | 0 to 9999 |
| `armorClass` | 0 to 50 |
| `speed` | 0 to 200 feet |
| `gold` | 0 to 2147483647 |
| `abilityScores` | all six of `str`, `dex`, `con`, `int`, `wis` and `cha`, each 1 to 30 |

A new character with only a name starts at level 1 with 10 in every ability. Any field not in the table gets a 400.

The hit point `action` is `damage`, `heal`, `temp` or `set`, and `amount` is 0 to 9999. Damage comes off temporary hit points first and stops at 0. `temp` replaces the temporary hit points. Healing and `set` stop at `maxHitPoints` when the character has one.

The character file is `{ format: "campaign-keeper-character", version: 1, exportedAt, character }` with the sheet, items and portrait. `demo-characters` in the repo has one to try.

## Inventory

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/characters/:characterId/items` | Member | | 200 list of items, by name | 404 no such character |
| POST | `/api/campaigns/:id/characters/:characterId/items` | Owner or GM | `{ name, quantity, weight }` | 201 `item` | 400 missing name or bad field, 404 no such character |
| PATCH | `/api/campaigns/:id/characters/:characterId/items/:itemId` | Owner or GM | any of the fields above | 200 `item` | 400 no fields or bad field, 404 no such character or item |
| DELETE | `/api/campaigns/:id/characters/:characterId/items/:itemId` | Owner or GM | | 204 | 404 no such character or item |

An `item` is `{ id, characterId, name, quantity, weight, updatedAt }`. Names are 1 to 80 characters, quantity 0 to 999999, and weight is in pounds from 0 to 99999.99, rounded to two decimals.

## Quests

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/quests` | Member | | 200 list of quests, in progress first | |
| POST | `/api/campaigns/:id/quests` | GM | `{ title, description, status, reward, isGmOnly, npcIds }` | 201 `quest` | 400 missing title, bad field or an NPC from another campaign |
| GET | `/api/campaigns/:id/quests/:questId` | Member | | 200 `quest` | 404 no such quest |
| PATCH | `/api/campaigns/:id/quests/:questId` | GM | any of the fields above | 200 `quest` | 400 no fields, bad field or an NPC from another campaign, 404 no such quest |
| DELETE | `/api/campaigns/:id/quests/:questId` | GM | | 204 | 404 no such quest |

A `quest` is `{ id, campaignId, title, description, status, reward, isGmOnly, npcIds, updatedAt }`. `status` is `OPEN`, `ACTIVE`, `COMPLETED` or `FAILED`, and the list comes back in the order `ACTIVE`, `OPEN`, `COMPLETED`, `FAILED`, then by title. Titles are 1 to 120 characters, the reward up to 200 and the description up to 5000. Players don't see GM-only quests in the list, and opening one gives them a 404.

`npcIds` is how quests link to NPCs. It takes up to 50 NPC ids from the same campaign, and sending it on a PATCH replaces the whole list. Deleting an NPC takes it off every quest it was linked to.

## NPCs

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/npcs` | Member | | 200 list of NPCs, by name | |
| POST | `/api/campaigns/:id/npcs` | GM | `{ name, description, location, gmNotes }` | 201 `npc` | 400 missing name or bad field |
| GET | `/api/campaigns/:id/npcs/:npcId` | Member | | 200 `npc` | 404 no such NPC |
| PATCH | `/api/campaigns/:id/npcs/:npcId` | GM | any of the fields above | 200 `npc` | 400 no fields or bad field, 404 no such NPC |
| DELETE | `/api/campaigns/:id/npcs/:npcId` | GM | | 204 | 404 no such NPC |

An `npc` is `{ id, campaignId, name, description, location, gmNotes, updatedAt }`. Names are 1 to 80 characters, the location up to 120, and the description and GM notes up to 5000 each. Players get the same NPCs without `gmNotes`.

## Session notes

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/notes` | Member | | 200 list of notes, newest session first | |
| POST | `/api/campaigns/:id/notes` | GM | `{ title, body, sessionDate, isGmOnly }` | 201 `note` | 400 missing title or date or bad field |
| GET | `/api/campaigns/:id/notes/:noteId` | Member | | 200 `note` | 404 no such note |
| PATCH | `/api/campaigns/:id/notes/:noteId` | GM | any of the fields above | 200 `note` | 400 no fields or bad field, 404 no such note |
| DELETE | `/api/campaigns/:id/notes/:noteId` | GM | | 204 | 404 no such note |

A `note` is `{ id, campaignId, authorId, title, body, sessionDate, isGmOnly, updatedAt }`. Titles are 1 to 120 characters, the body is optional and up to 20000, and `sessionDate` is a date written like `2026-11-06`. `isGmOnly` defaults to false. Players don't see GM-only notes in the list, and opening one gives them a 404.

## Calendar

| Method | Path | Who | Send | Success | Errors |
|---|---|---|---|---|---|
| GET | `/api/campaigns/:id/events?from=2026-11-18T00:00:00Z` | Member | | 200 list of events, soonest first | 400 bad `from` |
| POST | `/api/campaigns/:id/events` | GM | `{ title, description, startsAt, endsAt, isGmOnly }` | 201 `event` | 400 missing field, bad field or an end before the start |
| GET | `/api/campaigns/:id/events/:eventId` | Member | | 200 `event` | 404 no such event |
| PATCH | `/api/campaigns/:id/events/:eventId` | GM | any of the fields above | 200 `event` | 400 no fields, bad field or an end before the start, 404 no such event |
| DELETE | `/api/campaigns/:id/events/:eventId` | GM | | 204 | 404 no such event |

An `event` is `{ id, campaignId, title, description, startsAt, endsAt, isGmOnly, updatedAt }`. `startsAt` and `endsAt` are ISO date-times with a time zone, like `2026-11-20T19:00:00Z`, and the end has to come after the start. Titles are 1 to 120 characters and the description up to 2000. `from` is optional and leaves out events that ended before it. Players don't see GM-only events, and opening one gives them a 404.

## Live updates

The server runs Socket.IO on the same port. The Vite dev server passes `/socket.io` through to it.

1. Connect with the token: `io({ auth: { token } })`. A bad token fails with "You need to log in".
2. Emit `campaign:watch` with the campaign id (a number) and an acknowledgement callback. It answers `{ ok: true }`, or `{ ok: false, error }` if you aren't in the campaign.
3. Emit `campaign:unwatch` with the id to stop.

| Event | Payload | When |
|---|---|---|
| `roll:new` | `roll` | Someone in the campaign rolls dice |
| `campaign:changed` | `{ campaignId, area }` | Someone joins, or a POST, PUT, PATCH or DELETE under `/api/campaigns/:id` succeeds |
| `campaign:removed` | `{ campaignId }` | The GM removes you from the campaign |

`area` is the first part of the path after the campaign id, like `characters`, `quests`, `members` or `session`. The client fetches that part again when it sees the event. `campaign:changed` goes to everyone watching, including whoever made the change.

## Demo data

To fill an empty database with sample accounts, run this after `npm run db:migrate --prefix server`:

```
npm run db:seed --prefix server
```

It adds the campaign The Sunken Keep (invite code `KEEP42`) with two characters, three session notes and a few dice rolls. All three accounts use the password `demo1234`:

| Email | Name | Role |
|---|---|---|
| `gm@example.com` | Mira | GM |
| `thorne@example.com` | Sam | player, plays Thorne |
| `pip@example.com` | Alex | player, plays Pip |

The seed refuses to run if the database already has users.

The Shattered Crown is a second, larger campaign. Log in, then use "Restore a saved campaign" on the campaigns page with `demo-campaigns/The-Shattered-Crown.campaign.json`. You become its GM. A sample character to import is in `demo-characters`.
