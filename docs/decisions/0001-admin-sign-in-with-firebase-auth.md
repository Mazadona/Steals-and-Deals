# ADR 0001: Admin sign in with Firebase Authentication

- Status: Proposed (Milestone 1)
- Date: 29 November 2026
- Decider: Maz (owner), FSE with SEC

## Context

The Phase 0 audit found that the Firebase Realtime Database accepted writes from anyone. The admin "PIN" was checked in the browser and visible in the page source, and the `?confirm=ID` page let any visitor mark any item Sold. The site is moving from Canva colleagues to the Sydney public, so this has to be fixed before it is shared more widely.

Constraints: free tier only, no backend server, GitHub Pages hosting, one admin, updates from a phone.

## Decision

- Use **Firebase Authentication with Google sign in** for the admin panel. The Firebase SDK loads only on `?admin=true`, so shoppers do not download it.
- Lock the database with rules (`database.rules.json`): public read on `statuses` and `reservations`, writes only for the admin's user id, and status values limited to `available`, `reserved` or `sold`.
- Keep the existing REST calls and send the signed in user's ID token as `?auth=`.
- Remove the browser PIN, the `?confirm=ID` page and the public enquiry logging, because each needed public writes. Google Analytics still counts Enquire and Buy clicks.
- Visitors no longer write expired reservations back. They treat them as Available on screen, and the admin panel writes the change when Maz signs in.

## Options considered

| Option | Cost | Why not chosen |
| --- | --- | --- |
| Firebase Auth (chosen) | Free | |
| Keep the PIN, add a secret in the rules | Free | The secret would sit in public page source |
| Small backend (for example Cloudflare Workers) holding a password | Free tier | More moving parts; not needed yet |
| Netlify Identity or Auth0 | Free tier | A second provider next to Firebase |

## Consequences

- Maz must do a one off setup in the Firebase console (README, "Admin sign in"). Until the rules are published, the database is still open.
- The rules are pasted into the console by hand, so `database.rules.json` must be kept in step with what is published.
- Sign in uses a popup. If it is blocked on a phone, a redirect flow can be added later.
- The same user id check will protect the item data and photo uploads planned for Milestone 3, and a future app can sign in the same way.
