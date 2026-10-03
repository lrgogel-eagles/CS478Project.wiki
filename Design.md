# Design

## Component diagram

![Component diagram](uml/component.png)

Campaign Keeper has three main parts: a React web client, a Node.js/Express API server, and a PostgreSQL database.

In the client, every page (login, campaigns, character sheet, dice roller, GM dashboard) talks to the server through one API Client, so request code isn't copied across pages. The dice roller also uses a Socket Client so rolls can show up live.

On the server, every request goes through the router first. It checks the login token and then hands the request to the service for that part of the app: auth, campaigns, characters, content (quests, NPCs, notes, calendar) or dice. All of the services read and write through one Data Access component built on node-postgres, so they never touch SQL directly. When someone rolls, the Dice Service saves the roll and the Realtime Gateway (Socket.IO) sends it to everyone in that campaign.

Interfaces (circle = provided, half circle = required):

- **REST API `/api/*`** is provided by the server and required by the client's API Client. JSON over HTTP.
- **Live events (`roll:new`)** is provided by the server's Realtime Gateway and required by the client's Socket Client.
- **SQL** is provided by PostgreSQL and required by Data Access.

## Class diagram

![Class diagram](uml/class.png)

User and Campaign are linked through Membership, which stores the role (GM or player). That way the same person can run one campaign and play in another.

Characters, quests, NPCs, session notes, calendar events and the dice roll log all belong to one campaign. Those links are compositions (filled diamond) because none of them make sense without their campaign, and deleting a campaign deletes them too. A character owns its inventory items the same way. Quests and NPCs are many-to-many, since one NPC can show up in several quests.

A few methods worth pointing out:

- `Campaign.join(user, code)` checks the invite code and creates a PLAYER membership.
- `NPC.viewFor(member)` returns the NPC without `gmNotes` when the member is a player, so GM-only notes stay hidden.
- `DiceRoll.roll(expression)` parses something like `2d6+3`, rolls each die, and stores the individual results and the total.

Both diagrams are made with PlantUML. The source files are next to the images in the wiki repo's `uml/` folder.
