# Multiplayer

Everyone in the same site and room sees each other as an avatar in real time, over a
WebSocket relay.

## Protocol (`server/relay.js`, `src/net.js`)

Rooms are keyed by `${site}:${room}`, held in memory on the relay — no database. A
client connects and sends `join` with `site`, `room`, and a display `name`; the relay
replies `welcome` with the client's assigned id and the current peers in the room
(id, name, color, last known pose), then broadcasts `peer-join` to everyone else.

- `pose` — position (`p`, xyz) and orientation (`q`, quaternion) of the camera, sent by
  `net.js` at most every ~66 ms (15 Hz) and only when it's actually moved
  (`sendPose`/`samePose` in `net.js`). Relayed to every other peer in the room.
- `emote` — a named emote (`wave`, raise-hand, etc.) with `phase: 'start' | 'stop'`,
  broadcast the same way. Press-and-hold emotes send `stop` on release.
- `peer-leave` — sent on socket close; the relay also drops empty rooms.

Each peer gets a color assigned from a fixed 10-color palette (`AVATAR_COLORS` in
`relay.js`), preferring an unused one in the room so peers in the same room are visibly
distinct.

The relay pings every connection every 20s and terminates it after two missed pongs, so
a dropped client's room slot doesn't linger. The client (`net.js`) reconnects on its own
with exponential backoff (500 ms up to 8 s) unless the user explicitly left.

## Avatars (`src/avatars.js`)

Renders a simple rigged figure per remote peer, colored per their assigned color,
smoothing incoming `pose` updates between network ticks, and driving the wave / raise
arm animations from `emote` messages.

## Deployment

The relay is a plain Node WebSocket server (`server/relay.js`), Dockerized
(`server/Dockerfile`) and deployed on [Render](https://render.com) as a free-tier web
service (`render.yaml`) at `archsite-relay.onrender.com` — not Fly.io, which was
rejected for eventual paid cost. Render's free tier cold-starts after ~15 minutes idle
(~30s to wake); that's expected, not a bug.

The client is a static Vite build on [Vercel](https://vercel.com). Vercel doesn't
support persistent WebSocket connections well, so it serves only the static site; the
relay URL is wired in via the `VITE_RELAY_URL` env var (set in both Vercel's
`production` and `preview` environments), baked into the client bundle at build time.
Since it's a `VITE_`-prefixed var it ends up in the public bundle, which is fine — it's
just the relay's URL.

Deploy the relay by pushing to the branch Render watches (auto-deploy), or from the
Render dashboard. Deploy the client with `vercel --prod --yes` (linked via `vercel link`
to `jaxons-projects-cf9cef83/archeaology-site-explorer`).

In local dev, `npm run dev` runs Vite and the relay together via `concurrently`, and
`net.js` falls back to `ws(s)://<host>/ws` when `VITE_RELAY_URL` isn't set.
