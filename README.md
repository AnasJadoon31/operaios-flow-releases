# OPERAIOS Flow app: releases

This repository holds only the installers and update files of the OPERAIOS Flow app (the desktop agent that runs on a hotel PC). It contains no source code.

- **Installer:** download `OperaFlow-Setup-<version>.exe` from the latest release.
- **Updates:** the app checks the latest release itself, downloads the new installer in the background and installs it at night, when no flow is running. It installs an update only if the file's signature (`.sig`, next to it) verifies against the key built into the app.
- **Files in a release:** the installer, `latest.yml` (what the updater reads) and `<installer>.sig` (the signature).

Questions: ask your OPERAIOS contact.
