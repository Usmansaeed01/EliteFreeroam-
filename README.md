# Elite Freeroam

GTA V Multiplayer — Elite Freeroam launcher updates.

The launcher checks `update.json` (full) or `update-lite.json` (lite)
in this repository on every start. It compares each file's SHA-256 hash
with the local copy and downloads only the files that changed — the
launcher exe is downloaded in full only when the exe itself changed.
Downloads are verified against their SHA-256 hashes and applied
automatically through `Update.EFR.exe`.

Join our Discord: https://discord.gg/u3nz4CBnwK

The displayed launcher version comes from `version.txt` in this
repository, so a version bump alone never forces a full exe download.
