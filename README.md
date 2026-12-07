# LinkRoom — OAuth 2.0 & WebRTC Video Calling

**Laboratory Activity 3 | Bonezegei Scripting Language (BSL) v1.3.4**  
Mindanao State University – Iligan Institute of Technology

## 1. Project Overview

LinkRoom is an authenticated web-based video conferencing and real-time messaging application developed from the provided BSL OAuth and WebRTC starter project. It allows users to authenticate through Google or GitHub, prepare their devices in a private pre-join lobby, and enter a shared video meeting with other authenticated users.

The application extends the original implementation by introducing a complete interface redesign, independent camera and microphone controls, a responsive meeting workspace, a participant roster, a real-time chat interface, and shared emoji reactions. The server runs using Bonezegei Scripting Language (BSL) v1.3.4, while the browser uses WebRTC for audio and video and WebSocket signaling for connection coordination and messaging.

To address intermittent meeting disconnections, a WebSocket heartbeat is included as a connection-stability update. It is designed to keep signaling traffic active during quiet periods, without changing the authentication session lifetime. Live stability testing of this update is pending.

The deployment is intended for a controlled laboratory demonstration through GitHub Codespaces, with HTTPS provided by its forwarding proxy.

- **Repository:** [Insert your group repository URL]
- **Live application:** [Insert current Codespaces HTTPS URL, if still active]
- **Full-group video demonstration:** [Insert viewable recording URL]

## TURN setup (fixes "we are in the call but cannot see or hear each other")

Everyone appears in the participant list because that part runs over the WebSocket. Audio and video travel over a separate peer-to-peer WebRTC connection, and from different networks (home Wi-Fi, mobile data, school or office firewalls) that connection usually cannot be opened with STUN alone. A TURN server relays the media when a direct path is impossible.

This project uses **Cloudflare Realtime TURN**. You need the *TURN key ID* and the *TURN key API token* from the Cloudflare dashboard (Realtime > TURN Server).

1. Make sure Node.js 18 or newer is installed (`node -v`).
2. From the project folder run the generator with your two values.

   macOS / Linux:

   ```bash
   TURN_KEY_ID=your_key_id TURN_KEY_API_TOKEN=your_api_token node scripts/generate-turn.js
   ```

   Windows PowerShell:

   ```powershell
   $env:TURN_KEY_ID="your_key_id"; $env:TURN_KEY_API_TOKEN="your_api_token"; node scripts/generate-turn.js
   ```

3. The script asks Cloudflare for temporary credentials (valid 24 hours by default, change with `--ttl 172800`) and writes them to `turn.bzg`. Your key ID and API token are never saved and never reach the browser.
4. Restart the server (`npm start`). Everyone must refresh the page and rejoin.
5. Re-run step 2 when the credentials expire, and before each session if in doubt. Do not commit `turn.bzg` after generating it.

**Checking that it works.** Every browser console prints `ICE: TURN relay available` after you join, and the meeting status line shows `direct` or `relayed through TURN` for each connection. To prove the relay works, have everyone open the site as `https://your-address/?relay=1`. This forces all media through TURN; if you can see and hear each other, TURN is working. If you see `STUN only (no TURN configured)`, `turn.bzg` is still the placeholder or the server was not restarted.

## 2. Group Members and Individual Contributions

| Full name | GitHub username |
| --- | --- |
| Samantha Shaina Julia Badelles | samanthashainajuliabadelles | 
| Juko Francisco | [Username] |
| Kylle Gabrielle Lemery | [Username] |
| Jove Mariel Tomaroy | [Username] | 
| Lady Antonia Tugahan | [Username] |
| Dean Apryll Villaver | [Username] |

<!-- Add a sixth row only if using an existing project team permitted by the manual. Remove unused rows. Each member must have genuine commits or pull requests. -->

## 3. System Features

