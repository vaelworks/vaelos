# VaelOS

A clean-repo, Omarchy-derived Linux desktop and server distribution with a native **Blood** OS
management CLI (`vaelos`), a **Blood App Store**, a shared Flow-Icons-inspired **Vael Icon Theme**,
multi-GUI desktop profiles (**Omarchy Hyprland + Quickshell**, modular **Quickshell UI**, and
**KDE Plasma**), built-in VPN/RDP (**Tailscale**, **WireGuard**, `hypr-rdp`, KRdp, TailRemote),
**`Rex Server`**, CIS/CSC baseline hardening, automatic snapshots/rollbacks, and agent-friendly
sandboxes.

## Stack & Language Rules

- **Primary language:** Blood (see `.blood-version`) for `vaelos` CLI, upstream sync/mapper, and
  App Store.
- **No Rust** in this repository. Use C / C++ / Zig only for things Blood cannot handle.
- **Upstream strategy:** Clean repo importing curated upstream `omacom/omarchy` subsystems
  (including ARM support) via a declarative `upstream-sync.toml` mapper rather than a hard fork.

## Status

Initial repository scaffold (`dev`). Full architecture and feature matrix live in Atlas
(`ideas/vaelos.md`).
