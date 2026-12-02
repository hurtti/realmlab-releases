# realmlab-releases

Signed release files for RealmLab, a desktop toolkit for Realm of the Mad God. This repository holds only the
release binaries and data tables, with their release notes; it contains no source code.

- `v<version>` releases: the app (`realmlab.exe`, `realmlab-recorder.exe`, `rl-assets.exe`, `rl-cli.exe`).
- `data-<n>` releases: protocol tables for a game build (`packets.toml`, `keys.toml`).

The app does not trust this page or the files here on their own. Every update is listed in a manifest signed with
the project's ed25519 release key, and the app checks that signature and each file's sha256 against the key built
into it before it uses anything. A file that does not match is refused.
