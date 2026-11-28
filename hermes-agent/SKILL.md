---
name: hyper-bots-export
description: Pack the Hermes profiles the person picks into one ZIP file that Hyper Bots can import. Use when the person asks to move, export or copy their Hermes agents to Hyper Bots.
---

# Pack Hermes profiles for Hyper Bots

Hyper Bots turns each Hermes profile into a bot. It reads the same files Hermes keeps in its home folder, so the job is only to copy the right files into a ZIP, with the same folder layout. Nothing is sent anywhere: the file stays on this computer until the person picks it in Hyper Bots.

## Steps

1. Find the Hermes home folder: `$HERMES_HOME` when it is set, otherwise `~/.hermes` (on Windows, `%LOCALAPPDATA%\hermes`). The default profile lives at the top of that folder; named profiles live in `profiles/<name>/`.
2. List the profiles you found (the default one and every folder in `profiles/`) and ask the person which ones to pack. Pack only those.
3. For each chosen profile, copy only these, when they exist, keeping their paths relative to the Hermes home folder:
   - `config.yaml`, `profile.yaml` and `SOUL.md`
   - `memories/MEMORY.md` and `memories/USER.md`
   - the `skills/` folder and `.bundled_manifest`
   - `cron/jobs.json`
4. Never copy secrets or history: leave out `.env` and every `.env.*` file, `auth.json`, `state.db`, `sessions/`, `logs/`, caches, private keys and anything with a token or password in it. Hyper Bots asks the person for keys again on its side.
5. Write the ZIP to the Downloads folder as `hermes-for-hyper-bots-<date>.zip`, with the copied files at its top level (`config.yaml`, `profiles/<name>/...`), not inside an extra parent folder other than one optional `.hermes/`.
6. Tell the person the file name, how many profiles went in, and that the next step is to choose this file in Hyper Bots, under Import > Hermes Agent > ZIP file. Delete any temporary copy you made, but never touch the original Hermes folder.
