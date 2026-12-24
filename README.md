# Silent Cinema

Watch one movie together while each guest listens on their own phone and earbuds.

## How it works

- The host creates a room and selects a local movie file.
- The host's video is muted locally. A separate audio-only playback is sent to guests through WebRTC.
- Guests join with the six-digit room code or invite link. They do not need the movie file.
- The host controls play, pause, and seeking; playback state is relayed to guests.

## Requirements

- Node.js 18 or newer
- A modern browser with WebRTC support
- HTTPS in production
- A TURN server for reliable connections across restrictive networks. STUN alone will not work on every network.

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000.

## Deploy

Deploy as a persistent Node.js web service (for example, Render):

- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/healthz`

The server uses the platform-provided `PORT` environment variable.

## TURN configuration

Set `ICE_SERVERS` to a JSON array containing your STUN/TURN configuration. Example:

```json
[
  { "urls": "stun:stun.l.google.com:19302" },
  {
    "urls": "turn:turn.example.com:3478",
    "username": "YOUR_TURN_USERNAME",
    "credential": "YOUR_TURN_CREDENTIAL"
  }
]
```

Use credentials from your own TURN provider and store them as a private environment variable. Do not commit real credentials.

## Current limitations

- The host must keep the browser tab open and the movie file loaded.
- Browser/device codec support varies; MP4 with H.264 video and AAC audio is a practical compatibility target.
- Audio/video alignment and connection reliability vary by device, Bluetooth earbuds, and network.
- The server relays signalling only; media travels peer-to-peer from the host to each guest.
- Rooms currently support up to 12 members. Larger rooms would benefit from an SFU media server.
