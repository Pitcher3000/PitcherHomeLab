# PitcherHomeLab

A compact, low-power local media server built around a Fujitsu FUTRO S940 thin client.

## Current build

| Component | Installed configuration | Status |
| --- | --- | --- |
| System | Fujitsu FUTRO S940 | Installed |
| Mainboard | Expected D3543-A1; revision to be verified | In service |
| Processor | Intel Pentium Silver J5005 | In service |
| Operating system | Debian 13 `trixie` (stable), kept current through normal updates | In service |
| Memory | 16 GB using two Samsung 8 GB DDR4 SO-DIMMs | Fully operational at the CPU-supported DDR4-2400 rate |
| System storage | 256 GB Western Digital PC SA530 M.2 2280 SATA SSD | Passed, unlocked, and in service with an insulated custom standoff |
| Media storage | 8 TB HGST HUS728T8TALE6L4 3.5-inch 7,200 RPM SATA HDD | Fully operational local media library; SMART extended test passed and observed wear is minimal |
| Auxiliary storage | 1 TB Verbatim Vi550 S3 2.5-inch SATA SSD | Installed in a generic ICY BOX USB enclosure; initial SMART attributes healthy |
| Cooling | Passive factory cooling with Arctic MX-6 thermal compound | 41°C idle baseline |

The hardware installation was completed on 2026-10-02. The planned storage and local media-server transition was completed on 2026-10-20: the 8 TB library is in use for personally preserved media, Jellyfin provides local media access, and tiered storage orchestration keeps the library organized. All roadmap phases are now complete. The storage migration, thermal refresh, service architecture, and initial SMART audit are documented in [BUILD_LOG.md](BUILD_LOG.md). Future expansions are planned but intentionally unspecified.

## Media-service architecture

- The 8 TB HDD is the local library for personally preserved media.
- Jellyfin runs locally to provide access to that library.
- Tiered storage orchestration stages new media on the scratch tier and organizes it into the archive library.
- Intel Quick Sync hardware acceleration supports working transcoding and encoding with minimal integrated-GPU usage.
- A dedicated 10 m Cat6 Ethernet cable, rated for gigabit networking, replaces the former 100 Mbit/s 2.4 GHz repeater bridge.
- Media files remain separate from service configuration, metadata, and backup data; this repository deliberately does not publish service endpoints, network layout, library paths, credentials, or media inventory.

## Public site

The build is also published at [lewis.support](https://lewis.support), with the hardware table, roadmap timeline, and release notes. The [Lab page](https://lewis.support/lab) is an interactive, sanitized simulator of the control plane: telemetry gauges, a service-health grid, event simulators, and a runbook knowledge base. Every hostname and address on the site is a documentation placeholder. Site changes are recorded in [BUILD_LOG.md](BUILD_LOG.md).

## Project principles

- Prefer reversible upgrades and documented test results.
- Verify component identity and health before trusting them with data.
- Keep a known-good boot path during storage experiments.
- Measure stability, temperatures, power use, and storage performance after each phase.
- Treat a single 8 TB disk as capacity, not as a backup.
- Prefer reversible installation workarounds over permanent motherboard modification.

## Everyday services update

The [v1.2 update](https://lewis.support/releases/v12-a-more-useful-everyday-homelab) covers notes, tasks, PDF tools, private Git hosting, per-device DNS filtering and MCP authentication. Read the [versioned article](posts/2026-11-03-everyday-homelab.md) for the dated checks and remaining recovery work. The blog header now includes a Home link at mobile widths; its Onepage source snapshot is in [site/header](site/header/).

## Home services and recovery update

The [v1.3 update](https://lewis.support/releases/v13-a-lab-thats-easier-to-run) covers recipe and pantry tools, the reorganized knowledge base, authenticated MCP checks, and weekly encrypted backups. The [versioned article](posts/2026-11-13-operating-the-homelab.md) separates verified results from the pending shopping-list sync and full restore drill.

## Local HTTPS, Open Banking, and household automation update

The [v1.4 update](https://lewis.support/releases/v14-local-https-open-banking-and-household-automation) covers the local-only wildcard HTTPS reverse proxy, native EU Open Banking sync in Actual Budget, the connected Grocy–Mealie–OpenFamily household workflow, closed R2 backup gaps, and the server-wide AI agent operating rulebook. Read the [versioned article](posts/2026-11-25-local-proxy-and-household-automation.md) for the sanitized architecture summary.

## A job aggregator for my wife

The v1.5 update adds a private job aggregator: five job APIs feed an n8n workflow, AI-assisted ranking narrows the review queue, and a FastAPI/SQLite board tracks saved, applied and hidden listings. The initial scan fetched 1,169 listings, scored 64 new candidates and left 44 visible on the board. The workflow is active for Monday mornings and includes an email digest; the first on-demand execution succeeded. The new app is included in the existing backup scope, with backup and restore verification still pending.


Read the [versioned article](posts/2026-12-02-a-job-aggregator-for-my-wife.md) for the architecture, initial checks and remaining recovery work.
