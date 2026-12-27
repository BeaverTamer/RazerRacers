# Razer Racers Championship Dashboard

Static GitHub Pages frontend for `BeaverTamer/RazerRacers`. It reads public championship data from the isolated TornProxy API:

`https://tornproxy.thebeavertamer.workers.dev/racing/api`

## Dashboard

- Overview: championship metrics, driver and faction leaders, and recent races.
- Drivers: overall driver standings.
- Factions: alliance faction standings.
- Race archive: imported race results.
- Admin: session-only admin token, driver-to-faction assignments, configurable points schedule, and manual Torn race sync.

## GitHub Pages deployment

Enable GitHub Pages for this repository using the `main` branch and the repository root (`/`). The site is static and requires no build step.

## Worker configuration

The TornProxy Worker must have:

- `CHAMPIONSHIP_KV` bound to the dedicated championship KV namespace.
- `ADMIN_TOKEN` and `TORN_API_KEY` configured as Worker secrets.
- The five-minute `*/5 * * * *` cron active for automatic race discovery.

The admin token is never embedded in the public site source. It is stored in `sessionStorage` for the current browser tab and sent to the Worker over HTTPS.

## Championship setup notes

- No points schedule is assumed. Configure the official finishing-position points table in Admin before treating standings as final.
- Driver-to-faction assignments are explicit and must be maintained by an administrator. Historical faction membership is not inferred from current membership.
- The backend uses a dedicated championship KV namespace and does not share War Tracker data.
