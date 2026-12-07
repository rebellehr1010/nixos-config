# Anycubic Slicer Next Flake

Packages Anycubic Slicer Next **2.0.0.5** for **x86_64 Linux**, using the
[community AppImage repack](https://github.com/develonrails/anycubic-slicer-next/releases/tag/2.0.0.5)
of Anycubic's official Debian binary.

On 2026-12-07, the vendor's pinned 2.0.0.6 archive, Debian package index, and
official installer script returned HTTP 403 (`AccessDenied`). The community's
latest published release was 2.0.0.5, so this package deliberately reverts to
that version to restore builds. It keeps all the existing Nix runtime fixes.
The older version is not a fix for the Remote Print issue described below.

The download is pinned by URL and SHA-256 (checked against the GitHub asset digest).
Nix extracts the AppImage and selects its binary, shared libraries, resources,
and license without using its AppRun launcher or installing Flatpak.
A `buildFHSEnv` wrapper provides the `/usr` resource paths
and shared libraries the application expects, plus its GStreamer plugins.
Nothing is installed into the host's `/usr`.

The executable is copied into the FHS `/usr/bin` rather than symlinked there:
the slicer scans above its resolved executable path, which otherwise makes it
enumerate the entire Nix store on startup. The launcher also defaults
`WEBKIT_DISABLE_COMPOSITING_MODE=1` to avoid a blank Login window with WebKitGTK
2.54. This uses software compositing for embedded web pages; the 3D viewport
still uses OpenGL. Set the variable to `0` when testing a future WebKit fix.

The [Debian repack investigation](https://github.com/betoldster/anycubicslicernext-deb-repack)
helped identify the runtime requirements. Its Debian dependency metadata fixes
aren't needed here because Nix supplies the dependencies directly.

## Validation

On 2026-12-07, built the AppImage-based package with the host's Nixpkgs and
passed standalone `nix flake check --no-build`, desktop entry validation,
command-line help, and STL import/3MF export. The extracted executable matches
the previously cached official 2.0.0.5 Debian executable byte-for-byte. With a
fresh temporary home under Xvfb, the main window and Setup Wizard opened.
These checks do not establish cloud login or Remote Print behavior after the
downgrade; the existing WebKit workaround is unchanged.

Tested on x86_64 NixOS on 2026-10-04: `nix flake check` and a build from a
standalone copy of this directory, desktop entry validation, command-line help,
and STL import/export. With an isolated home directory and Xvfb, the main window
and setup wizard rendered and the process stayed running for 60 seconds. The
launcher also handles a fresh home without an existing `.config` directory.

On 2026-11-14, reproduced the blank Login window with a fresh profile under
Xvfb and WebKitGTK 2.54.2. The OAuth page loaded but remained blank; enabling
`WEBKIT_DISABLE_COMPOSITING_MODE=1` rendered the Anycubic User Center sign-in
form. The user also confirmed the form appears in the normal GNOME Wayland
session after activation. No credentials were submitted by the diagnostic
tests. A startup trace also identified the unnecessary Nix-store scan
described above.

Also on 2026-11-14, the previous 2.0.0.5 executable reproduced a Remote Print
dialog stuck on loading placeholders before showing printers. This is a native
dialog, separate from the embedded Login page. Updating to 2.0.0.6 with the same
profile and `magnet-dispenser.3mf` project allowed slicing and loaded the Kobra S1,
filament slots, print options, and enabled Start Print button. The user confirmed
the dialog responds. However, subsequent testing after rebuilding and rebooting
found that Remote Print still intermittently stalls on the KOGAN display, while
it reliably loads on the Acer display. The successful upgrade test therefore
does not establish that 2.0.0.6 fixes the stall. Settings and the project were
backed up before the upgrade. No physical print was started by the diagnostic
tests.

Completed print jobs, camera playback, and non-NixOS hosts still need manual testing.

## Remote Print and multiple monitors

Remote Print loading remains an open issue on the tested GNOME Wayland desktop.
Both displays use 100% scaling. The application already runs through XWayland;
setting `GDK_BACKEND=x11` does not switch it to a different rendering path.

[OrcaSlicer issue #11849](https://github.com/OrcaSlicer/OrcaSlicer/issues/11849)
describes related multi-monitor UI stalls. Its
[wxWidgets fix](https://github.com/wxWidgets/wxWidgets/commit/3dde6bdeb0cec5af8b81a231b9deb851d975a2c2)
disables GLX swap synchronisation to avoid blocking the UI when an OpenGL window
is hidden. This is a possible explanation for the Anycubic symptoms, not a
confirmed diagnosis.

A separate launch with a copied profile tested Mesa's `vblank_mode=0` override
on 2026-11-14. Mesa confirmed that it applied the override and the viewport and
slicing worked, but the process subsequently crashed while opening Remote Print
after moving between monitors. This does not establish what caused the crash or
whether it shares a cause with the loading stall. The override is not enabled
by this package or recommended as a confirmed workaround.

For now, use the Acer display where Remote Print has been reliable. When the
loading stall next occurs on the KOGAN, move the already-open dialog to the Acer
and check whether it recovers without reopening it. Compare with closing the
dialog, moving the main window, and reopening Remote Print. Keep the same
project and printer online during the comparison; a completed dialog reporting
"No available printers found" is a different outcome from stuck loading
placeholders. The existing WebKit login workaround addresses a separate
embedded-page rendering problem.

## Build and run locally

Run these commands from this directory:

```sh
nix flake check
nix build .#anycubic-slicer-next
nix run .
```

Both `AnycubicSlicerNext` and `anycubic-slicer-next` launch the application. Installing
it also provides a desktop entry and icon.

Nix must have `nix-command` and `flakes` enabled. The package needs a graphical
session, working graphics drivers, and permission to create the user namespaces
used by bubblewrap. NixOS is the primary test platform; other Linux distributions
with Nix need their own graphics/namespace testing. macOS and ARM are unsupported.

## Install from a public repository

Publish this directory as the root of a repository, replacing `OWNER/REPO` below
with its actual GitHub location. No Nixpkgs submission or binary cache is required.

```sh
# Try it without installing:
nix run github:OWNER/REPO

# Install into your user profile:
nix profile install github:OWNER/REPO#anycubic-slicer-next
```

`nix profile install` also works as the older spelling of `nix profile add` on
recent Nix. For reproducible deployment, use a release tag or commit in the URL,
for example `github:OWNER/REPO/v2.0.0.5#anycubic-slicer-next` after creating that tag.

## Use in a NixOS flake

Add the input and module to your existing configuration:

```nix
{
  inputs.anycubic-slicer.url = "github:OWNER/REPO";

  outputs = { nixpkgs, anycubic-slicer, ... }: {
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ./configuration.nix
        anycubic-slicer.nixosModules.default
        {
          programs.anycubicSlicer = {
            enable = true;
            # Use the dependency versions tested by the standalone flake.
            package = anycubic-slicer.packages.x86_64-linux.default;
          };
        }
      ];
    };
  };
}
```

Omit `programs.anycubicSlicer.package` to build using the host's Nixpkgs instead.
You can also set `inputs.anycubic-slicer.inputs.nixpkgs.follows = "nixpkgs"` to share
the host's pin; test the runtime after changing dependency versions.

For Home Manager, add the package directly:

```nix
home.packages = [ anycubic-slicer.packages.x86_64-linux.default ];
```

An overlay is also available:

```nix
{
  nixpkgs.overlays = [ anycubic-slicer.overlays.default ];
  environment.systemPackages = [ pkgs.anycubic-slicer-next ];
}
```

## Publishing

Copy `flake.nix`, `flake.lock`, `package.nix`, and this README into a separate
repository. Include a license for your packaging code and replace the placeholder
GitHub URLs. Keep the lockfile committed. The upstream payload includes an AGPLv3
license, preserved by this package; a license for this repository's Nix expressions
does not replace upstream's licenses. The repository only needs the packaging
files, not the downloaded `.deb`, build results, or personal NixOS configuration.

Before tagging a release:

1. Run `nix flake check` in a clean checkout.
2. Run `nix run .` on a graphical NixOS machine.
3. Confirm the workbench renders, import an STL, slice it, and export G-code.
4. Test printer discovery, cloud login, and camera playback if you use those features.
5. Test a non-NixOS distribution before claiming support for it.

## Updating

Inspect the community releases and prefetch the exact versioned asset:

```sh
curl -fsSL https://api.github.com/repos/develonrails/anycubic-slicer-next/releases/latest
nix store prefetch-file --json 'https://github.com/develonrails/anycubic-slicer-next/releases/download/VERSION/AnycubicSlicer-VERSION-x86_64.AppImage'
```

Update `version`, `src.url`, and `src.hash` in `package.nix`. Compare the download
hash with the release asset digest, inspect the extracted layout and runtime
dependencies, then build and repeat the graphical checks. Release assets may be
replaced when packaging changes; investigate any hash mismatch before updating
the pin. Evaluation never queries a moving "latest" version. If a pinned archive
is removed, new builds will need a new available source and matching hash.

The [official Ubuntu instructions](https://wiki.anycubic.com/en/software-and-app/anycubic-slicer-next-linux)
use an installer at `https://cdn-universe-slicer.anycubic.com/install/AnycubicSlicerNextInstaller.sh`.
The vendor index is at `https://cdn-universe-slicer.anycubic.com/prod/dists/noble/main/binary-amd64/Packages`.
If official hosting recovers, a return to Debian extraction requires adjusting
the payload unpacking as well as the URL and checksum; do not run the Ubuntu
installer on NixOS.

Update the standalone dependency pin with `nix flake update nixpkgs`, then repeat
the checks. This is separate from updating the slicer itself.
