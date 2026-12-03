# Kinship — design handoff brief

> Your word is your bond.

A personal, self-owned network canvas: everything is an object (people, companies, investors, sectors, places, opportunities) floating on a world map, connected to everything it relates to. v1 is for one user (the owner). Always-on (cloud-hosted), not local-only.

The source of truth for look, feel and interaction is `design/ecosystem-view.dc.html`, a working mockup using sample data. Its logic is in the `<script>` block at the bottom. Treat it as a reference prototype, not production code.

## Locked decisions

**Object model**
- Person: name, company/investor link, last-touch date, Context (a short auto-built summary of what's known, used instead of a Source object), sources, `known` flag.
- Known vs ghost: known = someone you've met and can articulate the relationship with, who would take your call. Ghost = not yet a relationship (event speaker, cold LinkedIn connection, cc'd on an email). Ghosts are always shown, with a dashed outline and a duller look. "Mark as known" promotes a ghost.
- Company: name, sector, place. No Africa-specific fields; that's the Place's job.
- Investor: name, portfolio companies.
- Sector: name.
- Place: name and real lat/long, pinned on an equirectangular world map. Everything else floats.
- Opportunity: name, stage, linked people and companies (a deal, role or project).
- No relationship stage on Person.

**Sources (v1):** LinkedIn data export (CSV), Gmail, Google/iOS Contacts, WhatsApp, Telegram (export or manual at first).

**Canvas**
- Light theme. A shaded world map is fixed to the canvas and pans and zooms with it.
- Layers ("Show on canvas"): People on by default. Ticking a layer adds that object type. Links are drawn only between visible layers, and bridge through one hidden object (e.g. Person → [Company] → Sector).
- Self-organising layout around pinned places.
- Selecting an object slides the left bar open and centres the object. Deselecting (clicking empty map or ×) closes the bar and re-centres on visible objects.
- Floating, see-through zoom +/−/fit controls in the bottom-right, map style.
- With the bar closed: only the K logo mark, top-left. With it open: the K mark, Kinship and the tagline.

**Search and filters** (all live in the search panel, nothing on the left bar)
- Faded, see-through search bar at the bottom, 60% of canvas width, real-time, ⌘F.
- The panel opens on focus or ⌘F and holds: layers, Activity (Everyone / Most recent ≤30d / Least active 90d+), Sector (syncs with the Sectors layer), Sources (multi-select; none picked = everything shows; picks hide unrelated objects), Display ("Size objects accordingly": by recency when an Activity order is set, otherwise by visible connections), Clear filters.

**Left bar (only when something is selected):** logo, name and tagline; object card (type, name, meta line, ghost promote, context, connected-to list, Add note, Link opportunity); the object's sources.

## Deferred (not v1)
- Intro paths ("who can get me to X").
- Relationship strength scoring (to be brainstormed separately).
- Multi-user and team sharing.

## Open questions for grilling
- Hosting and stack (Rails API + Postgres vs TypeScript for the canvas and graph?) and auth for a single-user, always-on app.
- Ingestion: how each source is imported and de-duplicated into one Person (identity resolution across LinkedIn, Gmail, phone contacts and chat apps).
- How Context is auto-built, and when it's refreshed.
- Layout algorithm for floating objects at real-network scale (hundreds to thousands of people).
- Privacy and security of personal contact data (POPIA, GDPR) for an always-on hosted app.