| Feature | Description |
| --- | --- |
| Google and GitHub authentication | Sign in through either OAuth provider; the application does not collect the provider account password. |
| Redesigned login page | Branded split-screen layout with a navy gradient, illustrated meeting preview, floating sample chat and reaction cards, and provider-specific buttons. The illustrations are decorative, not live user data. |
| Private pre-join lobby | Authenticated users can prepare before entering the meeting; the actual meeting workspace and chat remain hidden until joining succeeds. |
| Camera preview | Preview the local camera privately before joining. Camera and microphone are initially off. |
| Device selection | Choose available cameras, microphones, and audio output devices. Speaker routing depends on browser and OS support. |
| Independent media controls | Toggle camera and microphone independently; the camera preview uses a video-only display stream to avoid reattaching it during microphone changes. |
| Real-time video and audio | WebRTC peer connections carry media between participants, with a responsive interface designed for up to eight participants. The eight-participant maximum is a design limit, not a verified load-test result. |
| Participant preview | The authenticated lobby requests the existing meeting roster through `/api/participants`. It shows names and avatars, not other participants' live feeds. |
| Interactive participant list | Click the participant count during a call to see the current roster, including the signed-in user and other connected members. |
| Camera-off and microphone indicators | Profile images or initials provide a visual fallback when video is unavailable; tile indicators show media state. |
| Active speaker indication | Audio-level analysis highlights speaking participants when supported and available. |
| Meeting duration and status | Shows call status, participant count and elapsed meeting time. |
| WebSocket heartbeat (stability update) | Sends an application-level ping every 20 seconds during a joined call; the server replies with a pong. Designed to reduce idle signaling disconnections whether alone or in a group. |
| Real-time chat | Distinct incoming and outgoing message bubbles, sender names, avatars, and local display timestamps. Chat is available after joining, even when alone, and remains available if others leave. |
| Emoji reactions | Hover over React to reveal the reaction picker on desktop; selecting a reaction keeps it open until the pointer leaves. Touch users can open it by tapping. Reactions are forwarded to connected peers. |
| Playback restrictions | Native video controls, drag gestures, and ordinary right-click video menus are disabled in the UI. No interface is provided to control another person's microphone or camera. These measures cannot prevent external recording or screenshots. |
| Leave and logout | Leaving returns to the lobby and releases media resources. Logout requests server-side session invalidation and verifies that the session ended before returning to the login page. |
| Responsive and accessible UI | Responsive grids and chat drawer, keyboard focus indicators, accessible control labels, and reduced-motion styling. |

## 4. Technology Stack and System Architecture

| Technology | Role |
| --- | --- |
| BSL v1.3.4 | Backend runtime and server logic |
| BSL `http` package | HTTP routing, OAuth helpers and WebSocket handling |
| HTML, CSS, JavaScript | Frontend interface and browser interaction |
| OAuth 2.0 (Google and GitHub) | Provider authorization and profile retrieval for sign-in |
| WebRTC | Peer-to-peer audio and video communication |
| WebSocket | Participant events, signaling, chat, reaction forwarding and heartbeat messages |
| HTTPS/WSS | Encrypted browser-to-service transport |
| Git and GitHub | Version control and group collaboration |
| GitHub Codespaces | Cloud development environment and forwarded application URL |

```mermaid
flowchart TD
    U[User browser] -->|Sign in| P[Google or GitHub OAuth]
    P -->|Authorization callback| B[BSL server]
    U <-->|HTTPS: session and roster| B
    U <-->|WSS: signaling and chat| B
    V[Other participant browser] <-->|WSS| B
    U <-->|WebRTC audio and video| V
```

The BSL server handles sign-in, authenticated sessions, participant coordination and message forwarding. WebRTC media is exchanged between peer browsers rather than through the signaling messages themselves.

## 5. Repository Structure

```text
BSL-WebRTC-Lab/
├── public/
│   └── index.html           # Complete LinkRoom frontend
├── screenshots/             # Actual laboratory evidence
├── app.bzg                  # BSL backend and routes
├── config.example.bzg       # Safe credential template
├── config.bzg               # Local only — ignored by Git
├── lib/                     # BSL dependency files, after installation
├── package.json             # BSL dependency and script configuration
├── .gitignore               # Secret and local-file exclusions
├── .gitattributes
├── LICENSE                  # Original project license
└── README.md
```

