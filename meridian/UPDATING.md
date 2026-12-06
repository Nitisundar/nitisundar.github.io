# Updating Meridian

Meridian is the voyage globe for family: <https://nitisundar.github.io/meridian/>
Test copy: <https://nitisundar.github.io/meridian/?v=test> (reads `test.json` instead of `voyage.json`).

Nithya sends updates by voice or text (and GPS screenshots, photos). This file tells any Claude chat how to apply them.

## Ground rules
- **Only edit the data files** (`voyage.json`, `test.json`, `photos/`) for routine updates. Change `index.html` only when asked for a feature.
- While Nithya says "we're testing", put updates in `test.json` only. When she says "test is done", go back to `voyage.json`.
- Discuss before building any new feature (her standing rule). Every page needs a full-screen mode.
- Always bump `"updated"` to the current time with its offset, e.g. `2026-11-30T09:00:00+08:00`.
- Before pushing, fetch the latest repo state (other apps live in the same repo); commit only files under `meridian/`.

## voyage.json
- `joined` — date the family joined the ship (stats count days from here).
- `home` — Tamil Nadu, `Asia/Kolkata`. Times on the card show ship time and Tamil Nadu time.
- `shipLabel` — "Maritime Valor" (shown on the ship marker).
- `stops` — ports in order, oldest first. Each: `id, port, region, country, lat, lon, tz (IANA), arrive, depart, arriveApprox, departApprox, activity`.
  - Waiting at anchor outside a port: set `arrive` (anchorage arrival), no `depart`, `activity: "Waiting for a berth"`, and `anchor: {lat, lon}` (from her GPS). When she berths, remove `anchor`, keep `arrive`, set `activity` (e.g. "Loading cargo") and add `depart` when known.
  - Earlier ports with unknown dates simply have no `arrive`/`depart`; they appear under "Earlier ports" and in the ports/countries lists.
  - Unconfirmed next port: `{"id":"...","port":null,"country":"Indonesia","tz":"...","probable":true}` (no lat/lon). The globe outlines that country in gold from `assets/highlight.json` — regenerate that file for the new country (Natural Earth 10m outline, see below).
  - `probable: true` shows a "Probable" tag and a gold dotted route.
  - `joined: true` on the first stop.
- `legs` — sea routes between consecutive stops: `{from, to, nm, path:[[lon,lat],...]}`. Draw the path by hand along real shipping lanes (straits, around headlands, never over land); `nm` = path length in nautical miles. A tanker averages about 12–13 knots, so ETA ≈ depart + nm / 12.5 hours if she doesn't give one.
- `fixes` — GPS fixes from her screenshots: `{t, lat, lon, sog_kn, cog, src}`.
  - Her GPS app (GPSTest) shows phone local time (check the time zone of where the ship is), speed in **m/s** (× 1.944 = knots), bearing in degrees (blank when stationary → `cog: null`).
  - The app moves the ship on from the latest fix at its speed (along the leg path if close to it), for up to 6 hours; near a port and not moving it says "At anchor".
- `note` — the current note shown on the front card: `{text, date, photos:[...], lat, lon}`. `lat/lon` = where the ship was at that time (from the latest fix or the leg path).
- `diary` — earlier notes, same shape. **When a new note arrives, move the old `note` into `diary`** (it becomes a small gold square on the globe).
- `history` — finished voyages for "Show all our travels": `{name, dates, track:[[lon,lat],...]}`.

## Open items (as of 1 Dec 2026)
- Ship anchored off Tanjung Pelepas ~24 Nov 22:00; berthed 1 Dec ~22:30, loaded cargo, sailed 3 Dec ~13:45. Next port Tuban, East Java — anchored off Tuban since ~6 Dec 06:30, waiting to berth (berth date TBC; terminal position approximate).
- "Bangar" (Philippines) location unconfirmed — placed at Bangar, La Union for now.
- Dates for earlier ports to come. Sunset note + 3 photos are on the test link only (ask before adding to main).

## Photos
Save to `photos/YYYY-MM-DD-N.jpg`: fix orientation, max 1600 px, JPEG quality ~80, **strip EXIF** (phones store GPS location in photos). Up to 3 per note.

## Highlight outline for a probable country
From `world-atlas/countries-10m.json` (npm), take the country's outer rings, round to 0.01°, save as `{"country":"Name","rings":[[lon,lat,lon,lat,...],...]}` in `assets/highlight.json`.

## After pushing
GitHub Pages takes 1–2 minutes. Tell Nithya to refresh; the service worker fetches data files fresh.
