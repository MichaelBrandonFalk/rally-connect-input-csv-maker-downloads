# Rally Connect Input CSV Maker Public Mapping Page

Public download and reference page for Rally Connect Input CSV Maker.

Site URL: https://michaelbrandonfalk.github.io/rally-connect-input-csv-maker-downloads/

This site publishes the current macOS, Windows, and Linux Mint app packages plus the mapping guide and mapping spreadsheet. It does not publish raw Connector/CVP knowledge-base databases as separate downloads, private source files, or generated outputs.

Current app download:

- `downloads/Rally Connect Input CSV Maker V1_60 macOS Apple Silicon.zip`
- `downloads/Rally Connect Input CSV Maker V1.60 Windows x64.zip`
- `downloads/Rally Connect Input CSV Maker V1.60 Linux Mint amd64.deb`
- `downloads/Rally Connect Input CSV Maker V1.60 Linux Mint x64.tar.gz`

Current mapping downloads:

- `downloads/Rally Connect Input CSV Maker Mapping Guide V1_57.pdf`
- `downloads/Rally Connect Input CSV Maker Mapping Reference V1_57.xlsx`

Description last updated: December 8, 2026 - V1.60.
Mapping documents last updated: November 9, 2026 - V1.57.

V1.60 is a packaging-only Sweet Suite integration. Existing mappings are unchanged.

Sweet Suite appId: `rally-connect-input-csv-maker-downloads`.
Manifest: https://michaelbrandonfalk.github.io/rally-connect-input-csv-maker-downloads/sweet-suite-release.json

The manifest lists only the main app, not Lite or mapping documents. Per-record versions,
OS, architecture, format, direct HTTPS URL, and SHA-256 identify exact published bytes.
Use `scripts/generate_sweet_suite_manifest.py` in the app source repository after all
new downloads are published. It verifies remote byte hashes before writing this file.
Publish artifacts first, then the verified manifest. Preserve all older packages.

Installed identities: macOS keeps `com.michaelbrandonfalk.rally-connect-input-csv-maker.v1-58`
stable from V1.60 onward (legacy public aliases `.v1-52` through `.v1-58`). Windows uses
the existing portable executable `rally-connect-input-csv-maker.exe`, ProductName
`Rally Connect Input CSV Maker`, with ProductVersion and a sidecar; there is no installer
or uninstall-registry identity. Linux DEB Package remains `rally-connect-input-csv-maker`.
The portable `app-version.json` is beside the executable in Mac Contents/MacOS,
Windows and Linux portable `app/`, and DEB `/opt/rally-connect-input-csv-maker/`.

V1.60.0 verification: 155 tests on macOS, Windows CI, and Linux CI; Mac ZIP extraction,
arm64 binary/plist/signature/runtime checks; native Windows ProductVersion and GUI smoke
test; Linux amd64 DEB Package/Version, extracted-install sidecar, and GUI smoke tests.
All four public final files were downloaded in full and SHA-256 compared before manifest publication.
