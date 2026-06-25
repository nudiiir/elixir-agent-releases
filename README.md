# elixir-agent-releases

Public release assets for the **ChifaPlus** elixir-agent (`BarcodeServer.exe`).

These binaries are served to the desktop agent by the controlino auto-update
checker (`/api/updates/agent/checker`). Each GitHub release tag `agent-vX.Y.Z`
carries the signed `BarcodeServer.exe` asset whose SHA-256 + size are recorded
in the controlino `app_releases` table.

The agent verifies the SHA-256 of every download before applying it.
