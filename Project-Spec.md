<html><head></head><body><h1>Technical Specification -- Flipper</h1>
<hr>
<h2>1. Vision</h2>
<p><strong>Flipper</strong> is a multiplayer virtual pinball game with a cyberpunk theme, built into a physical arcade cabinet. The goal is to deliver a modern arcade experience combining fighting game mechanics with classic pinball gameplay, offering both PvE and PvP modes.</p>
<hr>
<h2>2. Objectives and Scope</h2>
<h3>Objectives</h3>
<ol>
<li>Simulate a pinball table with realistic physics (ball, flippers, bounces, gravity)</li>
<li>Integrate 4 playable characters, each with an activatable buff and debuff</li>
<li>Synchronize 3 screens in real time via WebSocket</li>
<li>Allow control through both physical and virtual inputs (for the web version)</li>
<li>Implement immersive sound design</li>
<li>Integrate AI (analysis, assistance, taunts)</li>
<li>Offer a PvP mode with a room code system</li>
</ol>
<h3>Non-objectives</h3>
<ol>
<li>No online matchmaking</li>
<li>No custom table editor</li>
<li>No bot playing against the player</li>
</ol>
<h3>Personas</h3>
<p><strong>Lucas</strong>, 20, student -- he wants to try the cabinet with his friends locally, without reading a manual. He expects to be playing within 10 seconds of pressing the first button.</p>
<p><strong>Camille</strong>, 22, esport fan -- what she cares about is competition. She wants a fair fighting experience, lag-free, with the ability to easily start a match against her opponent.</p>
<hr>
<h2>3. Use Cases</h2>
<p>A series of anticipated use cases has been added and is available in the <code>/docs/use-cases</code> directory. The list is not exhaustive; future constraints related to technical specifications may arise. Additional cases will be added over time.</p>
<hr>
<h2>4. Technical Architecture</h2>
<p><strong>Data flow:</strong></p>
<ul>
<li>Physical inputs (flippers, ability buttons) are captured by the ESP32 and transmitted to the Raspberry Pi via Serial</li>
<li>The Node.js server handles game logic and broadcasts the state in real time to 3 screens via WebSocket</li>
<li>Each screen runs a Three.js/Cannon.js client that renders the scene based on its role (player view, playfield view)</li>
</ul>
<hr>
<h2>5. UML Diagrams</h2>
<p>Check UML folder on wiki</p>
<hr>
<h2>6. Tech Stack</h2>

Component | Technology | Justification
-- | -- | --
Rendering / Physics | Three.js (R3F) + Rapier.js | Deterministic physics simulation on the client side in real time
UI / Styling | TailwindCSS | Enables fast iteration on the cabinet interface and UI
Global State | Zustand | Simple synchronization without unnecessary re-renders
Typing | TypeScript | Static typing for code safety and readability
Frontend Framework | React | Clear separation between world rendering and UI overlay (scores, effects, player feedback)
Backend / Game Logic | Rust | Authoritative server (tick management) capable of running the simulation without jitter or pauses, with a performance advantage over other languages
IoT Protocol | MQTT | Lightweight publish/subscribe protocol for the ESP32
IoT / ESP32 | C++ | Speed and stability of C++ and its libraries
Real-time Frontend | WebSocket | Minimal transmission from server to renderer
Cache / Pub-Sub | Redis | Internal relay between simulation instances for 1v1 (multiplayer) and data caching
Persistence | PostgreSQL | Reliable storage for scores, games and competitive stats
Deployment / DevOps | Docker | Reproduce the full network stack locally, from the cabinet to the multiplayer server
CI/CD | GitHub Actions | Automated testing and deployment to ensure code quality and stability
Deployment / VPS | Google Cloud Platform (GCP) | Full control over deployments and available resources, easier scaling and multiplayer management
CDN / Bucket | S3 Storage / CDN | Hosting static assets (frontend build, textures, sounds) with CDN to reduce latency and improve multiplayer performance

## 9. Roadmap et questions ouvertes

| Phase       | Semaines | Objectif                                                   |
| ----------- | -------- | ---------------------------------------------------------- |
| CDC + Setup | S1-S2    | CDC validé,repos prêt, Game design                         |
| Testing     | S3-S4    | Flipper minimalist - MQTT / Websocket - Setup simu IoT     |
| Design      | S5-S6    | Setup Endpoint, Création des premier assets, UI backscreen |
| Integration | S7-S8    | Config DMD - Integration layout fliper - Setup IoT         |
| Integration | S9-S10   | Physics Flipper - Continuité IoT - test perf backend       |
| Integration | S11-S12  | Mech VS Fighting (combo, buff, malus,ect.), - Multiplayer  |
| Integration | S12-S14  | Thème cyberpunk, effets néons/particules, TTP optimisé     |
| Integration | S15-S16  | DMD virtuelle, Gameplay Desktop / mobile, IA(taunt)        |
| Release     | S17-S18  | Intégration finale, Polish, Debug, tag `v1.0.0`            |

<h3>Open Questions</h3>
<ul>
<li>[ ] How to display ability instructions without pulling the player out of the game?</li>
<li>[ ] Should there be an account/login system for PvP mode, or is a short enough room code sufficient?</li>
<li>[ ] WebSocket auth management / internal bridge to MQTT: custom or off-the-shelf?</li>
<li>[ ] How to handle multiplayer across the different screens?</li>
<li>[ ] Is the number of balls in a PvP game fixed at 3, or can the player choose at the start?</li>
<li>[ ] If both players end with the same amount of HP, do we accept a draw? Tiebreaker game?</li>
</ul>
<p>Maxime Bidan - Arnaud Fischer - Louis Dondey - Arthur Jenck - Alexis Gontier - v1.0.0 - 02/18/26</p></body></html>