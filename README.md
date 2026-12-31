# Bomberman DOM

An educational, real-time browser multiplayer game inspired by Bomberman, using DOM rendering and a WebSocket backend. The implementation exercises a custom JavaScript framework, shared grid state, player movement, bombs and power-ups.

## Gameplay

- WebSocket rooms and a waiting lobby.
- Grid-based movement, obstacles, bombs, explosions and power-ups.
- Shared player positions and game state, elimination notifications and win/lose states.
- Arrow-key movement and Space to place a bomb.

## Run locally

Requirements: a current Node.js release with npm, Python 3 (or another static server) and a JavaScript-enabled browser.

```bash
git clone https://github.com/oldvibe/bomberman-dom.git
cd bomberman-dom/backend
npm install
npm run dev
```

The WebSocket server listens on `localhost:8000`. In a second terminal, from the repository root:

```bash
python3 -m http.server 8080
```

Open <http://localhost:8080> in multiple browser windows to exercise room joining and multiplayer synchronization. The client is configured to connect to the local WebSocket endpoint.

## Architecture

```mermaid
flowchart LR
    Browser[Browser / custom DOM framework] <-->|WebSocket JSON events| Server[Node.js + ws]
    Server --> Rooms[Room and player state]
    Rooms --> Game[Grid, movement, bombs and power-ups]
```

| Path | Responsibility |
| --- | --- |
| [backend/app.js](backend/app.js) | HTTP/WebSocket server, rooms and message dispatch |
| [backend/moving.js](backend/moving.js) | Movement and shared game updates |
| [backend/src/](backend/src/) | Maps, game logic, player utilities |
| [framework/](framework/) | DOM abstraction, state and routing |
| [frontend/scripts/pages/](frontend/scripts/pages/) | Home, waiting room, game and fallback views |
| [frontend/styles/](frontend/styles/) and [frontend/assets/](frontend/assets/) | Presentation |

## Validation and scope

The backend's `test` npm script is a placeholder, not an automated test suite. Manually verify joining a room, movement in multiple clients, collision handling, bombs and elimination. The current server stores game state in memory and targets local development; it is not a production multiplayer service.

## Attribution

The previous project README references [yassinerahhaui/bomberman-dom](https://github.com/yassinerahhaui/bomberman-dom.git). This documentation preserves that project attribution and does not claim sole authorship. Bomberman is the inspiration for this educational implementation.

See the [repository contributor history](https://github.com/oldvibe/bomberman-dom/graphs/contributors) for individual team contributions.
