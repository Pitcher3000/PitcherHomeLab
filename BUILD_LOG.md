# Build log

## 2026-10-02 — Hardware & Storage Update: Futro S940 Storage Expansion, Thermal Refresh & Health Audit

### System and thermals

- **Host:** `doniserver`, a fanless Fujitsu FUTRO S940.
- **Thermal refresh:** Removed the factory thermal interface material and applied Arctic MX-6. The passive, fanless system stabilized at a 41°C idle baseline.
- **M.2 mounting:** Installed an insulated custom M.2 standoff. The SSD sits flat and firmly seated, with no mechanical flex at the connector pins.

### OS and storage architecture

- **Disk expansion:** Cloned the installation block-for-block to the replacement 256 GB SSD with `dd`.
- **Partition repair and expansion:** Repaired the backup GPT headers at the new disk boundary with `sgdisk` and expanded the `ext4` root filesystem to the full 237.6 GiB usable capacity.
- **Swap architecture:** Removed the legacy `sda3` disk swap partition and created a persistent 4 GB `/swapfile` with the following `/etc/fstab` entry: `/swapfile none swap sw 0 0`.
- **Boot optimization:** Removed the orphaned swap-partition UUID from `/etc/fstab`, resolving a 90-second systemd dependency timeout during boot.
- **Headless access:** Enabled the SSH daemon and verified that it remains enabled across boot targets with `systemctl enable --now ssh`.

### Storage health audit

The USB enclosures did not return complete ATA output registers, so their overall `PASSED` results are attribute-based assessments. The individual attributes and self-test logs below remain available through SMART passthrough.

#### Primary boot SSD — 256 GB Western Digital PC SA530 (`/dev/sda`)

Source: `smartctl /dev/sda`

| Check | Result |
| --- | --- |
| Overall SMART assessment | `PASSED` |
| Reported remaining life | Approximately 96%–97%, based on vendor attributes 173 and 201 |
| Reallocated sectors (ID 5) | `0` |
| Runtime bad blocks (ID 183) | `0` |
| Reported uncorrectable errors (ID 187) | `0` |
| Interface CRC errors (ID 199) | `0` |
| Drive temperature (ID 194) | 29°C idle; 61°C recorded lifetime maximum |
| Power-on time (ID 9) | 9,468 hours, approximately 1.08 years |
| Power cycles (ID 12) | 2,339 |

#### Auxiliary SSD — 1 TB Verbatim Vi550 S3 (`/dev/sdb`)

| Check | Result |
| --- | --- |
| Attribute-based SMART assessment | `PASSED` |
| SMART self-test history | No self-tests logged |
| Available reserved space (ID 232) | Normalized value `100` |
| Wear-leveling count (ID 177) | Raw value `0` |
| Reallocated sectors (ID 5) | `0` |
| Current pending sectors (ID 197) | `0` |
| Offline uncorrectable sectors (ID 198) | `0` |
| Program/erase failures (IDs 175, 176, 181, and 182) | `0` |
| Interface CRC errors (ID 199) | `0` |
| Drive temperature (ID 194) | 25°C |
| Power-on time (ID 9) | 135 hours |
| Power cycles (ID 12) | 125 |

#### Media HDD — 8 TB HGST HUS728T8TALE6L4 (`/dev/sdc`)

| Check | Result |
| --- | --- |
| Attribute-based SMART assessment | `PASSED` |
| Extended offline self-test | Completed without error at 55,931 lifetime hours |
| Reallocated sectors (ID 5) | `0` |
| Reallocated events (ID 196) | `0` |
| Current pending sectors (ID 197) | `0` |
| Offline uncorrectable sectors (ID 198) | `0` |
| Interface CRC errors (ID 199) | `0` |
| Drive temperature (ID 194) | 38°C; recorded range 18°C–48°C |
| Power-on time (ID 9) | 55,942 hours, approximately 6.38 years |
| Power cycles (ID 12) | 15 |

These readings form the post-migration baseline. Remaining cold-boot, sustained-load, SSD self-test, and periodic monitoring tasks are tracked in [ROADMAP.md](ROADMAP.md).

## 2026-10-20 — Local media-library transition complete

The 8 TB HDD is fully operational as the local media library for personally preserved media, completing the planned storage and media-server transition.

### Service architecture

- Jellyfin runs locally to provide media access.
- Tiered storage orchestration organizes library content across the scratch and archive tiers.
- The media library is kept separate from service configuration, metadata, and backup data by design.

This public build log intentionally excludes service URLs, network configuration, filesystem paths, credentials, media inventory, and personally identifying media details. The historical validation and acceptance notes retained in the roadmap are not outstanding phase gates.

## 2026-10-20 — Current scope complete

All roadmap phases (0–5) are complete for the current homelab scope. Jellyfin transcoding and encoding have been verified with Intel Quick Sync hardware acceleration, using minimal integrated-GPU resources. Future expansion is planned but intentionally unspecified.

### Memory validation

The two installed 8 GB DDR4 SO-DIMMs are compatible and fully operational at the CPU-supported DDR4-2400 rate. The prior mixed-memory compatibility and stability risk is resolved and has been removed from the active risk register.