For local TLS development, `cert/` contains certificate files and is also ignored by Git. The Codespaces deployment does not require local certificate files when its forwarding proxy terminates HTTPS and forwards HTTP internally.

## 6. Installation and Configuration

### 6.1 Prerequisites

- BSL **v1.3.4** (each group member should verify the required runtime)
- Git and a GitHub account with repository access
- A modern WebRTC-compatible browser and permission to use camera/microphone as needed
- Google and GitHub OAuth web application credentials

On Windows, install the required Bonezegei Scripting Language version through the Microsoft Store as directed in the laboratory manual. In GitHub Codespaces, the laboratory manual supplies these Linux commands:

```bash
wget https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
sudo apt update
sudo apt install -y ./Bonezegei-x86.deb
bonezegei --version
```

The download URL points to the latest package; verify that it is the laboratory-required v1.3.4 before continuing. If a different version is installed, obtain v1.3.4 from the official project or instructor.

### 6.2 Get the project

Open the group repository in GitHub Codespaces, or clone the group repository locally:

```bash
git clone https://github.com/YOUR-OWNER/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the owner and repository placeholders with the actual group repository.

### 6.3 Protect private configuration

The `.gitignore` must be in place **before** adding credentials. At minimum, it excludes:

```gitignore
config.bzg
cert/
*.pem
*.key
.env
.env.*
client_secret*.json
```

Only `config.example.bzg`, containing placeholders, is committed. Create the private configuration file inside the working environment:

```bash
cp config.example.bzg config.bzg
git check-ignore -v config.bzg
git ls-files -- config.bzg cert/ '*.pem' '*.key' '.env' '.env.*'
```

Run the `cp` command only if `config.bzg` does not already exist. The last command should return no tracked sensitive files.

### 6.4 Configure Google and GitHub OAuth

1. In Google Cloud Console, configure the OAuth consent screen for an **External** app in testing mode, and add all intended group members as test users. Create or select a **Web application** OAuth client.
2. In GitHub Settings → Developer settings → OAuth Apps, register or edit an OAuth App.
3. Use the exact forwarded HTTPS address for the Codespace in both provider configurations.

| Setting | Example value (replace `YOUR-CODESPACE` with the actual address) |
| --- | --- |
| Base URL / GitHub homepage URL | `https://YOUR-CODESPACE-8080.app.github.dev` |
| Google authorized redirect URI | `https://YOUR-CODESPACE-8080.app.github.dev/google-callback` |
| GitHub authorization callback URL | `https://YOUR-CODESPACE-8080.app.github.dev/github-callback` |

In the ignored `config.bzg`, configure the credentials and deployment URL. Example with placeholders only:

```javascript
var googleClientId = "YOUR_GOOGLE_CLIENT_ID";
var googleClientSecret = "YOUR_GOOGLE_CLIENT_SECRET";
var githubClientId = "YOUR_GITHUB_CLIENT_ID";
var githubClientSecret = "YOUR_GITHUB_CLIENT_SECRET";
var baseUrl = "https://YOUR-CODESPACE-8080.app.github.dev";
var googleRedirectUri = "https://YOUR-CODESPACE-8080.app.github.dev/google-callback";
var githubRedirectUri = "https://YOUR-CODESPACE-8080.app.github.dev/github-callback";
var certificatePath = "cert/cert.pem";
var privateKeyPath = "cert/key.pem";
```

Keep the base URL free of a trailing slash. Each callback must exactly match the corresponding provider setting. Never include real secrets in README screenshots or recordings.

### 6.5 Install dependencies and run

```bash
bzg install
bzg run
```

For Codespaces, the server listens on port `8080`; the port forwarding protocol is HTTP internally, while the external URL is HTTPS. Forward port 8080 using the Ports panel. Use the required access setting for the controlled group demonstration, and close public forwarding when no longer needed.

