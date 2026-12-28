# Upstream and local changes

Upstream: ptsochantaris/trailer. `main` mirrors it and is never edited. `local` is the
upstream release tag `v1.9.0` plus the MacPorts-only changes below, tagged `v1.9.0-local<NN>`.

| Change | Source | For upstream |
|---|---|---|
| Remove the Sparkle updater (MacPorts owns upgrades) | ours | no |
| Install as "Trailer (eejd)" with its own bundle identifiers and data | ours | no |
