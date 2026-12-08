# Production reset for go-live

**Date:** 2026-12-09 · **Environment:** production

The live database was cleared of every test account and test record, so the
academy starts with only its own admin account, its setup and the puzzle bank.

## What this covers

Before the reset, the live database held months of testing:

- 30 accounts, including the demo seed's `admin@jca.ac.th` (below);
- 14 students and 26 payments;
- 4 tournaments, two of them named "Testing";
- 118 notifications.

None of it was the academy's real records. The user asked to keep only the
academy's own admin account.

**What stayed:**

- the academy's admin account and its `admin` row;
- `schema_migration` and `server_secret`, which the server needs;
- `system_configuration` (rules, contact details, school-wide notification
  switches) and `line_channel` (the LINE Official Account connection);
- `puzzle`, the bank of 156 puzzles;
- `class` and `credit_package`: the three courses and their five packages.

**Everything else was emptied**, in every other table.

## Steps

1. Back up with `.backup` while the API runs, and check `integrity_check`.
2. Copy the backup and rehearse the wipe on the copy. The wipe deletes every
   table that is not on the keep list (the list is read from `sqlite_master`, so
   no table is missed). It then checks `PRAGMA foreign_key_check` is empty and
   runs `VACUUM`, so deleted rows are gone from the file too: 2.1 MB went to
   840 KB.
3. Start the production binary against the rehearsal copy on port 8799 with an
   empty environment. It should be healthy, with still one account and no
   migrations re-run.
4. `pm2 stop jtrax-api`, take the final backup
   (`~/data/jtrax.pre-wipe-20261209.db`), wipe, then `pm2 start jtrax-api`. The
   API was down for a few seconds.
5. Delete the nine older database copies in `~/data`, which still held the test
   data.

## Gotchas

- **On this server, an empty database fills itself with the demo seed.** The
  live database is a local file, and `seedConfig` (`cmd/server/main.go`) treats
  only `libsql://` and `https://` addresses as remote. So for a local file the
  seed runs whenever `user_account` is empty, with no opt-in. With no
  `JTRAX_SEED_PASSWORD` set, it uses `db.DevPassword`, which is in the public
  repo. That is how `admin@jca.ac.th` came to exist on production with a known
  password. A reset must therefore always leave at least one account, and
  "start from a fresh file" is not safe until seeding needs an explicit opt-in.
- **Not every setting is school-wide.** `notification_setting` holds each
  user's own channel choices, so it was cleared. The school-wide switches live
  in `system_configuration`.

## Still to do

- [x] Demo accounts created 2026-12-09:
  - Demo Receptionist, through `db.EnsureStaff`;
  - Demo Parent, with Demo Student (a username login, in JCA Starters);
  - Demo Teacher, a contact record only.

  The staff and parent logins are plus-aliases of the academy's own Gmail, so
  their mail reaches the academy. The exact sign-ins are kept out of this public
  vault.

  The parent and student got the same records the console's Register Student
  writes, and no payment, credit or attendance. They were made by a one-off
  helper built from `main` and run on the server, which was then deleted. Their
  passwords were generated locally and never printed. They exist only on the
  server, as hashes, and in a private file in the user's workspace, outside every
  repo. There is deliberately no demo admin.
- Delete `~/data/jtrax.pre-wipe-20261209.db` once the academy has run for about
  two weeks with nothing missing.
- [x] Make the demo seed opt-in for local files too. `seedConfig` now seeds
  only with `JTRAX_SEED=1`, local or remote (jtrax-backend PR #136, merged as
  `1dfdfa6`). It was deployed with `./deploy.sh all` on 2026-12-09, which also
  brought the portal and console up to date from their 15 October builds. After
  the restart the live database still held exactly its 4 accounts, so the gotcha
  above no longer applies to production.

## Secrets

None recorded here. The staff passwords are the academy's own.

Related: [[backups-with-litestream]] · [[jtrax-on-lightsail]] ·
[[staff-accounts-on-the-deployed-database]]

Tags: #ops #production #data
