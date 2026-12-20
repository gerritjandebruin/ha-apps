# Vrijbaan - Home Assistant Add-on

Vrijbaan shows what lies ahead of you on a Dutch motorway: the matrix signs above each lane (red crosses,
merge arrows, speed limits) and measured traffic speeds, for your own road and direction. The add-on runs
the server, which fetches the NDW open data feeds every minute, and serves the web app (a PWA for your
phone).

## Requirements

The image is published from a private repository, so Home Assistant needs read access to the GitHub
Container Registry:

1. On GitHub, create a classic personal access token with only the `read:packages` scope.
2. In Home Assistant go to **Settings → Add-ons → Add-on Store → ⋮ → Registries** and add:
   - Registry: `ghcr.io`
   - Username: `gerritjandebruin`
   - Password: the token

## Usage

1. Install and start the add-on. On the first start it downloads the NDW measurement site table
   (~10 MB) to `/data`; after about half a minute the data is available.
2. Open `http://<home-assistant>:8765` (there is no "Open web UI" button: it would point at the host name
   you use for Home Assistant, which behind a reverse proxy is not the add-on host). On a laptop, use **Instellingen → Ritsimulatie** to drive a
   real route with live data.
3. For GPS on your phone the browser requires HTTPS. Put the add-on behind a reverse proxy with a
   certificate, for example `https://vrijbaan.example.nl` → `http://<home-assistant>:8765`.

## Endpoints

| Path | |
|---|---|
| `/` | the web app |
| `/api/ahead?lat=..&lon=..` | what lies ahead of a GPS position |
| `/api/overview` | nationwide jams and lane closures |
| `/api/health` | data freshness; also used as the add-on watchdog |
| `/api/feedback` | POST: feedback from the app and web app; GET: read it, with the `feedback_token` |

The full API is documented in the `server/README.md` of the vrijbaan repository.

## Options

`feedback_token`: the token needed to read feedback (`GET /api/feedback`). Empty means reading is off;
sending feedback always works. Feedback is stored in `/data/feedback.jsonl`, up to 20 MB.

`feedback_notify`: a notify action, such as `mobile_app_fairphone_6_gj`, that gets a push notification
for each new piece of feedback (at most one per minute; feedback in between is bundled). Empty means off.
This is why the add-on asks for access to the Home Assistant API. Needs add-on version 0.2.0 or later.

## Resources

About 100 MB of memory. Every minute, just after NDW publishes (around :10 seconds), the add-on downloads
~2 MB and spends a few seconds of one CPU core parsing it.
