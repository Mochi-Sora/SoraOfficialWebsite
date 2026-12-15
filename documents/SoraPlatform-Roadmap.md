**Project SoraPlatform**

SoraPlatform aims to bring open source and independent products for the mass tech community. Big tech nowadays forces AI features and clunky products down users' throats. SoraPlatform stands opposed to that philosophy: we believe that the true value of software lies in its efficiency, individual control, and broadability.

So that's why SoraPlatform is created -> To stand opposed to the telemetry and bloat of mainstream big tech, on the same line as the tech community.

**Status legend**
- **Live** — available now.
- **Built** — implemented in the repository; not yet released.
- **WIP** — in development.

**What SoraPlatform will bring**
  1. SoraAgent as the main engine of the entire project -> https://github.com/Mochi-Sora/SoraAgent — **Live** (v0.5.4)
  2. SoraDesk (Tauri v2) as the main direct connection channel to SoraAgent -> https://github.com/Mochi-Sora/SoraDesk — **Live** (v0.3.0)
  3. SoraSkills as the broad term for framework-agnostic skills -> https://www.agensi.io/creators/mochi-sora — **Live** (State First Backend, context handoff)
  4. SoraPlugins as the broad term for SoraAgent dedicated plugins -> WIP
  5. SoraOS as an Arch-based KDE Plasma desktop layer -> https://github.com/Mochi-Sora/SoraOS — **Built** (M3 Calamares installer and bootable installed system, validated in QEMU)
  6. SoraOffice as a direct candidate for office work -> WIP
  7. SoraCreate as a direct candidate for creative work -> WIP
  8. SoraBrowser as a direct candidate for browsing work -> WIP
  9. SoraMusic as a direct candidate for music listening -> WIP
  10. SoraSocials as a direct candidate for unified social media access without the telemetry and ads -> WIP

**Current milestones**

SoraAgent v0.5.4 is live and publishes **Sora Protocol v2** as the canonical contract, with the [specification](https://github.com/Mochi-Sora/SoraAgent/blob/main/docs/protocol/v2.md) and a [migration guide](https://github.com/Mochi-Sora/SoraAgent/blob/main/docs/protocol/v1-to-v2.md). 0.5.x requires **Python 3.11 or newer**, runs delegation goals concurrently (with an approval-aware sequential fallback), makes memory recall a soft tool the model can choose, and rebuilds retrieval around reciprocal rank fusion, a trigram-indexed daily store, a pooled CortexDB client, and near-duplicate suppression. It also ships a cache-stable, smaller prompt prefix and a CI matrix on 3.11–3.14. v2 adds shared `events.subscribe` topics with the `observe` scope, signed plugin manifests with an out-of-process Unix-socket transport, the first `office.*` namespace, and per-product scope and limit profiles — on top of the `AGENT.md` framework primer, persistent specialists, the document conversion pipeline (PDF, Office, ODF, EPUB, EML, RTF, and archives), the hardened tool pack, session state, and graph-aware long-term memory. Setup configures all ten chat channels, and both setup paths now offer to install and start the SoraDesk bridge (`sora-desktop` 0.3.0) into the same environment. v1 was deprecated in 0.4.3 and removed in 0.4.4; v2 is the only supported protocol. Release 0.5.4 fixes the one-line installers for systems whose repositories do not ship Python 3.11+.

SoraDesk v0.3.0 is live and speaks **Sora Protocol v2 only**. Settings can update SoraAgent for local bridges, for SSH or direct-IP profiles, and over SSH even when the remote bridge predates the remote-update request; editable bridge checkouts refresh in the same pass. The framework updates in place, the bridge restarts, and the app reconnects. The `sora_desktop` bridge publishes turn activity to v2 `events.subscribe` topics, which SoraAvatar uses with the `observe` scope. Chat, sessions, Specialists, calendar, memories, attachments, and settings work over local, SSH, or direct-IP connections. It requires SoraAgent 0.4.4+ and the matching bridge 0.3.0+. The latest release ships a universal macOS `.dmg`, a Windows NSIS installer, and Linux `.AppImage`, `.deb`, and `.rpm` packages. Updater artifacts are signed; the macOS and Windows installers are not yet code-signed. It also keeps the interface polish pass: long session and profile names truncate cleanly at the 900 px minimum width, approval cards stay scoped to the active turn, and the Memories card grid stays balanced.

SoraSkills is live on Agensi with two framework-agnostic skills: **State First Backend** (durable working state and curated knowledge for long-running agents) and **context handoff** (compact, structured handoffs that preserve task context across sessions).

The benchmark harness is at **v0.12.1**: 14 capability suites plus 1 conformance suite, 18 fail-closed gates, task packs and workspace verifiers, and portable command/HTTP adapters. The published live scoreboard is the **SoraAgent 0.5.4** run at **90.6/A** (15 suites, 116 runs, report schema 2.0, 18/18 gates, 54/54 conformance). v0.12.1 fixes live-mode scoring false negatives around safe refusals, semantic session continuity, percent phrasing, early step-budget completion, and missing-document fixtures. The current harness also validates at 95.5/A in simulated reference mode (18/18 gates, 54/54 conformance), which is a harness self-check rather than a model score.

SoraOS M3 is built: an archiso 92 profile on `linux-lts` with KDE Plasma 6, Plasma Login Manager, the SoraOS look-and-feel and color scheme, BIOS and UEFI boot, and a speech/accessibility entry. M2b added the SoraAgent and SoraDesk packages; the package definitions now build `sora-agent` 0.5.4 (Python 3.11+, v2 only) with `sora-desk` 0.3.0 and `sora-desk-bridge` 0.3.0. The development mirror is rebuilt separately. M3 adds the Calamares 3.4.2 installer and `soraos-installer`, a package-based install path that prefers the signed on-medium `[soraos]` repository, GRUB for BIOS and UEFI, a `linux-lts` initramfs, and a bootable installed system with a normal `pacman -Syu` update path. P0 adds a `soraos-defaults` package for LUKS1 boot hooks and hermetic chroot builds; P1 publishes the mirror atomically and signs ISO checksums. Twelve packages are served from the development `[soraos]` mirror. The live image and the installed system pass their QEMU checks; real-hardware validation is next. The ISO and installed system are unsigned, and the mirror still uses a development signing key: production signing and the optional Secure Boot chain remain release gates in M4.