### Storage validation

The refurbished 256 GB SATA system SSD has passed validation and is not security-locked. The 8 TB media HDD is operational; its observed wear is minimal, and its previously recorded SMART extended self-test completed without error. The resolved SSD-lock and HDD-wear risks have been removed from the active risk register.

### Network uplink

The former 100 Mbit/s 2.4 GHz repeater bridge has been replaced with a dedicated 10 m Cat6 Ethernet cable rated for gigabit networking. This improves the physical uplink without disclosing local addressing, service endpoints, or network topology.

## 2026-10-25 — Public site update: v1.1 case study, Lab simulator, and content sanitization

The public project site was updated through the Onepage beta MCP. This entry records what changed on the site; it does not change the hardware or service baseline above.

### Published content

- **v1.1 case study:** "Engineering a resilient, frontier-model-governed homelab", published as a Releases entry (Phase 6 — Hardening and AI operations). It covers four design areas:
  - zero-trust remote access: outbound-only tunnels, OIDC identity, and FIDO2 passkeys instead of forwarded router ports
  - three-tier storage: an M.2 SATA system tier, a 1 TB SSD scratch tier for transcode and staging writes, and the 8 TB HDD archive tier
  - Intel Quick Sync transcoding on the J5005's UHD Graphics 605
  - out-of-band AI operations: tool-less conversational models, kept apart from an allow-listed FastMCP operations server
- **Lab page (`/lab`):** an interactive, sanitized replica of the control plane with:
  - simulated telemetry gauges (CPU load, core temperature, memory, scratch-SSD endurance) seeded from real host baselines
  - a service-health grid in seven groups: edge access, media engine, transcode acceleration, storage orchestration, SMART health monitoring, AI operations, and control plane
  - event simulators for a transcode burst, SMART diagnostics, and a FIDO2 sign-in, each streaming console output
  - a knowledge base with three runbooks: KB-01 relying-party alignment behind reverse proxies, KB-02 scratch-buffer wear-leveling, and KB-03 sandboxed agent architecture
- **Navigation:** the shared header now links Hardware, Roadmap, Releases, and Lab. Anchor links use `/#…` so they work from every page.

### Sanitization rules applied

- Service groupings were derived from the running container list and host telemetry, read through the homelab MCP in read-only mode. Configuration reads through that MCP return only redacted summaries.
- Download, indexing, scraping, and personal side-project services are omitted from all public pages.
- Third-party library-organization tool names were removed from the home-page specs table, the home-page SEO description, and the v1.0 release entry. They were replaced with the same abstracted descriptions the Lab page uses: local streaming media server, tiered storage orchestration, and archive tier.
- Every hostname, address, and identifier on the site is a documentation placeholder: `example.com`, `idp.example.com`, `auth.internal.corp`, RFC 5737 `192.0.2.x`, and `client_id=<redacted>`.
- After publishing, the live HTML of every page was scanned for restricted terms; none were found.

### Site template fixes

- Release pages now show the release date as `YYYY-MM-DD` instead of a raw ISO timestamp.
- The Lab page's above-the-fold content renders before JavaScript loads. The sandbox status pill now wraps at phone widths.
- Shared site components: the button component can act as a click button, and the status pill gained an optional wrapping mode. Existing uses are unchanged.

Open item: the v1.1 entry has no cover image yet, so the site shows a placeholder.

## 2026-11-03 — v1.2 everyday services and blog navigation

