## UI mockups

These are mockups of the main pages we plan to build. They're rough, and the real pages will change once we start building them in React with Bootstrap. All the names, campaigns and rolls in them are made up.

### Login

![Login page](mockups/login.png)

This is the first page you see. It has a tab for logging in and a tab for signing up, and signing up asks for a display name, email and password. You don't need an invite code to make an account. You join a campaign after you log in.

### My campaigns

![My campaigns page](mockups/campaigns.png)

After logging in you land on a list of every campaign you're in. Each one shows your role, since the same person can be the GM in one campaign and a player in another. From here you can start a new campaign, which makes you its GM, or enter an invite code from a GM to join as a player. The "Coming up" box shows the next scheduled session from each campaign's calendar.

### Character sheet

![Character sheet page](mockups/character.png)

This is a player's own character in one campaign. Basic stats, ability scores and gold are on the left and the inventory is on the right. The same tabs run along the top of every campaign page, so you can get to the quests, NPCs, session notes, calendar and dice roller from any of them.

### Dice roller

![Dice roller page](mockups/dice.png)

You type a roll like `2d6+3` or click one of the dice buttons. The server rolls it, saves it, and sends it to everyone in the campaign over Socket.IO, so the roll feed on the right updates for the whole table without anyone refreshing. Your own rolls are highlighted in the feed.

### GM dashboard

![GM dashboard page](mockups/gm.png)

The GM sees this page in place of a character sheet. It has the quests and their status, the NPCs, the invite code, who has joined, the next sessions and the last session note. Clicking "New code" replaces the invite code, and the old one stops working.

The GM notes column only shows up for the GM. When a player opens the NPCs tab they get the same list without that column. That's what `NPC.viewFor` in the class diagram does.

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
