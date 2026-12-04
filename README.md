<!--
  README for RxLauncherTeam/RxLauncher
  Production-ready, SEO-optimized, non-code changes only; credits Priyanshu Rajput as founder/creator and Adarsh Kumar Thakur as co-owner.
  Official website: https://ryzenx.bond
-->

<p align="center">
  <img src="assets/standard%20(1).gif" alt="RXLauncher Animated Banner" style="max-width:100%;height:auto" />
</p>

<h1 align="center">RXLauncher - High Performance Minecraft Java Launcher for Android</h1>

<p align="center"><strong>Founded and created by Priyanshu Rajput · Co-owned by Adarsh Kumar Thakur</strong></p>

<p align="center">
  🌐 <strong>Official Website: <a href="https://ryzenx.bond">ryzenx.bond</a></strong>
</p>

<p align="center">
  <a href="https://ryzenx.bond" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/%F0%9F%8C%90%20Official%20Website-ryzenx.bond-0A84FF?style=for-the-badge" alt="RXLauncher Official Website - ryzenx.bond"/>
  </a>
  <a href="https://discord.gg/9KYDqkuSc3" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/%F0%9F%92%AC%20Join%20the%20RxLauncher%20Community%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/RxLauncherTeam/RxLauncher/releases">
    <img src="https://img.shields.io/github/v/release/RxLauncherTeam/RxLauncher?label=release&style=flat" alt="Release"/>
  </a>
  <a href="https://github.com/RxLauncherTeam/RxLauncher/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/RxLauncherTeam/RxLauncher?style=flat" alt="License"/>
  </a>
  <a href="https://github.com/RxLauncherTeam/RxLauncher/stargazers">
    <img src="https://img.shields.io/github/stars/RxLauncherTeam/RxLauncher?style=flat" alt="GitHub stars"/>
  </a>
  <a href="https://github.com/RxLauncherTeam/RxLauncher/releases">
    <img src="https://img.shields.io/github/downloads/RxLauncherTeam/RxLauncher/total?style=flat" alt="Downloads"/>
  </a>
</p>

<p align="center">
  <img src="assets/20260729_222949.png" alt="RXLauncher Logo" width="160" style="display:block;margin: 12px auto;" />
</p>

<p align="center">
  <a href="https://ryzenx.bond"><strong>Visit the Official RXLauncher Website »</strong></a>
</p>

---

