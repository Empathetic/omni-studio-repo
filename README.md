# Omni Studio

Official Flatpak distribution repository for Omni Studio, a Rust-first creative workspace using Tauri and Leptos. The new application is the sole development target: image, video, audio and 3D creation with local or trusted server-based AI compute.

**Distribution status (2026-12-19)** The canonical Rust desktop application is being verified. The existing signed remote currently serves the previous application build until the replacement has passed the installed runtime and signed promotion gates. The legacy desktop interface is retired from active development. The next signed release will retain the existing application ID and branch; it will not require creating a second application identity or deleting existing user data.

## Desktop versions

| Application | Flatpak reference | Availability |
| --- | --- | --- |
| Omni Studio | `io.github.omnistudio.AI//master` | Default application. Tauri will use the existing update path when signed and promoted. |
| Omni Studio GPUI | `io.github.omnistudio.GPUI//master` | Experimental, separate installation. No signed public release yet. |

The two desktop builds are intended for testing the workflow catalog and execution choices. Generation is still being integrated. Keep the existing installation and its data until a compatible update is announced.

If you already have the user remote, check its published apps without installing or starting anything.

```sh
# List application refs from the existing signed user remote.
flatpak remote-ls --user --app --columns=ref omni-studio
```

An entry for the default app alone does not establish which interface it contains. Check the release announcement and the exact commit before updating. The GPUI installation command below applies only after the separate signed experimental release is announced.

```sh
# Inspect the experimental ref before installing. Stop if it is unavailable.
flatpak remote-info --user omni-studio io.github.omnistudio.GPUI//master &&
  # Install only the separate GPUI app from the existing trusted remote.
  flatpak install --user omni-studio io.github.omnistudio.GPUI//master
```

## Official signed Flatpak remote

```sh
flatpak remote-add --user --if-not-exists omni-studio https://empathetic.github.io/omni-studio-repo/omni-studio.flatpakrepo
flatpak install --user omni-studio io.github.omnistudio.AI//master
flatpak update --user io.github.omnistudio.AI
```

These commands use the currently published signed build; they do not install the new application before publication. Do not delete the existing Flatpak data or change the trusted signing key during an upgrade.

The `gh-pages` branch contains signed OSTree distribution metadata and objects. It is not the development source. Native creative capabilities are being integrated and verified incrementally; no production or cross-platform inference support is claimed yet.
