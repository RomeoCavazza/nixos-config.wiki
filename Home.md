[![NixOS](https://img.shields.io/badge/NixOS-26.05-5277C3?logo=nixos&logoColor=white)](https://nixos.org)
[![Hyprland](https://img.shields.io/badge/Hyprland-v0.55.4-blue)](https://hyprland.org)
[![Home Manager](https://img.shields.io/badge/Home%20Manager-Integrated-4E9A06)](https://github.com/nix-community/home-manager)
[![SOPS-nix](https://img.shields.io/badge/Secrets-SOPS%2FAge-FF6600)](https://github.com/Mic92/sops-nix)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Loki%20%7C%20Grafana-0E7490?logo=grafana&logoColor=white)

![Architecture](images/nixos-config/assets/architecture.png?v=20260707_9)

## The System

This repository is the contract for one machine: my Legion workstation. The flake exposes [`nixosConfigurations.legion`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake.nix), then rebuilds the full host as one transaction:

- **System** — boot chain, kernel, NVIDIA/Prime, disk layout, services, and security controls from [`hosts/legion/default.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/hosts/legion/default.nix) and its selected profiles.
- **Home Manager** — shell, editors, desktop tools, user packages, and pinned dotfile inputs from [`home/tco/default.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/home/tco/default.nix).

Both layers share the same locked inputs in [`flake.lock`](https://github.com/RomeoCavazza/nixos-config/blob/main/flake.lock): if one side fails, the whole switch aborts. Secrets are decrypted with SOPS/Age only at activation into RAM-backed tmpfs, while Prometheus, Loki, and Grafana keep the running system observable under real workloads.

## Wiki

Start with [Architecture](https://github.com/RomeoCavazza/nixos-config/wiki/Architecture) for the map: flake entry points, profile composition, Home Manager wiring, system modules, and the shared token layer that keeps the desktop coherent.

[Security](https://github.com/RomeoCavazza/nixos-config/wiki/Security) explains the machine's trust boundaries: LUKS, Secure Boot, TPM2 unlock, SOPS/Age secrets, Restic, and Backblaze B2.

[Observability](https://github.com/RomeoCavazza/nixos-config/wiki/Observability) covers the feedback loop: Prometheus metrics, Loki logs, Grafana dashboards, snapshot publication, and where to look when the host behaves strangely.
