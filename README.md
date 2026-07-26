# GymOS Desktop — releases

Distribution channel for the **GymOS Desktop** Windows app. This repository holds no source code;
it exists only to serve installers and the auto-update manifest publicly.

## Installing

Download the latest `GymOS_<version>_x64-setup.exe` from
[Releases](https://github.com/ergishasani/gymos-desktop-releases/releases/latest) and run it.

The installer is self-contained — it bundles a Java runtime, PostgreSQL, and the backend, so nothing
needs to be installed first. Windows may show a SmartScreen "unknown publisher" warning, as the
installer is not yet code-signed.

## Updating

Installed apps update themselves. On launch the app reads
[`latest.json`](https://github.com/ergishasani/gymos-desktop-releases/releases/latest/download/latest.json)
from the newest release, and if a newer version exists it prompts, downloads, verifies the signature
against the public key built into the app, installs, and restarts.

## For maintainers

Releases here are published automatically by the `Desktop installer` workflow in the private
`ergishasani/Gym-Os` repository, triggered by pushing a `desktop-v*` tag. Do not create releases
here by hand — the updater requires each one to carry a `latest.json` whose signature matches the
installer, and that signature is produced during the build.