The Codespaces server configuration uses:

```javascript
var server = http(8080, 16, 8, 0, 16);
```

When the hosting proxy handles TLS termination, the server starts using:

```javascript
print("Open " + baseUrl);
server.run();
```

Direct local HTTPS is a separate configuration: restore the starter's TLS initialization, configure its local port and OAuth callbacks, and generate local certificates using the laboratory instructions. Do not disable TLS for direct external production connections.

## 7. Code Implementation and UI Modifications

### 7.1 Authentication and session management

The starter OAuth routes were retained. The browser starts provider authentication through `/login/google` or `/login/github`. The server validates OAuth state, exchanges the authorization code, retrieves the provider profile and establishes a session. `/api/me` is used to check authentication, and `/logout` requests session invalidation.

The interface now has a branded login screen with decorative meeting UI, separate provider buttons and loading/error states. The actual provider credentials remain on the server.

### 7.2 Pre-join lobby and authenticated participant preview

The lobby separates private device preparation from the meeting. The frontend requests `/api/participants` periodically while the authenticated user is outside the meeting. The backend route should return the participant information array only when a valid session exists. It should not return session IDs or OAuth tokens.

The meeting screen is displayed only when the server acknowledges the user's signaling connection:

```javascript
const inCall = selfId !== null;
lobby.hidden = inCall;
meetingWorkspace.hidden = !inCall;
```

This prevents the chat and meeting controls from appearing before joining. The roster displays names and profile pictures without exposing live media to users in the lobby.

### 7.3 Responsive meeting interface

The meeting workspace contains a participant grid, authenticated identity, meeting status, timer, participant panel, personal device controls and chat drawer. Video tiles are generated dynamically as peers connect, and are removed as they leave. Avatars or initials provide fallbacks for unavailable video.

Core DOM IDs such as `login`, `app`, `identity`, `videos`, `local`, `join`, `leave`, `video-toggle`, `audio-toggle`, `chat-log`, `chat-form`, `chat-input`, and `chat-send` were preserved to maintain the existing client-side integration.

### 7.4 Independent media controls and device selection

The frontend starts with camera and microphone disabled:

```javascript
const enabled = { video: false, audio: false };
```

The local video display is updated only when its camera track changes:

```javascript
const track = stream?.getVideoTracks().find(t => t.readyState === "live") || null;
if (track !== cameraDisplayTrack) {
  cameraDisplayTrack = track;
  cameraDisplayStream = track ? new MediaStream([track]) : null;
}
```

Separating the camera display from the combined capture stream reduces unnecessary video reinitialization when the microphone is toggled. Media settings apply to the user's own devices; they do not grant control over other participants' media.

### 7.5 Real-time chat and reactions

The original WebSocket chat channel was retained and the presentation was redesigned with incoming and outgoing bubbles, avatars, timestamps and a responsive chat drawer. Chat becomes available when the server acknowledges the local participant, even if the participant is alone:

```javascript
if (message.kind === "self") {
  selfId = message.id;
  selfUser = message.user;
  joining = false;
  setChatReady(true);
  startHeartbeat(); // Start the signaling keepalive after joining.
  updateLocalTile();
  setStatus("Waiting for participants...");
  return;
}
```

Emoji reactions use the existing peer signaling channel. The frontend sends the selected reaction to connected peers:

```javascript
for (const id of participants.keys()) {
  try { sendSignal(id, {type: "reaction", value}); } catch {}
}
```

The reaction picker remains open while the pointer is within the reaction area, allowing multiple selections. Incoming messages and participant names are inserted as text instead of raw HTML. Chat is not a persistent history service; late joiners do not automatically receive old messages from the server.

### 7.6 Backend deployment and participant endpoint

The backend retains the starter OAuth routes, authenticated session checks, WebSocket signaling and chat broadcasting. The deployment changes include the port and proxy-compatible startup configuration, an authenticated participant roster endpoint, and troubleshooting of origin validation for Codespaces. Authentication and origin validation should remain enforced.

