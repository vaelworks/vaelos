# VaelOS Agents

- Follow the global `neotales-workflow` and `blood` skills.
- **Language rule:** Blood primary for `vaelos` CLI, upstream sync mapper, and Blood App Store; **no Rust**; C / C++ / Zig only for things Blood cannot handle.
- **Upstream sync:** Import curated `omacom/omarchy` paths (including ARM support) via declarative `src -> dest` mapping rather than a hard git fork.
- **Architecture & feature plan:** See `$NEOTALES_WORK_DIR/atlas/ideas/vaelos.md` (and query Knowledge Compiler MCP).
- **Default branch:** `dev` (branch off `dev`, never `main`/`master`).
- **Verification gate:** `blood check && blood lint && blood test && blood build` for Blood packages.
