# imager

Writes [HATOS](https://github.com/openhatos/hatos) images to SD cards and other
boot media, as a desktop app and a command-line tool.

**Status:** stub. No code yet.

## Planned design

A Cargo workspace with three crates:

- **core:** reads the signed image catalogue from `images.openhatos.org`,
  downloads and verifies images, selects the target device safely, writes it
  and reads it back to verify.
- **cli:** command-line front end.
- **desktop:** GUI front end.

Both front ends call the same core. The card-writing code now in
`hatos/crates/hatos-image` moves into the core, and `hatos` uses the CLI for
its own flashing recipes.

The catalogue keeps the Raspberry Pi Imager `os_list` JSON layout, so the
official Raspberry Pi Imager can also install HATOS on Raspberry Pi boards.

Releases will use SemVer and ship as .deb and .rpm packages from
`pkgs.openhatos.org`, later also Flatpak, macOS and Windows builds.

See [proposal 0001](https://github.com/openhatos/.github/blob/main/proposals/0001-org-structure.md) for the plan.