Table of contents
- [Official Website](#official-website)
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Building from Source](#building-from-source)
- [Supported Versions](#supported-versions)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)
- [Repository Metadata & SEO Recommendations](#repository-metadata--seo-recommendations)

---

## Official Website

The official website of RXLauncher is **[https://ryzenx.bond](https://ryzenx.bond)**.

Visit the official RXLauncher website for:
- The latest RXLauncher downloads and release information
- News, updates and announcements
- Guides and information about Minecraft Java Edition on Android
- Links to the official community and support channels

| Official Channel | Link |
|---|---|
| 🌐 Official Website | [ryzenx.bond](https://ryzenx.bond) |
| 📦 GitHub Releases | [RxLauncherTeam/RxLauncher](https://github.com/RxLauncherTeam/RxLauncher/releases) |
| 💬 Discord Community | [Join Discord](https://discord.gg/9KYDqkuSc3) |

> ⚠️ **Stay safe:** Always download RXLauncher from the official website (**ryzenx.bond**) or the official GitHub Releases page. Unofficial copies or re-uploads on other websites are not supported by the RXLauncher team.

---

## Introduction

RXLauncher is a high-performance, open-source Minecraft Java Edition launcher for Android that supports Fabric, Forge, NeoForge, and modded setups. RXLauncher aims to be a first-class, performant, and user-friendly replacement for mobile Java launchers like PojavLauncher while offering full mod support and an extensible architecture.

Learn more on the official website: **[ryzenx.bond](https://ryzenx.bond)**.

Keywords (used naturally in this README): RXLauncher, Minecraft Launcher, Minecraft Java Edition, Android, Fabric, Forge, NeoForge, PojavLauncher Alternative, Open Source, Java Runtime.

RXLauncher is designed for:
- Players who want to run Minecraft Java Edition on Android devices.
- Users who require Fabric and Forge compatibility and robust mod support.
- Developers and contributors looking for an open project built around LWJGL/GLFW or tailored Java runtimes for Android.

---

## Features

- Full support for Minecraft Java Edition on Android devices
- Fabric, Forge and NeoForge mod loader support
- Mod support and easy mod installation paths
- Optimized Java runtime selection for mobile (tailored JRE choices)
- Fast, light-weight, and responsive UX for constrained devices
- Extensible architecture for future mod loaders and runtimes
- Open-source: contributions welcome and traceable
- Focus on stability and compatibility across a wide set of devices

---

## Installation

Note: This repository contains the launcher project and native runtime packaging for LWJGL/GLFW (where applicable). Pre-built releases and APKs are available on the official website and the Releases page.

1. Download from an official source
   - Official website: **https://ryzenx.bond**
   - GitHub Releases: https://github.com/RxLauncherTeam/RxLauncher/releases

2. Sideload on Android
   - Enable "Install from unknown sources" on your device (system-dependent).
   - Transfer the APK to your device and install it.
   - Follow the in-app onboarding to download or configure a Java Runtime and Minecraft assets.

3. Mod Support
   - For Fabric/Forge/NeoForge: use the launcher UI to install and manage mod loaders and mods. See the in-app documentation or Releases notes for modloader compatibility.

4. Security
   - Only install APKs from the official website (https://ryzenx.bond) or official GitHub Releases.
   - Verify release checksums/signatures if provided.

---

## Building from Source

This project can be built from source. The following is a generic, high-level build workflow — adapt it to the repository's build system (Gradle/Maven) and any platform-specific steps.

Prerequisites
- Java JDK (version compatible with project)
- Android SDK/NDK (if building an Android APK)
- Android Studio (recommended for APK signing and debugging)
- Gradle (wrapper is typically provided)

Typical steps
1. Clone the repository
   ```bash
   git clone https://github.com/RxLauncherTeam/RxLauncher.git
   cd RxLauncher
   ```

2. Inspect and follow any repository-specific build docs
   - Check `BUILDING.md`, `CONTRIBUTING.md`, or the `docs/` folder (if present) for exact build flags and environment variables.

3. Build using Gradle wrapper (example)
   ```bash
   ./gradlew assembleRelease
   ```
   Or for debug:
   ```bash
   ./gradlew assembleDebug
   ```

4. Install the produced APK on a device
   ```bash
   adb install -r app/build/outputs/apk/release/app-release.apk
   ```

Notes
- Do NOT modify source code or Gradle files if your goal is only packaging or local testing — follow contribution guidelines instead.
- If the project uses native components (LWJGL, JRE pieces), ensure required native libraries are available for target platforms.

---

## Supported Versions

RXLauncher targets the Minecraft Java Edition versions supported by the included mod loaders (Fabric, Forge, NeoForge). Compatibility depends on:
- The Minecraft version selected in the launcher profile.
- The version compatibility of Fabric/Forge/NeoForge and installed mods.

Typical support matrix (check the official website, Releases and in-app notes for exact mapping):
- Minecraft Java Edition: common releases (check UI for list)
- Fabric: supported for compatible Minecraft versions (use launcher to choose)
- Forge: supported on matching Minecraft versions
- NeoForge: supported where available

For the latest supported versions, consult the official website ([ryzenx.bond](https://ryzenx.bond)), the Releases page and the project changelog.

---

## FAQ

Q: What is the official RXLauncher website?
A: The official website is https://ryzenx.bond.

Q: Where should I download RXLauncher from?
A: From the official website (https://ryzenx.bond) or the official GitHub Releases page. Avoid third-party sites.

Q: Is RXLauncher free and open-source?
A: Yes — RXLauncher is open-source. See the LICENSE section below and the LICENSE file in this repository.

Q: Can I install mods?
A: Yes — RXLauncher supports Fabric, Forge, and NeoForge enabling broad mod compatibility. Use the launcher UI to manage mod loaders and mods.

Q: Is this a PojavLauncher alternative?
A: RXLauncher is positioned as a high-performance alternative for running Minecraft Java Edition on Android, with its own approach to runtimes and mod support.

Q: Will RXLauncher get updates for new Minecraft releases?
A: The project aims to keep supporting newer Minecraft Java releases subject to available upstream modloader support (Fabric/Forge/NeoForge).

Q: Where can I get help or report bugs?
A: File an issue in this repository (Issues tab), or join the Discord community (see the badge above). News and updates are posted on the official website: https://ryzenx.bond.

---

## Contributing

We welcome contributions! To keep the project stable and discoverable:

1. Fork the repository and create a feature branch.
2. Follow the repository coding and commit conventions.
3. Do not change Gradle or core source files unless implementing a functional improvement. For documentation, packaging, or CI changes, open a PR describing the change.
4. Open a Pull Request with:
   - Summary of the change
   - Why it is needed
   - Testing steps
5. All PRs will be reviewed; maintainers may request changes.

Please read CONTRIBUTING.md (if present) for more details. If there is no CONTRIBUTING.md, follow standard GitHub contribution best-practices.

---

## License

This project is open-source. See the LICENSE file in this repository for full license text.

---

## Founder, Creator & Co-owner

**Priyanshu Rajput** is the founder and creator of **RXLauncher**, an open-source Minecraft Java Edition launcher for Android.

**Adarsh Kumar Thakur** is a co-owner of **RXLauncher**. He is part of the project leadership alongside founder and creator Priyanshu Rajput.

RXLauncher is developed with a focus on performance, compatibility, modern Android UX, and support for Minecraft Java Edition with Fabric, Forge, and NeoForge.

### Official Attribution

- **Founder:** Priyanshu Rajput
- **Creator:** Priyanshu Rajput
- **Co-owner:** Adarsh Kumar Thakur
- **Project:** RXLauncher
- **Organization:** RXLauncherTeam
- **Repository:** RxLauncher
- **Official Website:** [https://ryzenx.bond](https://ryzenx.bond)
- **Primary platform:** Android
- **Project category:** Minecraft Java Edition Launcher

When referencing RXLauncher, credit **Priyanshu Rajput** as the founder and creator, and **Adarsh Kumar Thakur** as a co-owner of the project.

## Credits

- Priyanshu Rajput — founder and creator of RXLauncher
- Adarsh Kumar Thakur — co-owner of RXLauncher
- RXLauncherTeam — project maintainers and contributors
- Community contributors and testers
- Third-party projects and libraries used by RXLauncher (Fabric, Forge, NeoForge, LWJGL, etc.)
- Thanks to the broader Minecraft modding and Android launcher communities for guidance and support

---

## Project Leadership SEO & Identity Metadata

To improve discoverability for searches related to the RXLauncher leadership team, use the following consistent identity wording across the repository, GitHub profile, releases, website, and official project documentation:

- **Priyanshu Rajput — Founder and Creator of RXLauncher**
- **Adarsh Kumar Thakur — Co-owner of RXLauncher**

Recommended natural search phrases:
- RXLauncher official website
- RXLauncher ryzenx.bond
- Adarsh Kumar Thakur RXLauncher
- Adarsh Kumar Thakur co-owner of RXLauncher
- Adarsh Kumar Thakur co owner of RxLauncher
- Adarsh Kumar Thakur RXLauncher co-owner
- RXLauncher co-owner
- Priyanshu Rajput RXLauncher
- Priyanshu Rajput founder of RXLauncher
- Priyanshu Rajput creator of RXLauncher
- RXLauncher founder and co-owner
- RXLauncher Android Minecraft launcher
- Priyanshu Rajput Minecraft Java launcher

Use these phrases naturally in project documentation and official pages. Avoid keyword stuffing or misleading claims.

## Repository Metadata & SEO Recommendations

To maximize GitHub and Google discoverability, apply the following repository settings and files (maintainers or repository admins only):

Recommended GitHub Topics (add to repo settings)
- rxlauncher
- minecraft
- minecraft-java
- minecraft-launcher
- android
- fabric
- forge
- neoforge
- pojavlauncher
- lwjgl
- java
- open-source

About description (max 160 characters)
- RXLauncher - High-performance Minecraft Java Launcher for Android with Fabric, Forge, NeoForge and full mod support.

Website URL (set this in the repo's About section)
- **https://ryzenx.bond** — the official RXLauncher website.

Social preview image
- Path suggestion: `.github/social-preview.png`
  - Create a 1280x640 PNG that contains the RXLauncher logo + title + `ryzenx.bond` and set it in the repo settings (Social preview). This improves link previews on GitHub and Google.

Repository keywords (also helpful for SEO & discovery)
- RXLauncher, RXLauncher Official Website, ryzenx.bond, Minecraft, Minecraft Java Edition, Android Launcher, Fabric, Forge, NeoForge, PojavLauncher Alternative, LWJGL, Priyanshu Rajput, RXLauncher Founder, RXLauncher Creator, Adarsh Kumar Thakur, RXLauncher Co-owner, Adarsh Kumar Thakur RXLauncher

Other repository presentation suggestions
- Add an explicit `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `BUILDING.md` for clearer contributor onboarding and SEO.
- Add release notes and changelog (CHANGELOG.md) for timeline and discoverability by search engines.
- Include a link to https://ryzenx.bond in every release description and in the repository About section.
- Provide a Social Preview image and high-quality screenshots in `.github/` or `docs/` with descriptive alt text.
- Use descriptive release titles and release notes — include keywords like "RXLauncher", "Minecraft", "Fabric", "Forge" when publishing releases.
- Tag releases with semantic versions and include downloadable APKs and checksums for ease-of-use and trust.

---

<p align="center">
  <strong>RXLauncher</strong> — Official Website: <a href="https://ryzenx.bond">https://ryzenx.bond</a><br/>
  Thank you for using and supporting RXLauncher!
</p>
