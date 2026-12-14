# Rainscar

[**Download Rainscar 0.14 for Windows x64 (53.4 MB)**](https://github.com/CaleMediaDev/rainscar-client/releases/download/v0.14/Rainscar-Client-0.14.zip) · [Release notes and checksum](https://github.com/CaleMediaDev/rainscar-client/releases/tag/v0.14)

Join a friend’s island on the same LAN or private VPN. **No invite code is needed.** This client works with host 0.13. Anyone who can reach the host on that private network can join.

## Automatic updates

Already using 0.13 or earlier? Download the ZIP above once, extract it into a new folder and use **RainscarJoin.exe** from that folder each time you play. You can make a desktop shortcut to it.

The launcher checks for a newer release when it opens. If an update is available, it downloads the full ZIP, verifies the update signature and file hashes, then opens the new version. The launcher uses the installed copy if GitHub is unavailable. There is no update service running in the background.

## Join a game

1. Download **Rainscar-Client-0.14.zip** above. Right-click it and choose **Extract All**.
2. Open the extracted folder and run **RainscarJoin.exe**. Keep the **Game** folder beside it.
3. Select the island from the list and click **Join**. A single LAN result is selected automatically on first use. Keep the launcher open while you play.

If the island does not appear, click **Refresh** or enter the host’s private IPv4 address in the same box. Your host can click **Copy address**. Over a VPN, use the host’s VPN address. The launcher remembers the last address.

**Network sharing is automatic and upload is uncapped.** While playing, the client offers to relay public world updates to other players. This can use significant data. Relay peers can see each other’s private network addresses. Only join hosts you trust. Close the game or select **Disconnect** to stop sharing.

## Mouse sensitivity

Press **Esc → Settings → Mouse sensitivity**. Start at 100% and try 50% for a high-DPI mouse. This setting is independent of stick sensitivity.

## Getting started

Press **I** for inventory, **K** for crafting, **J** for building and **M** for the map. See **CONTROLS.txt** in the extracted folder for Xbox and keyboard controls.

After a server restart, click **Join** again. The launcher remembers the island’s identity on first use. If it changes, check with your host. Keep profile files private.

The Windows executables have no Authenticode signature. This client requires Windows 10 or 11 x64, Direct3D 11 and .NET Framework 4.8. The game is distributed through [Releases](https://github.com/CaleMediaDev/rainscar-client/releases/latest). GitHub’s source archives contain only the repository documentation.
