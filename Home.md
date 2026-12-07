# RungVault wiki

![RungVault main window](images/02-main-history.png)

RungVault is a self-hosted vault for industrial automation backups (PLCs, HMIs, drives, managed switches). This wiki documents what is **actually delivered** in the current version; planned features are marked as such.

| Page | Content |
| --- | --- |
| [About](About) | What RungVault is and is not, status and license |
| [Installation](Installation) | Run the Server edition (Docker, or a Linux host or LXC container with the install wizard) or the Windows app, or from source |
| [User guide](User-guide) | A tour of the application, with screenshots |
| [Licensing](Licensing) | Evaluation, license states, limits, activation (also offline) |
| [Backup and restore](Backup-and-restore) | Archives, encryption, restore, schedule |
| [Concepts](Concepts) | Hierarchy, versions, states, deduplication |
| [Configuration](Configuration) | Settings and data locations |
| [API reference](API) | REST endpoints |
| [File formats](File-formats) | The format registry |
| [Architecture](Architecture) | Code layout and design decisions |
| [Security](Security) | Current protections and what is not there yet |
| [HTTPS](HTTPS) | TLS in front of the server, with a ready-made Caddy setup |
| [Connected mode and synchronization](Sync) | Local copy kept in step with a server |
| [Review, handover and comparison](Review-and-handover) | Approval flow, notifications, handovers, text diff |
| [Roadmap and status](Roadmap) | What works today, what is next |
| [Development](Development) | Build, test, contribute |
| [FAQ](FAQ) | Common questions |

The full design is in [`docs/phase-1-design.md`](https://github.com/Installation-04/RungVault/blob/main/docs/phase-1-design.md). Le [README en français](https://github.com/Installation-04/RungVault/blob/main/README.fr.md) présente le produit.
