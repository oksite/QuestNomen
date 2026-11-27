# QuestNomen

[中文](README.md) | [English](README_EN.md)

> **A minimal, secure, and immersive local-first Markdown desktop knowledge base**

QuestNomen is a modern cross-platform desktop note-taking application built with **Tauri 2**, **Next.js 15**, and **Rust**.

No registration required, no cloud synchronization, and no proprietary database lock-in. All documents are stored securely as standard `.md` plain text files on your local drive, allowing you to freely open, edit, and back them up anytime using VS Code, Obsidian, Typora, or any other markdown editor.

---

## 📸 Screenshots

| Dark Theme | Light Theme |
| :---: | :---: |
| ![QuestNomen Dark Theme](doc/dark.jpg) | ![QuestNomen Light Theme](doc/light.jpg) |

---

## ✨ Key Features

### 1. Modern Block-based & Markdown Bi-directional Editing
- **Interactive Block Editing**: Built upon a deeply customized BlockNote engine, supporting draggable blocks, floating toolbar menus, and block side handles.
- **Notion-like Slash Commands**: Type `/` to quickly insert headings (H1/H2/H3), bold, italic, blockquotes, inline code, code blocks, task lists, bulleted/numbered lists, and tables.
- **Bi-directional Lossless Conversion**: Combines the fluid WYSIWYG editing experience of modern editors with standard Markdown plain-text persistence.
- **Optimized Typography**: Fine-tuned heading hierarchy, font weights, and line heights for a strain-free reading and long-form writing experience.
- **Native File Drag & Drop**: Drag and drop any `.md` file from your desktop into the window to open and render it instantly.

### 2. High-speed Global Search (Categorized Search Modal)
- **Instant Trigger**: Press `⌘F` (macOS) / `Ctrl+F` (Windows) anytime to open the centered global search dialog.
- **Multi-category Filtering**: Seamlessly filter results across **All / Documents / Content / Groups**.
- **Accurate Highlighting & Fast Navigation**: Searches filenames and body text in real time with keyword highlighting and snippet previews. Navigate with arrow keys and press Enter to jump directly to the target.

### 3. Dual-tier Data Safety & High-availability Defense
- **Tier 1 (Accidental Misoperation & Modification Defense)**:
  - **Native Recycle Bin / Trash Protection**: Integrates with system-level recycling mechanisms (macOS Trash / Windows Recycle Bin) instead of irreversible physical hard deletion.
  - **Document Lock Mode (Read-Only Mode)**: Lock important notes via the top header button or context menu; locked documents display a `Read-only` badge and strictly forbid inadvertent edits.
- **Tier 2 (Power Outage & Crash Safety)**:
  - **Atomic Write**: Writes to a `.tmp` file, flushes/syncs directly to disk, and atomically renames over the target, completely preventing 0-byte file corruptions.
  - **Local Version History & Snapshots**: Automatically creates timestamped version snapshots on save (retaining up to 30 revisions per note). Features a dual-pane history inspector to preview snapshots and restore prior versions in one click.

### 4. Thoughtful File Management & Refined UX
- **Clean Document Display**: Automatically strips redundant `.md` extensions across the sidebar file tree, recent files list, and history modals.
- **Title-to-Filename Auto-Naming**: Typing an H1 title (e.g. `# Quarterly Plan`) on a newly created untitled document automatically renames the underlying file to `Quarterly Plan.md` on disk.
- **Header Quick Rename**: Double-click the top header title or click the pencil button to rename documents on the fly.
- **Smooth Resizable Sidebar**: Drag the sidebar edge to resize smoothly; double-click the boundary to reset to the default 250px width.
- **Flicker-free Document Switching**: Utilizes multi-level in-memory document caching to eliminate blank flashes during rapid document switching.
- **Group Organization & Reordering**: Move files to groups, return to root, or create a group on the fly. Drag items up and down within the same directory to reorder them with saved persistence.
- **Hidden Dot-directory Filtering**: Automatically filters out internal directories such as `.questnomen-history`, `.questnomen-trash`, and `.git` from the sidebar file tree.

### 5. Cross-platform Interface & Theme Design
- **Dark & Light Modes**: Specially tuned high-contrast dark theme and clean light theme, remembered across sessions.
- **Native Titlebar Integration**: Beautifully adapts to macOS traffic lights overlay and Windows native titlebar theme synchronization.
- **Polished Details**: Compact 3px floating scrollbar and minimalist borderless window design.
- **Bilingual Interface**: Toggle between Simplified Chinese and English instantly.

---

## 🛠️ Architecture & Tech Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Desktop Shell & Native Backend** | **Tauri 2 / Rust** | Ultra-low memory footprint, native execution speed, safe filesystem IPC |
| **Frontend Framework** | **Next.js 15 / React 19** | Modern component-based UI with Static HTML Export |
| **Editor Core** | **BlockNote / ProseMirror** | Block-based rich text with bi-directional Markdown parsing |
| **Component Library & Icons** | **Mantine Core / Lucide React** | Minimalist modern design system |
| **Testing** | **Vitest / Testing Library / Cargo** | 42+ automated unit tests across frontend and Rust backend |
| **CI/CD Pipeline** | **GitHub Actions** | Automated cross-platform packaging (Windows MSI/EXE + macOS DMG) |

---

## 📦 Download & Installation

Visit the GitHub Releases page to download pre-built installers for your platform:

👉 **[Download Latest QuestNomen Release](https://github.com/oksite/quest-nomen/releases)**

- **Windows**: `.msi` or `.exe` installer (supports Windows 10/11 x64).
- **macOS**: `.dmg` disk image (includes built-in deep ad-hoc signing for macOS security compatibility).

---

## 🔒 Privacy & Security Commitment

- **100% Local-First**: No account registration, no cloud storage, no telemetry, and no remote trackers.
- **Strict Path Sandboxing**: The Rust backend rigorously validates all filesystem operations, rejecting relative `..` path traversal and absolute path attacks.
- **Zero Vendor Lock-in**: Your documents remain plain Markdown files in a local folder, entirely owned and controlled by you.

---

## 💻 System Requirements & Installation

### Supported Platforms
- **macOS**: macOS 11 (Big Sur) and newer (Supports Apple Silicon M-series & Intel x64).
- **Windows**: Windows 10 / 11 64-bit (Powered by Microsoft Edge WebView2 Runtime).

### Installation Guide
1. **macOS Users**:
   - Visit the [Releases Page](https://github.com/oksite/QuestNomen/releases) and download the latest `.dmg` installer.
   - Double-click to open and drag `QuestNomen.app` into your `Applications` folder.
   - *If prompted about an unverified developer on first launch, navigate to macOS **System Settings -> Privacy & Security** and click **Open Anyway**.*
2. **Windows Users**:
   - Visit the [Releases Page](https://github.com/oksite/QuestNomen/releases) and download the `.exe` (setup installer) or `.msi` package.
   - Run the installer and launch the app.

### 💬 Community & Feedback
We appreciate your feedback and contributions to improving QuestNomen!
- Report bugs or submit feature requests via [GitHub Issues](https://github.com/oksite/QuestNomen/issues).
- Share ideas and discussions to help shape the future of QuestNomen.

---

## 📄 License

This project is licensed under the [Mulan Permissive Software License, Version 2 (MulanPSL - 2.0)](LICENSE).