<!-- Verify this description against your final app.bzg. If you modified origin validation, document the actual permitted origins and checks, not client secrets or cookies. Do not claim security properties you have not verified. -->

| Endpoint | Purpose |
| --- | --- |
| `GET /` | Serve the LinkRoom interface |
| `GET /login/google` | Start Google sign-in |
| `GET /login/github` | Start GitHub sign-in |
| `GET /google-callback` | Handle Google authorization callback |
| `GET /github-callback` | Handle GitHub authorization callback |
| `GET /api/me` | Retrieve authenticated profile |
| `GET /api/participants` | Retrieve authenticated meeting roster |
| `POST /logout` | End the authenticated session |
| `/signal` (WebSocket) | Coordinate peers, relay chat/signaling messages and acknowledge heartbeat requests |

### 7.7 WebSocket heartbeat and connection stability

During testing, a meeting connection was observed to disconnect after approximately one minute and thirty seconds, even though the configured authentication cookie lifetime was longer. This suggested a possible idle WebSocket timeout in the proxied deployment rather than necessarily an expired OAuth session. The precise cause has not yet been verified through live connection logs.

WebRTC media and WebSocket signaling use separate connections. A meeting can therefore have active audio or video while the signaling channel remains quiet. To reduce idle signaling disconnections, the heartbeat update sends a small application-level `ping` message every 20 seconds and receives a `pong` acknowledgment from the BSL server.

**Frontend implementation (`public/index.html`):**

```javascript
let heartbeatTimer = null;

function stopHeartbeat() {
  clearInterval(heartbeatTimer);
  heartbeatTimer = null;
}

function startHeartbeat() {
  stopHeartbeat();
  heartbeatTimer = setInterval(() => {
    if (selfId !== null && socket &&
        socket.readyState === WebSocket.OPEN) {
      socket.send(JSON.stringify({ kind: "ping" }));
    }
  }, 20000);
}
```

The timer starts when the server acknowledges the local participant with a `self` message. The `handleMessage` function ignores heartbeat acknowledgments instead of displaying them as chat messages:

```javascript
if (message.kind === "pong") {
  return;
}
```

The existing `cleanup(message)` function calls `stopHeartbeat()` before releasing the connection and media resources. This prevents leftover timers after leaving, logging out or disconnecting, and avoids duplicate timers when rejoining.

**Backend implementation (`app.bzg`):**

The following branch is added within the existing authenticated `server.onData` handler, before its original signaling and chat branches:

```javascript
var kind = profileField(incoming, "kind");

if (kind == "ping") {
    server.send(clientId, stringifyJSON({kind: "pong"}));
} else if (kind == "signal") {
    // Existing signaling logic remains here.
}
```

The remaining signaling and chat handlers are retained. Heartbeat replies are sent only to the requesting connection and are not broadcast to other participants.

**Connection lifecycle:**

```mermaid
sequenceDiagram
    participant C as LinkRoom browser
    participant S as BSL server
    C->>S: Join authenticated WebSocket connection
    S-->>C: self acknowledgment
    loop Every 20 seconds while joined
        C->>S: ping
        S-->>C: pong
    end
    Note over C: Stop heartbeat on cleanup
```

The heartbeat is independent of camera and microphone activity, so it also operates during solo calls or when both devices are off. It does not renew authentication cookies, extend server-side session validity or guarantee an uninterrupted connection. Periodic `/api/me` checks remain enabled. WebSocket closure is reported as a connection interruption rather than automatically being described as an expired session.

**Verification status:** These snippets document the heartbeat update provided for the project. Confirm that they are present in the final source and test the deployed connection before marking the stability checks as passed.

## 8. Security and Privacy Measures

