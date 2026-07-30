This page is the reading map for the repository: where each directory lives, why it exists, and how the flake assembles the machine.

Read the repo through three rules:

- [`flake.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake.nix) and [`flake.lock`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake.lock) are the build contract: inputs, pinned versions, and a single NixOS output — `nixosConfigurations.legion`.
- The machine is **composed from profiles**: [`hosts/legion/profiles.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/hosts/legion/profiles.nix) names the active bundles, [`flake/select-profiles.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/select-profiles.nix) collects their modules, and [`flake/mk-host.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/mk-host.nix) builds the system with Home Manager embedded — so system and user state switch together.
- Colours and fonts are **tokens** in [`lib/`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/), consumed by every desktop component from one source.

## The Flake Stays Thin

```text
.
├── flake.nix
├── flake.lock
├── flake/
│   ├── mk-app.nix
│   ├── mk-host.nix
│   ├── quality.nix
│   └── select-profiles.nix
└── lib/
    └── locality.nix
```

[`flake.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake.nix) is a table of orientation: it declares inputs and delegates logic to [`flake/`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/). [`mk-host.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/mk-host.nix) builds a host, [`quality.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/quality.nix) holds the checks, apps, and devShell, and [`lib/locality.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/locality.nix) carries the local constants (user, host, paths). The root exposes one system output, plus `checks`, `apps`, `formatter`, and a `devShell`.

---

## Profiles Compose the Machine

```text
.
├── profiles/
│   ├── boot.nix
│   ├── core.nix
│   ├── desktop-hyprland.nix
│   ├── hardware.nix
│   ├── launcher.nix
│   ├── observability.nix
│   ├── services.nix
│   └── default.nix
└── hosts/legion/
    └── profiles.nix
```

Features are **bundles**, not a long static import list. [`profiles/default.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/profiles/default.nix) declares each profile with `system` and/or `home` outputs; [`hosts/legion/profiles.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/hosts/legion/profiles.nix) picks the active stack:

```nix
[ "core" "boot" "hardware" "services" "desktop-hyprland" "launcher" "observability" "tco-home" ]
```

[`flake/select-profiles.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/select-profiles.nix) resolves those names to module lists; [`mk-host.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake/mk-host.nix) feeds the `system` modules to NixOS and the `home` modules to Home Manager. A second host would list a different subset without touching anything else.

---

## System Modules by Domain

```text
modules/
├── boot/
├── core/
├── desktop/
├── disko/
├── hardware/
├── observability/
├── security/
├── services/
└── theme/
```

[`modules/`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/) is system-only, grouped by domain: `boot`, `core`, `desktop`, `disko`, `hardware`, `observability`, `security`, `services`, `theme`. Each profile imports what it needs — for example [`profiles/services.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/profiles/services.nix) pulls backups, GitLab and its runner, Guix, Hermes, nginx, Ollama, and virtualisation. The declarative disk layout ([`modules/disko/legion.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/disko/legion.nix)), Btrfs root rollback, persistent bind mounts, and boot/secrets wiring live here too — see [Security](https://github.com/RomeoCavazza/nixos-config/wiki/Security).

---

## User Layer

```text
home/tco/
├── default.nix
├── dotfiles.nix
├── packages/
├── hyprland/
├── scripts/
├── shell.nix
├── tui.nix
└── apps.nix
```

[`home/tco/default.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/home/tco/default.nix) is the Home Manager entry. Packages are grouped by context in [`home/tco/packages/`](https://github.com/RomeoCavazza/nixos-config/blob/main/home/tco/packages/) (cli, dev, data, cad, embedded, theme, fonts…), the desktop lives in [`home/tco/hyprland/`](https://github.com/RomeoCavazza/nixos-config/blob/main/home/tco/hyprland/), and [`home/tco/dotfiles.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/home/tco/dotfiles.nix) links the standalone config repos (Hyprland, Waybar, Rofi, Conky, foot, Neovim, Doom Emacs) — each pinned as a flake input — into `$HOME`. Home Manager uses the same `pkgs` as NixOS via `useGlobalPkgs = true`.

---

## Design Tokens

```text
.
├── lib/
│   ├── palette.nix
│   ├── colors.nix
│   └── fonts.nix
└── modules/theme/
    ├── default.nix
    └── stylix.nix
```

[`lib/`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/) holds the shared tokens: [`palette.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/palette.nix) (Catppuccin Mocha colours), [`colors.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/colors.nix) (hex/rgba renderers per consumer), and [`fonts.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/lib/fonts.nix) (typography). [`modules/theme/`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/theme/) exposes them as `theme.{name,accent,palette,typography,wallpaper}`. A palette edit propagates to Waybar, Rofi, Conky, and Hyprland at once, because each consumer is generated from these tokens.

---

## Nix Ergonomics

```text
.
├── modules/core/
│   ├── nix.nix
│   ├── nix-ld.nix
│   └── nixpkgs-policy.nix
├── config/bin/
│   ├── rebuild
│   ├── nix-metrics
│   └── nix-flamegraph.py
└── flake/
    └── quality.nix
```

[`modules/core/nix.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/core/nix.nix) pins the flake registry and `nixPath` to this flake's locked nixpkgs (so `nix run nixpkgs#…` resolves to the same nixpkgs as the system), enables flakes, schedules weekly GC, and prints an `nvd diff` of package changes after every `nixos-rebuild switch`. `nix run .#quality` runs the local gate — nixfmt, deadnix, statix, grafana-check, and `nix flake check` — and the same checks gate CI.
