# Omni Studio

Official Flatpak distribution repository for Omni Studio, a Rust-first creative workspace using Tauri and Leptos. The new application is the sole development target: image, video, audio and 3D creation with local or trusted server-based AI compute.

**Distribution status (2026-12-12):** the canonical Rust desktop application is being verified. The existing signed remote currently serves the previous application build until the replacement has passed the installed runtime and signed promotion gates. The legacy desktop interface is retired from active development. The next signed release will retain the existing application ID and branch; it will not require creating a second application identity or deleting existing user data.

## Official signed Flatpak remote

```sh
flatpak remote-add --user --if-not-exists omni-studio https://empathetic.github.io/omni-studio-repo/omni-studio.flatpakrepo
flatpak install --user omni-studio io.github.omnistudio.AI//master
flatpak update --user io.github.omnistudio.AI
```

These commands use the currently published signed build; they do not install the new application before publication. Do not delete the existing Flatpak data or change the trusted signing key during an upgrade.

The `gh-pages` branch contains signed OSTree distribution metadata and objects. It is not the development source. Native creative capabilities are being integrated and verified incrementally; no production or cross-platform inference support is claimed yet.
