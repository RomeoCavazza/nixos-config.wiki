This page covers disk encryption, verified boot, secrets, and backups, with hardening influenced by [cloud-gouv/securix](https://github.com/cloud-gouv/securix) and [bureautix-example](https://github.com/cloud-gouv/bureautix-example), but tailored to one workstation. The posture is simple: public repo means encrypted secrets; portable machine means LUKS + Secure Boot + TPM2; remote backups leave only after client-side encryption.

---

## Disk and Boot

<p align="left">
  <img src="https://img.shields.io/badge/disko-declarative%20layout-5277C3?style=flat" alt="disko">
  <img src="https://img.shields.io/badge/LUKS2-encrypted%20disk-111111?style=flat" alt="LUKS2">
  <img src="https://img.shields.io/badge/Lanzaboote-Secure%20Boot-7EBAE4?style=flat" alt="Lanzaboote">
  <img src="https://img.shields.io/badge/TPM2-auto%20unlock-4A86CF?style=flat" alt="TPM2">
  <img src="https://img.shields.io/badge/KVM-virtualization-0E7490?style=flat" alt="KVM">
</p>

The NVMe keeps the shared ESP, Microsoft reserved partition, Windows partition, and WinRE as `p1`–`p4`, then dedicates `p5` to Linux. The layout is declared in [`modules/disko/legion.nix`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/disko/legion.nix): a [LUKS2](https://gitlab.com/cryptsetup/cryptsetup) container named `legion-crypt` holds Btrfs subvolumes `@root`, `@nix`, `@home`, `@persist`, and `@swap`.

The initrd moves `@root` aside and creates a clean root subvolume on every boot. Durable identity, secrets, Secure Boot keys, GitLab/PostgreSQL/Grafana/Loki/Docker state, Promtail positions, NetworkManager connections, AccountsService data, and runner state are bind-mounted from `@persist`. Old root subvolumes are retained for 14 days. Running Disko in destructive mode can rewrite GPT and filesystem signatures; treat it as provisioning or a planned migration operation, not as a routine rebuild command.

**Verified boot.** [Lanzaboote](https://github.com/nix-community/lanzaboote) signs NixOS UKIs and installs signed systemd-boot binaries to the ESP. The firmware is in Secure Boot user mode with the local `Database Key` plus Microsoft certificates enrolled. `NixOS Lanzaboote` is first in the UEFI BootOrder and Windows Boot Manager remains registered. `timeout menu-force` keeps a permanent NixOS/Windows chooser without a countdown.

**TPM2 unlock.** A `systemd-tpm2` token is enrolled on `legion-crypt` as an additional LUKS keyslot bound to PCR 7 (Secure Boot state) via [`systemd-cryptenroll`](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html), so the disk unlocks automatically on a trusted boot — with the LUKS passphrase kept as a fallback, never replaced. `tpm2-unlock-check` verifies the token and initrd support.

**Sudo second factor.** [PAM U2F](https://github.com/Yubico/pam-u2f) is wired for `sudo` only, in `sufficient` mode: a registered FIDO key authorises `sudo`, and a missing or failed key falls back to the password. `local-security-check` reports local readiness.

> Kernel hardening (ANSSI-tailored sysctl, `protectKernelImage`, AppArmor, coredumps off) lives in [`modules/security/`](https://github.com/RomeoCavazza/nixos-config/blob/main/modules/security/), alongside the checks above.

---

## Secrets

<p align="left">
  <img src="https://img.shields.io/badge/SOPS-encrypted%20YAML-FF6600?style=flat" alt="SOPS">
  <img src="https://img.shields.io/badge/Age-X25519-30363D?style=flat" alt="Age">
  <img src="https://img.shields.io/badge/tmpfs-RAM%20only-0E7490?style=flat" alt="tmpfs">
</p>

SOPS ([getsops/sops](https://github.com/getsops/sops)) is a structured secret editor that encrypts the *values* of a YAML file while leaving the keys in plaintext. [`secrets/backup.yaml`](https://github.com/RomeoCavazza/nixos-config/blob/main/secrets/backup.yaml) looks like this once committed:

```yaml
restic_password: ENC[AES256_GCM,data:zcUjTsN4AKk=,iv:XsmQm...,type:str]
b2_key_id:       ENC[AES256_GCM,data:Y5YOcIntah1B...,type:str]
b2_app_key:      ENC[AES256_GCM,data:jLPBoTfAX0nh...,type:str]
```

The field names are visible and auditable; the values are ciphertext. [Age](https://github.com/FiloSottile/age) is the underlying primitive (X25519 + ChaCha20-Poly1305); SOPS uses it to encrypt the symmetric data key, so decryption requires the corresponding Age private key.

[`.sops.yaml`](https://github.com/RomeoCavazza/nixos-config/blob/main/.sops.yaml) currently registers one fresh Legion host recipient. The previous editor and host keys were lost during the 2026-07-11 disk migration; a separately stored administrative recipient still needs to be added for independent recovery.

```yaml
keys:
  - &host_legion age1akjpsw3d8kac2fxnprey8qh3r99m58hp8jawmm96juatme4h3q8q73sru0

creation_rules:
  - path_regex: secrets/.*\.yaml$
    key_groups:
      - age: [ *host_legion ]
```

`host_legion` corresponds to `/var/lib/sops-nix/key.txt`, itself persisted from `@persist`. Until a second recipient is added and stored independently, losing that private key would make the encrypted YAML files unrecoverable.

At `nixos-rebuild switch`, [sops-nix](https://github.com/Mic92/sops-nix) reads the machine key and decrypts `backup.yaml` and `gitlab.yaml` into RAM-backed runtime paths. Most secrets live under `/run/secrets`; the declarative user password is created earlier under `/run/secrets-for-users`. The rendered `restic-b2.env` is injected into backup services through `EnvironmentFile`, so credentials do not appear in process arguments or the journal.

**Lifecycle:**
```bash
sops secrets/backup.yaml                        # decrypt in $EDITOR, re-encrypt on save
sudo cat /run/secrets/rendered/restic-b2.env    # verify on the host
sops updatekeys secrets/backup.yaml             # after editing recipients in .sops.yaml
```

---

## Backup

<p align="left">
  <img src="https://img.shields.io/badge/restic-client--side%20encryption-00B4D8?style=flat" alt="restic">
  <img src="https://img.shields.io/badge/Backblaze%20B2-S3%20storage-E21E29?style=flat" alt="Backblaze B2">
</p>

Four independent [restic](https://github.com/restic/restic) timer/service pairs push to Backblaze B2 (S3-compatible), each with its own tag and retention:

| Job | Targets | Schedule | Retention |
|---|---|---|---|
| `b2-critical` | `~/nixos-config`, `~/.ssh`, `~/.gnupg` | 02:00 | 14d / 8w / 6m |
| `b2-data` | `~/Bureau` | 03:00 | 7d / 4w / 3m |
| `b2-sigma-rag` | Sigma/RAG raw and external source data | 03:30 | 7d / 4w / 3m |
| `b2-gitlab` | repositories, uploads, shared state, PostgreSQL dump | 04:00 | 7d / 4w / 3m |

Restic encrypts client-side before upload, so B2 never sees plaintext. A weekly Sunday `restic-restore-drill` verifies non-destructively that the repository is reachable, the latest critical snapshot is fresh, `restic check` passes, and `flake.nix` can actually be restored. The drill currently validates the critical tag rather than every backup tag.

```bash
sudo systemctl start restic-backups-b2-critical.service   # trigger a backup
sudo restic-restore-drill                                 # prove restorability
```
