# SAFEZONE AI integration notes

## Current state

This workspace contained no application source, dependency manifest, API documentation, authentication setup, or existing backend routes. The web app therefore runs as a standalone front-end demonstration. Records and dashboard aggregates are development fixtures in `app.js`; edits made during a session stay in memory. Camera tiles are explicitly labeled as unavailable development previews. The interface does not claim that fixture values are live operational data.

No backend endpoint paths have been assumed. Before wiring an institution API, obtain its documented contracts and authorization requirements, then replace the fixture store and action handlers in `app.js` with a typed adapter.

## Required API contracts

| Capability | Contract needed by the UI |
| --- | --- |
| Cameras | Paginated camera records, connection state, zone and building labels, resolution, frame rate, health history |
| Streams | Authorized short lived preview URL or equivalent playback session; expiry and unavailable-stream behavior |
| Alerts | Search, filters, sort, pagination, detail, confidence estimate, linked evidence, history, related observations, status transitions, assignment |
| Incidents | Search and filters, detail, creation, editing, alert links, assignment, comments, status transitions, status history |
| Evidence | Role checked clip metadata and playback access; retention and audit behavior |
| Analytics | Aggregates with selected time window, explicit missing-data semantics, severity, event type, zone, response and camera health |
| Locations | Institution, building, floor, zone and camera assignment CRUD, plus floor-plan metadata if supported |
| Users | User search, invitations, roles, activation, activity history; server-side authorization required |
| Settings | Institution, notification, access, preferences, alert routing and system information schemas |
| Realtime | Authenticated event channel, reconnect behavior, event versioning and invalidation rules |

## Integration behavior

- Use the institution's documented authentication flow and attach credentials through the approved client mechanism.
- Preserve backend errors and show page-level error and retry states. Do not turn failed requests into successful fixture responses.
- Keep fixture mode explicit and separate from live mode. Remove or disable fixture mutations when a live adapter is active.
- Enforce authorization, evidence access, retention, and audit logging on the backend. Client-side role checks are only presentation controls.
- Treat model confidence as an estimate. Human review owns incident decisions and status changes.
- Subscribe to real-time events only after the server's event schema and access rules are documented; reconcile events with paginated API state.

## Front-end files

- `index.html` — app shell and global navigation.
- `styles.css` — responsive dark design system and components.
- `app.js` — page rendering, demo fixtures, interaction state, and current API replacement seams.

Open `index.html` directly in a modern browser. The implementation has no build step or third-party runtime dependency. Google Fonts are optional; system fallbacks remain available offline.