Published [v1.2 — A more useful everyday homelab](https://lewis.support/releases/v12-a-more-useful-everyday-homelab) through the Onepage MCP after reviewing the private KB over SSH.

- Covers Trilium Notes, Vikunja and Stirling-PDF (KB installation date: 2026-11-01), private Forgejo hosting, per-device Pi-hole profiles, and the documented OAuth/bearer MCP verification.
- Fresh read-only checks: the three new application roots returned HTTP 200; Trilium, Stirling-PDF, Vikunja's database, Forgejo and Pi-hole reported healthy containers. Vikunja's application container was running. Availability checks are not end-to-end feature or restore tests.
- Historical functional tests are explicitly attributed to the KB or owner reports. Nightly/off-site backups and restore testing are not claimed complete.
- The article omits download/indexing services, piracy-related material, private endpoints, network addresses, credentials and internal paths.
- Fixed the shared header: brand link returns to `/`; an explicit Home link stays visible when the main navigation is hidden at mobile widths. Both use `_top`, and keyboard focus outlines were added. Onepage successfully compiled the changes and published the shared header across all four existing pages.
- Browser checks confirmed the post appears first in Releases, renders its full content, and Home returns from the post to the landing page. Phone-width visual check at 375 px passed.

The article source and CMS payload are in `posts/`; the shared header snapshot is in `site/header/`. These are versioned sources; GitHub does not automatically deploy them into Onepage.

### v1.2 cover correction

Replaced the empty article cover placeholder with a generated conceptual illustration of notes, tasks, documents, private Git and DNS security around a compact home server. Uploaded the image into Onepage's media library, set the CMS cover with descriptive alt text and republished the document. Verified the actual image renders in the live post. The image and generation prompt are versioned under `posts/assets/`, and the article's CMS JSON includes the cover locator.

## 2026-11-13 — v1.3 home services and recovery

The [v1.3 release](https://lewis.support/releases/v13-a-lab-thats-easier-to-run) documents:

- The private knowledge base’s topic categories, full-text search, narrow-screen layout, preserved links, and dated change log.
- Mealie and Grocy, with successful local availability checks and remote identity challenges. Notes, tasks, and PDF tools also returned an identity challenge.
- Remote MCP checks: an unauthenticated request was rejected, a read-only authenticated host-status call succeeded, and the legacy transport remained closed. The original OAuth renewal result is recorded separately from these current checks.
- A weekly encrypted Restic backup job. The 13 November run completed and the logs show database snapshots for the two kitchen apps. Vaultwarden's earlier backup is recorded in the private KB. A full restore drill is still pending.
- Container DNS recovery and additional Docker network capacity. The imported shopping-list sync remains inactive pending setup and testing.

The [article source](posts/2026-11-13-operating-the-homelab.md), CMS payload, and cover are versioned in `posts/`. The private KB retains the operational details.

## 2026-11-25 — v1.4 Local-Only Wildcard HTTPS, Open Banking Sync, Connected Household Stack & R2 Hardening

- **Local-only wildcard reverse proxy:** Added a dedicated LAN/Tailscale-only wildcard subdomain backed by Pi-hole v6 local DNS, an auto-renewing Let's Encrypt ECDSA wildcard certificate (Cloudflare DNS-01), and a single Nginx `map $host` server block with strict RFC1918/Tailscale IP allowlisting. Raw LAN IP:port access remains untouched.
- **Homepage 3-mode link rewriter:** Extended `custom.js` (`initDynamicLinkRewriter()`) to keep local wildcard visits on local HTTPS, raw LAN IP visits on IP:port, and external dashboard visits on external proxied URLs.
- **Actual Budget Open Banking hardening:** Raised Nginx Proxy Manager `proxy_read_timeout` / `proxy_send_timeout` to `360s` for the budget host so Actual v26.11.0's 300s `/enablebanking/poll-auth` bank SCA long-poll completes reliably; automated category hierarchy and 40 recurring payee rules via `@actual-app/api`.
- **Grocy, Mealie & OpenFamily integration:** Sanitized Grocy master data (5 storage locations including freezer flag, local store addresses, 7 aisle product groups, metric/German units + conversions, native price history), created store-sorted shopping lists and dated shopping tasks, and synced 15 recipes + a 31-day meal schedule into both Mealie and OpenFamily.
- **Restic -> R2 backup gaps closed:** Added online `mariadb-dump --single-transaction --quick` for MariaDB, added the Open WebUI named Docker volume to both `BACKUP_PATHS` and `DB_SCAN_DIRS` (atomic SQLite staging), and added tunnel credentials, host scripts, and agent policy files to the deduplicated backup paths.
- **AI agent operating rulebook & SSH banner:** Added server-wide `AGENTS.md` / `CLAUDE.md` operating guidelines and a pre-auth SSH greeting banner enforcing KB logging, safe port/subnet allocation, dual dashboard routing, OAuth-by-default with pre-approval for exceptions, and R2 backup coverage.

## 2026-12-02 — v1.5: A job aggregator for my wife

Added a private job aggregator that brings opportunities from five job APIs into one review board. The search focuses on biotech, medtech, bioinformatics and related scientific roles in Germany and remote work.

- **Collection and scoring:** n8n collects listings from Arbeitsagentur Jobsuche, Arbeitnow, Jobicy, Himalayas and AI Dev Jobs. Known listing IDs are checked before AI scoring to avoid repeatedly scoring the same listings. The ranking rubric considers domain, role and skills, language requirements, and location. Scores support manual review; they are not hiring probabilities.
- **Application workflow:** A FastAPI application with SQLite WAL stores the results and supports Save, Applied and Hide states. A link resolver attempts to find direct employer or applicant-tracking-system links, with careers-page and email fallbacks.
- **Automation:** The published n8n workflow is active for Mondays at 08:00 Europe/Berlin, with an on-demand scan option and an email digest. The initial on-demand execution completed successfully on 2 December, including the email step; the weekly trigger has not yet been observed running.
- **Initial result:** The first scan fetched 1,169 listings and scored 64 new candidates. A subsequent health response reported 44 visible listings. These are first-run observations, not guaranteed future yields or independently verified matches.
- **Access checks:** Fresh read-only checks found the application container healthy, the local health endpoint returning `status: ok`, and unauthenticated external requests to both the root and jobs API returning HTTP 302 login redirects.
- **Recovery scope:** The app's bind-mounted data sits under the existing Restic-to-R2 backup paths, and its location is included in SQLite staging scans. A completed backup containing this new app and an app-specific restore drill have not been verified.

Public documentation omits private service endpoints, local addresses, filesystem paths, personal names, email addresses, CV contents, credentials and application history.