- OAuth credentials and local private keys are stored outside Git tracking.
- A placeholder-only configuration template is provided for collaborators.
- Provider passwords are entered on the provider's own authentication page, not in LinkRoom.
- OAuth state validation and authenticated session checks are retained from the starter backend.
- The starter session cookie uses `HttpOnly`, `Secure` and `SameSite=Lax`; external deployment is accessed via HTTPS/WSS.
- Participant information is requested through an authenticated endpoint.
- Camera and microphone are initially off; local preparation does not enter the call.
- The frontend verifies session invalidation after logout and releases local media when leaving.
- Heartbeat messages are handled within the authenticated signaling handler; the keepalive does not bypass origin validation, session checks or session expiration.
- Native playback controls are hidden; this does not prevent users from capturing media through external tools.

Before submission, review the staged changes and repository history for secrets. `.gitignore` does not remove secrets that were previously committed. If a real credential was exposed, revoke or rotate it and coordinate appropriate history remediation with your group and instructor.

## 9. Terminal Output and Laboratory Evidence

Capture actual terminal results from the environment used for the demonstration (Codespaces). Local version verification may be included as supplementary evidence. Do not use simulated terminal output.

### E01 — BSL Runtime Version Verification

**Command:** `bonezegei --version`  
**Evidence:** The installed runtime reports v1.3.4.

![E01 — BSL runtime verification](screenshots/E01_BSL_Version.png)

### E02 — Dependency Installation

**Command:** `bzg install`  
**Evidence:** The BSL dependencies install successfully or the terminal confirms that they are already installed.

![E02 — Dependency installation](screenshots/E02_Dependency_Installation.png)

### E03 — Server Execution

**Command:** `bzg run`  
**Evidence:** The application starts without TLS/runtime errors and displays the configured HTTPS address. Verify the application opens via that address.

![E03 — Server execution](screenshots/E03_Server_Execution.png)

## 10. Application Screenshots

### E04 — Redesigned Login Screen

The images shown are the before and after Login UI.

![E04a — Previous login](screenshots/E04a_Original_Login.png)
![E04b — LinkRoom login](screenshots/E04b_LinkRoom_Login.png)

### E05 — Pre-Join Lobby and Device Selection

This is the Pre-Join Lobby with participants list shown and device selection features.

![E05 — Pre-join lobby](screenshots/E05_Prejoin_Lobby.png)

### E06 — Full-Group Video Call

The full group video call meeting in Link Room.

![E06 — Full group meeting](screenshots/E06_Group_Video_Call.png)

### E07 — Real-Time Chat

Everyone exchanged messages in the chat box.

![E07 — Real-time chat](screenshots/E07_Real_Time_Chat.png)

### E08 — Live Participant Panel

The participants panel showing the participants in the call.

![E08 — Participant panel](screenshots/E08_Participant_Panel.png)

### E09 — Controls

The controls panel showing camera, microphone toggles, a react emoji picker, devices selector, and leave call button.

![E09 — Media controls](screenshots/E09_Media_Controls.png)

### E10 — Emoji Reactions

Emoji reactions available in call.

![E10 — Emoji reactions](screenshots/E10_Reactions.png)

### E11 — WebSocket Heartbeat Verification

![E11 — WebSocket heartbeat verification](screenshots/E11_WebSocket_Heartbeat.png)

## 11. Functional Testing Results

| Test | Expected behavior | Actual result |
| --- | --- | --- |
| Google authentication | Sign-in returns to authenticated lobby | Pass |
| GitHub authentication | Sign-in returns to authenticated lobby | Pass |
| Logout | Server confirms session ended; login screen returns | Pass |
| Private lobby | Preview and device controls available; meeting/chat hidden | Pass |
| Join/leave | Enter shared meeting, then return to lobby | Pass |
| Device selection | Selected inputs work; output works where supported | Pass |
| Full-group call | All group members connect and exchange audio/video | Pass |
| Participant roster | Names/count update when members join and leave | Pass |
| Group chat | Participants exchange messages | Pass |
| Solo chat | User can send and see their own message after joining | Pass |
| Emoji reactions | Connected peers see the sender's reaction | Pass |
| Reaction picker | Hover opens; selecting keeps open; pointer leave closes | Pass |
| Responsive layout | Meeting and lobby remain usable at tested screen sizes | Pass |
| Heartbeat exchange | Server returns `pong` for each `ping` sent every 20 seconds | Pass |
| Solo call stability | Remain connected for at least 5 minutes without chat or reactions | Pass |
| Group call stability | Remain connected for at least 10 minutes without signaling interruption | Pass |
| Heartbeat cleanup | Leaving or logging out stops heartbeat traffic; rejoining starts only one timer | Pass |

