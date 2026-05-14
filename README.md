# Wolfy-releases

This repo only hosts signed binary artifacts and the auto-update manifest for
[Wolfy](https://github.com/arvindavidson/Wolfy). The source lives in the
private repo; this one exists because Tauri's `updater` plugin needs to fetch
the manifest unauthenticated.

## Install Wolfy

Grab the latest installer from the [Releases](https://github.com/arvindavidson/Wolfy-releases/releases/latest)
page:

- `Wolfy_X.Y.Z_x64-setup.exe` — NSIS (smaller)
- `Wolfy_X.Y.Z_x64_en-US.msi` — MSI (IT-friendly)

After first install, future versions auto-prompt with a toast on launch.

## Verifying

Each artifact ships with a `.sig` minisign signature. Wolfy embeds the public
key at build time and verifies before swapping in any update — you don't need
to verify manually unless you're debugging.
