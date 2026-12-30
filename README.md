# EdgeAI for Windows

[Download EdgeAI 0.1.1 for Windows x64](https://github.com/Ryan-Zen/EdgeAI-Releases/releases/download/v0.1.1/EdgeAI-win-x64.zip) · [SHA-256 checksum](https://github.com/Ryan-Zen/EdgeAI-Releases/releases/download/v0.1.1/EdgeAI-win-x64.zip.sha256) · [Release notes](https://github.com/Ryan-Zen/EdgeAI-Releases/releases/tag/v0.1.1)

## First installation

Extract the entire ZIP into a writable folder, open the **EdgeAI** folder, and run `EdgeAI.exe`. Keep `dependencies`, `SHA256SUMS.txt`, and `EdgeAI.update.json` in place. The download includes the Windows runtime and the built-in updater. Supply your own license and models.

## Update an existing installation

1. Open **Diagnostics and Logs** and go to **Software Update**.
2. Select **Check for Updates** to review the version, release notes, and download size.
3. Save your work, stop active tasks, and select **Update and Restart**.

The updater checks a signed manifest, downloads changed files, and verifies them before installation. It leaves your settings, models, scripts, and recordings in place. Downloads do not require a GitHub account.

## Repository contents

This public repository distributes the closed-source Windows application. For a fresh installation, use the ZIP linked above. The `.bin` files in the update releases are individual application files named by their SHA-256 hashes. EdgeAI selects them using the [stable manifest](stable.json).

The [updater test](https://github.com/Ryan-Zen/EdgeAI-Releases/releases/tag/edgeai-smoke-v1) uses a sample text file and a separate test manifest.