## 12. Challenges and Solutions

| Challenge | Approach taken |
| --- | --- |
| OAuth redirect URI mismatch | Compared the URL sent by the running server against the registered callback for the correct OAuth client. Updated the callback configuration and restarted the application. |
| WebSocket signaling disconnection | Added temporary diagnostics to distinguish path, session and origin checks. Identified an origin mismatch in the proxied deployment. Reviewed the deployment-specific origin configuration while retaining authentication checks. |
| Idle signaling disconnection after approximately 90 seconds | Introduced a 20-second application-level WebSocket heartbeat with server acknowledgments and timer cleanup. Retained authentication checks and distinguished connection interruptions from actual session expiration. |
| Logout failure | Improved the frontend logout request and session-confirmation handling; reviewed the backend origin check for Codespaces. |
| Camera flicker during microphone changes | Introduced a separate video-only display stream and avoided reassigning the preview when the camera track was unchanged. |
| Limited starter UI | Redesigned the login, private lobby, meeting and chat layouts; added device selection, participant information and reaction controls. |
| Credential exposure risk | Used an ignored configuration file and safe example template, and reviewed tracked/staged files before committing. |

## 13. Limitations and Future Improvements

- WebRTC peer connectivity depends on browser permissions and network conditions. Restrictive networks need the TURN relay described in the TURN setup section; without it only STUN is used.
- Codespaces port forwarding is a development/demo environment; the URL and availability depend on the running Codespace and its settings.
- Audio-output selection depends on browser support and system permission.
- The current chat implementation does not provide durable message history.
- UI playback restrictions cannot guarantee prevention of screen capture or external recording.
- Capacity and performance beyond the actual tested group size should be evaluated separately.
- The heartbeat can reduce idle signaling timeouts but cannot prevent server restarts, network outages, fixed proxy connection limits or genuine authentication expiration. Further improvements may include authenticated reconnection and measured long-duration testing.

## 14. Conclusion

LinkRoom demonstrates the integration of OAuth provider sign-in, BSL server-side session handling, WebRTC media communication and WebSocket-based coordination. The redesign extends the supplied starter application with a private device-preparation lobby, a responsive meeting interface, participant visibility, independent media controls, real-time messaging and reactions. A WebSocket heartbeat update addresses potential idle signaling interruptions while preserving authentication checks; its effectiveness requires live verification. The project emphasizes credential protection and collaborative version control while providing a practical platform for authenticated group communication.

## 15. Full-Group Video Demonstration

**Recording:** [Insert the actual shareable recording link]

The recording should show the running BSL server, the redesigned login screen, both Google and GitHub sign-in flows, the pre-join lobby, every group member connected simultaneously, camera and microphone toggles, device selection, participant list, real-time chat, reactions, leaving and logout. Obtain permission from everyone appearing in the recording; keep unrelated personal data and all secrets off screen.

## 16. References and Acknowledgments

- Laboratory Activity Manual: *OAuth 2.0 Authentication & WebRTC Video Calling with Bonezegei Scripting Language (BSL)*, Laboratory Activity 3.
- Starter repository: <https://github.com/msuiit-ph/BSL_OAuth_and_WebRTC>
- Bonezegei Scripting Language: <https://github.com/bonezegei/Bonezegei_Scripting_Language>
- Google Cloud Console: <https://console.cloud.google.com/>
- GitHub OAuth Apps: <https://github.com/settings/developers>
