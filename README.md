# PLAYZONE Multiplayer

This build adds **real-time room chat** using Socket.IO. Anyone visiting the same deployed server can join a room and exchange messages live.

## Run it
1. Install Node.js 18 or newer.
2. Extract this project.
3. In the project folder run:
   ```bash
   npm install
   npm start
   ```
4. Open `http://localhost:3000`.

To test with another phone/computer on the same Wi-Fi, open `http://YOUR_COMPUTER_LOCAL_IP:3000` on that device. Both devices must be on the same network and firewall must allow the port.

## Make it public
Deploy this Node.js project to a host that supports long-lived WebSocket connections (for example, a Node app host). Set the start command to `npm start`, then share the HTTPS URL. A static HTML host alone will not run the multiplayer server.

## What is genuinely multiplayer now?
- Real-time chat across connected browsers/devices
- Shared chat rooms: General, Minecraft, Fortnite, Roblox, Looking for a team
- Server-side message length limit and basic rate limiting
- Room join/leave notices

## Still needed before a public launch
This is an early multiplayer starter, not a complete safe social network. Add account authentication, persistent database storage, report/block/mute, moderator dashboard and review queue, stronger spam/content moderation, privacy controls, backups, and monitoring. Nicknames are not verified identities. Do not use this starter to collect sensitive personal information. Never ask players to share passwords, home addresses, school details, or private contact information.
