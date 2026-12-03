# Drift Linux desktop updates

Drift 0.6.4 checks the version in this repository once after sign-in when online. Use **Control → Updates → Check now** for a manual check.

## Drift desktop 0.6.4

Adds the GitHub update check and the Updates settings page. The 0.6.4 offline installer already includes this desktop version.

If you already have Drift installed, download [`drift-desktop_0.6.4_all.deb`](updates/drift-desktop_0.6.4_all.deb?raw=true), check its SHA-256 against [the checksum file](updates/drift-desktop_0.6.4_all.deb.sha256), and install the downloaded package with `sudo apt install ./drift-desktop_0.6.4_all.deb`. Sign out and back in to start the updated desktop.

For future desktop updates, commit the new package and checksum alongside an updated `update.json`. Debian system and security updates continue to use APT.
