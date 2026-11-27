# Awesome-Mac-Cleaner

# Awesome-Mac-Cleaner

Top Mac Cleaner (Opensource) 🌟 Star if you like it! 🌟

A curated list of top macOS system cleaners, disk space analyzers, app uninstallers, developer cache purge tools, duplicate file finders, and system maintenance utilities—featuring commercial/proprietary platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [All-in-One macOS Cleaners & System Maintenance Suites](#all-in-one-macos-cleaners--system-maintenance-suites)
  - [App Uninstallers & Residual File Removers](#app-uninstallers--residual-file-removers)
  - [Disk Space Analyzers & Storage Visualizers](#disk-space-analyzers--storage-visualizers)
  - [Developer Artifact, Xcode & Build Cache Cleaners](#developer-artifact-xcode--build-cache-cleaners)
  - [Duplicate File Finders & Similar Media Cleaners](#duplicate-file-finders--similar-media-cleaners)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, subscription-based, and proprietary macOS cleaning utilities, disk analyzers, and system optimization suites.

* **[CleanMyMac (MacPaw)](https://macpaw.com)** - Flagship commercial macOS maintenance suite featuring Smart Care junk cleanup, malware scanning, app uninstaller, and menu bar monitoring.
* **[DaisyDisk](https://daisydiskapp.com)** - Popular proprietary macOS disk space analyzer presenting storage usage as an interactive sunburst chart with drag-and-drop deletion.
* **[OnyX (Titanium Software)](https://titanium-software.fr)** - Freeware (closed-source) multifunctional macOS utility for verifying startup disks, running maintenance scripts, and clearing system/user caches.
* **[MacKeeper](https://mackeeper.com)** - Subscription-based macOS cleaning, antivirus, memory cleaner, and duplicate finder suite.
* **[MacCleaner Pro (Nektony)](https://nektony.com)** - Commercial bundle of macOS utilities for cleaning caches, removing app leftovers, finding duplicates, and analyzing disk usage.
* **[BuhoCleaner (Dr.Buho)](https://drbuho.com)** - Lightweight commercial macOS cleaner optimized for Apple Silicon to purge caches, large files, and startup items.
* **[Sensei (Cindori)](https://cindori.com)** - Proprietary macOS performance optimization and hardware monitoring app with built-in disk cleaner and app uninstaller.
* **[CCleaner for Mac (Gen Digital)](https://ccleaner.com)** - Commercial cross-platform system cleaner removing browser history, app caches, and clutter on macOS.
* **[AVG Cleaner for Mac](https://avg.com)** - Proprietary disk and duplicate cleaner designed to free up storage space and browser clutter on Mac.
* **[Disk Doctor (FIPLAB)](https://fiplab.com)** - Paid macOS utility scanning and purging application caches, logs, mail downloads, and developer data.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) macOS cleaners, complete app uninstallers, fast Rust/Go disk analyzers, Xcode/Docker artifact purgers, and duplicate finders.

### All-in-One macOS Cleaners & System Maintenance Suites

* **[Mole](https://github.com)** - Deep-cleaning, all-in-one open-source macOS CLI & TUI toolkit combining system cache cleanup, smart app uninstallation, disk analysis, and live health monitoring.
* **[BleachBit](https://github.com)** - Mature, cross-platform open-source system cleaner shredding caches, cookies, logs, and temporary files across macOS, Linux, and Windows.
* **[Mac-Cleanup-Py / mac-cleanup-sh](https://github.com)** - Modular, open-source Python cleanup script for macOS automating Homebrew, Docker, Xcode, npm, and system cache purges.
* **[Pearcleaner](https://github.com)** - Sleek, open-source macOS app cleaner and uninstaller written in SwiftUI (inspired by AppCleaner and Hazel) with sentinel background monitoring.
* **[Stats](https://github.com)** - Popular open-source macOS system monitor in the menu bar providing real-time CPU, GPU, RAM, disk, and network visibility alongside Sensei/CleanMyMac.

### App Uninstallers & Residual File Removers

* **[AppCleaner (Open Alternatives: Pearcleaner / Cork)](https://github.com)** - Open-source SwiftUI utilities scanning `~/Library`, Application Support, Preferences, Caches, and Containers to completely remove leftover app files.
* **[TrashMe Open Alternatives / Raycast Uninstaller Extension](https://github.com)** - Open-source Raycast extensions allowing instant search and complete removal of macOS applications and associated plist/cache directories.
* **[Homebrew Autoremove & Cleanup (`brew cleanup`)](https://github.com)** - Built-in open-source package manager commands removing stale downloads, old formula versions, and orphaned dependencies.

### Disk Space Analyzers & Storage Visualizers

* **[GrandPerspective](https://sourceforge.net)** - Classic open-source macOS graphical disk usage utility displaying files and folders as interactive treemaps.
* **[ncdu (NCurses Disk Usage)](https://yorhel.nl)** - Fast, lightweight open-source terminal disk usage analyzer with an interactive ncurses interface for drilling down into large directories.
* **[dua-cli (Disk Usage Analyzer)](https://github.com)** - Blazingly fast, multi-threaded open-source disk usage analyzer written in Rust featuring an interactive TUI for rapid deletion.
* **[dust](https://github.com)** - Intuitive, modern open-source replacement for `du` written in Rust that immediately highlights the largest folders on your Mac.
* **[gdu (Go Disk Usage)](https://github.com)** - Ultra-fast open-source console disk usage analyzer written in Go optimized for SSDs and NVMe drives on macOS.
* **[QDirStat / Disk Inventory X (Open-Source Ports)](https://github.com)** - Open-source treemap-based disk usage statistics tools for visually identifying storage hogs.

### Developer Artifact, Xcode & Build Cache Cleaners

* **[DevCleaner for Xcode](https://github.com)** - Open-source native macOS Swift app designed specifically to reclaim tens of gigabytes from Xcode DerivedData, DeviceSupport, and Archives.
* **[kondo](https://github.com)** - Fast open-source CLI/GUI tool written in Rust that scans project directories and cleans unneeded build artifacts (`node_modules`, `target`, `.venv`, `build`).
* **[npkill](https://github.com)** - Interactive open-source CLI tool that scans your Mac for heavy `node_modules` directories and lets you delete them with a single keystroke.
* **[cargo-sweep / cargo-cache](https://github.com)** - Open-source Cargo subcommands for cleaning old Rust compilation artifacts and inspecting `~/.cargo` registry caches.
* **[Docker System Prune / Podman Cleanup](https://github.com)** - Open-source container engine commands reclaiming massive disk space from dangling images, build caches, and unused volumes.

### Duplicate File Finders & Similar Media Cleaners

* **[Czkawka](https://github.com)** - Multi-threaded, ultra-fast open-source app written in Rust to find duplicate files, empty folders, big files, similar images, and broken symlinks on macOS.
* **[fclones](https://github.com)** - Efficient, modern open-source duplicate file finder and remover written in Rust with parallel I/O and hardlink/symlink deduplication.
* **[rmlint](https://github.com)** - Extremely fast open-source command-line utility for finding duplicate files, lint, and empty directories on macOS and Linux.
* **[jdupes](https://github.com)** - High-speed open-source fork of `fdupes` with enhanced performance and macOS APFS clonefile deduplication support.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source macOS cleaners, disk space analyzers, developer cache purgers, or duplicate finders.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.
