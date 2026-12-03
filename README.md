# Drift Linux desktop updates

Drift 0.6.5 and later read `update-signed.json` and verify its detached signature against the release key shipped with Drift. Use **Control → Updates → Check now** to see release notes, sizes and available signed packages.

## Drift desktop 0.6.5

The 0.6.5 installer already includes this version. On an older installation, download [`drift-desktop_0.6.5_all.deb`](updates/drift-desktop_0.6.5_all.deb?raw=true), verify its SHA-256 against [the checksum](updates/drift-desktop_0.6.5_all.deb.sha256), and install the local package with `sudo apt install ./drift-desktop_0.6.5_all.deb`. Sign out and back in after installation.

Debian system and security updates continue to use APT.

## Drift desktop 0.6.4

Adds the GitHub update check and the Updates settings page. The 0.6.4 offline installer already includes this desktop version.

If you already have Drift installed, download [`drift-desktop_0.6.4_all.deb`](updates/drift-desktop_0.6.4_all.deb?raw=true), check its SHA-256 against [the checksum file](updates/drift-desktop_0.6.4_all.deb.sha256), and install the downloaded package with `sudo apt install ./drift-desktop_0.6.4_all.deb`. Sign out and back in to start the updated desktop.
