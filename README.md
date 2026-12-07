# Kios for Mac releases

Download Kios at [meetkios.com](https://meetkios.com).

This repository holds only the signed and notarized Kios for Mac installers and the update feed that installed copies of Kios check for new versions. It contains no source code.

- `Kios-<version>-arm64.dmg`: installer for Apple silicon Macs. Open it and drag Kios to Applications.
- `Kios-<version>-arm64-mac.zip`: the update that Kios downloads and installs on its own.
- `kios-update-darwin-arm64.json`: the update feed. Kios reads the copy attached to the latest release.

Every release is signed with the Developer ID of Tandem Holding ApS (SR6B688X96), so macOS permissions such as Full Disk Access carry over when Kios updates.
