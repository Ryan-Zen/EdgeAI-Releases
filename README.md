# EdgeAI for Windows

This repository hosts signed update manifests and release files for the 64-bit Windows edition of EdgeAI. The application source code is private.

## Update EdgeAI

1. Open **Diagnostics and Logs** in EdgeAI and go to **Software Update**.
2. Check for updates and review the release notes and download size.
3. Save your work, stop any active tasks, and select **Update and Restart**.

EdgeAI verifies the signed manifest and downloads only files that changed. Your models, settings, scripts, and recordings stay on your computer. You can download updates without a GitHub account.

## Release files

The updater reads `stable.json` or `beta.json` after the first release on that channel. Each `.bin` asset is named after its SHA-256 hash and contains one file for the updater. Use the app to install updates.

The [updater test](https://github.com/Ryan-Zen/EdgeAI-Releases/releases/tag/edgeai-smoke-v1) contains a signed test manifest and a sample text file. It runs separately from both release channels and includes no installer.
