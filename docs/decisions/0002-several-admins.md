# ADR 0002: Several admins through an admins list in the database

- Status: Accepted
- Date: 29 November 2026
- Decider: Maz (owner, decision D12), FSE with SEC

## Context

ADR 0001 locked writes to one user id written into the database rules. Maz and their wife both sell, so both need to sign in. Pasting a new user id into the rules each time is error prone, and the real id was kept out of the repo, so the rules file in the repo never matched what was published.

## Decision

- Keep a list of admin user ids at `admins/<uid>: true` in the Realtime Database.
- Every rule that allowed the one admin id now checks `root.child('admins').child(auth.uid).val() === true`.
- `admins` can only be changed in the Firebase console (`.write: false`). A signed in admin can read the list; nobody else can.
- `database.rules.json` in the repo is now exactly what is published, with no placeholder to replace.

## Options considered

| Option | Why not chosen |
| --- | --- |
| A list of ids inside the rules | Needs a rules edit for each new admin, and the repo copy drifts from what is published |
| Firebase custom claims | Needs server code or the Admin SDK to set them |

## Consequences

- Adding Maz's wife is three steps in the console (README, "Adding another admin").
- Before publishing these rules, Maz's own id must be added under `admins`, or Maz loses write access until it is.
- The same check will protect enquiries, item data and photo uploads in later milestones.
