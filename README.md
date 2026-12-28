# Samurai Mod Manager for Arch Linux

[![Arch packages](https://img.shields.io/github/actions/workflow/status/ScottishTapWater/samurai-mod-manager-aur/packages.yml?style=for-the-badge&label=CI%2FCD)](https://github.com/ScottishTapWater/samurai-mod-manager-aur/actions/workflows/packages.yml)
[![Native package on the AUR](https://img.shields.io/aur/version/samurai-mod-manager?style=for-the-badge&logo=arch-linux&color=1793d1&label=AUR)](https://aur.archlinux.org/packages/samurai-mod-manager)
[![uv package on the AUR](https://img.shields.io/aur/version/samurai-mod-manager-uv?style=for-the-badge&logo=arch-linux&color=1793d1&label=AUR%20uv)](https://aur.archlinux.org/packages/samurai-mod-manager-uv)
[![AppImage package on the AUR](https://img.shields.io/aur/version/samurai-mod-manager-appimage?style=for-the-badge&logo=arch-linux&color=1793d1&label=AUR%20AppImage)](https://aur.archlinux.org/packages/samurai-mod-manager-appimage)

[Samurai Mod Manager](https://github.com/ptm4/cyberpunk2077-mod-manager-linux) manages Cyberpunk 2077 mods on Linux. This repository packages Samurai for the Arch User Repository (AUR). All three packages build from the same [upstream commit](upstream).

## Install Samurai

Choose **one** package. Each installs the same desktop entry and commands.

| Package | Install with yay | How it runs |
| --- | --- | --- |
| Native | `yay -S samurai-mod-manager` | Uses Arch's Python, PyGObject and GTK 4 packages. Choose this if you want pacman to manage all three. |
| uv | `yay -S samurai-mod-manager-uv` | Uses system Python and GTK 4. At build time, uv installs private copies of PyGObject and Pycairo for Samurai. |
| AppImage | `yay -S samurai-mod-manager-appimage` | Bundles Python, PyGObject and GTK 4. Building the AppImage requires those packages, but running it does not. |

Open **Samurai Mod Manager** from your application menu or run `samurai-mm-gui`. On first launch, check the game, mod storage and download folders that Samurai detected.

For the command line, run `samurai-mm --help`. To preview a mod installation, substitute the path to your archive.

```sh
samurai-mm add "$HOME/Downloads/Example Mod.zip" --dry-run
```

## Updates

These packages track upstream's `main` branch, so you can receive changes between releases. The `.r` suffix increments whenever the packaging workflow picks up a new upstream commit.

Every day at 04:17 UTC, [GitHub Actions](.github/workflows/packages.yml) checks for changes. When the upstream commit changes, CI builds all three packages, runs Samurai's tests and checks that each installed package can run the CLI and open a GTK window. Once the checks pass, the workflow commits the new revision and checksum here and publishes the recipes to the AUR.

Use your usual AUR helper to install updates.

## Build and test locally

Install `base-devel` on Arch Linux. From the repository root, generate all three PKGBUILDs and install the native package.

```sh
bash generate
(cd dist/samurai-mod-manager && makepkg -si)
```

To build another variant, use its package name under `dist/`. Edit the files in [recipes](recipes) to change the packaging. The generator overwrites the PKGBUILDs in `dist/`.

To run the same build and installation checks as CI, start Docker and run the command for your package.

```sh
bash ci/test samurai-mod-manager
bash ci/test samurai-mod-manager-uv
bash ci/test samurai-mod-manager-appimage
```

## Report a problem

Report build, installation and launcher problems in [this repository](https://github.com/ScottishTapWater/samurai-mod-manager-aur/issues). Include the package name, version and any error output. For problems managing mods, see [Samurai's upstream issue tracker](https://github.com/ptm4/cyberpunk2077-mod-manager-linux/issues).
