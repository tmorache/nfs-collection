# NFS Collection for PS Vita

An unofficial Need for Speed launcher and offline encyclopedia by **IncidentElectron**. Browse cars and upgrades from **Underground (2003), Underground 2 (2004), Most Wanted (2005), and Carbon (2006)**, or launch the Vita ports you've installed separately.

> **No games, ports, or original game files are included.** The encyclopedia and wallpapers work on their own. To play a game, install a compatible Vita port and supply the required files from your own copy of that game.

**[Download NFS Collection 1.2.0 (.vpk)](https://github.com/tmorache/nfs-collection/releases/download/v1.2.0/NFS-Collection-1.2.0.vpk)** · [Release notes](https://github.com/tmorache/nfs-collection/releases/tag/v1.2.0) · [VitaDB](https://www.rinnegatamante.eu/vitadb/#/info/2026) · [PSVitaAlive](https://vegettosan.github.io/PSVitaAlive/app.html?title_id=NFSCOLHUB) · Also on VitaForge

## Screenshots

<p>
  <img src="https://raw.githubusercontent.com/tmorache/PSVitaAlive/b5c8b4f463423a902611b3b145760cbf53a861bc/web/assets/nfs-collection-06-eclipse-drift.jpg" width="410" alt="Underground game page with a green Mitsubishi Eclipse drift wallpaper">
  <img src="https://raw.githubusercontent.com/tmorache/PSVitaAlive/b5c8b4f463423a902611b3b145760cbf53a861bc/web/assets/nfs-collection-07-upgrade-unlocks.jpg" width="410" alt="Upgrade Unlocks page in the NFS Collection encyclopedia">
</p>

*Both images were captured on a PS Vita running NFS Collection 1.1.0.*

## What’s inside

- **Four game pages.** Press D-pad Up or Down to cycle through each game’s wallpapers. The launcher remembers your pick.
- **Visible Games.** Use **Select → Settings → Visible Games** to choose which titles appear on the main pages and in the encyclopedia.
- **Music from installed games.** Use **Select → Music Setup** to play soundtracks from compatible game files already on your Vita. No music is bundled.
- **Car encyclopedia.** Search and filter cars, browse in career unlock order, and compare stock in-game ratings.
- **Underground race routes.** Open **Tracks** in the Underground encyclopedia to search routes and see where they appear in career mode.
- **Upgrade Unlocks.** Look up performance and visual upgrades by career progress or by part. Unresolved or conflicting requirements are flagged.

## Get started

1. On a homebrew-enabled PS Vita, install `NFS-Collection-1.2.0.vpk` with VitaShell. To browse the encyclopedia or wallpapers, that's all you need.
2. To play a game, pick **one** port for that title below. Follow its developer's instructions for the VPK, original game files, and any prerequisites. Different ports can require different editions or patches.
3. Open the port from its **own Vita home-screen (LiveArea) bubble** first. Then open NFS Collection. If there’s no saved link and only one known port matches, the launcher links it automatically. Otherwise, press **Select → Game Ports** to rescan or choose an installed port. Then use **Play**.

### Game ports and setup guides

These are independent projects. The links go to the port developers’ instructions, not to downloads of the original games. This is a starting list, not a claim that every port build has been tested with the launcher.

| Game | Vita port | Original copy required by that port |
| --- | --- | --- |
| Underground (2003) | [UG1VITA · NDRWhun](https://github.com/NDRWhun/UG1VITA) | PC v1.4, US or European |
| Underground 2 (2004) | [NFSUG2_VITA · danos-x5](https://github.com/danos-x5/NFSUG2_VITA) | US PC v1.2; check the executable version in the guide |
| Underground 2 (2004) | [NFSUG2 Revived · unclejahjah](https://github.com/unclejahjah/NFSUG2Revived-vita) | US PC v1.2; follow Revived’s own setup guide |
| Underground 2 (2004) | [Vita Edition · elmnt22](https://github.com/elmnt22/vita-nfsu2) | PC v1.2; follow this port’s data preparation steps |
| Most Wanted (2005) | [nfsmw-vita · germanalvarez15](https://github.com/germanalvarez15/nfsmw-vita) | PS2 Black Edition, NTSC-U (`SLUS-21351`), not the 2012 Vita game |
| Carbon (2006) | [NFSCVita · Swisha33](https://github.com/Swisha33/NFSCVita) | PC v1.4; the guide specifies the exact executable |

## If a game won’t launch

- **It doesn’t open from its own Vita bubble:** Check the port developer’s instructions for the required edition, data folder, and dependencies. The launcher does not install or configure the port.
- **It opens on its own, but NFS Collection can’t find it:** Try **Select → Game Ports → Rescan**, then **Link an Installed App**. If the picker still can’t find it or says “Could not read installed apps,” [open an issue](https://github.com/tmorache/nfs-collection/issues/new) with your launcher version, the exact port name and version, the game page and error message, and what happens when you launch the port directly. Please don’t attach original game files.
- **Unsure which NFS Collection build you installed?** Open **Select → About** and look for **1.2.0**. VitaShell may show the internal app version **02.35** for title ID `NFSCOLHUB`. The GitHub release includes a [SHA-256 checksum](https://github.com/tmorache/nfs-collection/releases/download/v1.2.0/SHA256SUMS.txt) is available.

## Credits

NFS Collection is an independent fan project by **IncidentElectron**. Thanks to the port developers for their work on the games. AI tools assisted with development and some artwork. Need for Speed and related names belong to their respective owners. This project is not affiliated with Electronic Arts or Sony
