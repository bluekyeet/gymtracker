# Sync protocol

See DESIGN.md section 7 and `docs/WEBSERVER.md`.

## Server Identity (`server_id`)
- A permanent `server_id` is stored in the database and returned via `GET /v1/health`.
- Clients remember the `server_id` of the server they last synchronized with.
- Connecting to a different server (including a rebuilt server with an empty database) resets the pull cursor, marks local records as needing upload, and prompts the user before uploading local data.
- Disconnecting or changing servers never automatically deletes local workouts.

Exercise changes preserve both the built-in `muscleGroup` enum and the optional free-form `customGroup` label so user-created muscle groups survive push/pull sync.

## One active split
- A user has at most one active split. Switching it on a client queues an upsert for every split whose `isActive` flag flipped: the newly active one and the one switched off.
- The server enforces the rule as well: when an applied split upsert leaves that split active, every other active split of the user is switched off in the same transaction, with its own revision bump and change row. Devices that pull therefore always see the old split deactivated, even if an older client pushed only the new one.
