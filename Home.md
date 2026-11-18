<p align="center"><img src="https://raw.githubusercontent.com/Ziad0dev/dots/main/.github/assets/banner.svg" alt="dots" width="100%"></p>

One flake that builds a NixOS desktop, a nix-darwin Mac, standalone
home-manager profiles for any machine with Nix, a disposable agent VM, and a
set of project templates.

## Contents

| Doc | Read it when |
|---|---|
| [Getting started](Getting-Started) | Putting the repo on a new machine, or forking it |
| [Workflow](Workflow) | Day-to-day: editing, rebuilding, updating, rolling back |
| [Architecture](Architecture) | You want to know how the flake, hosts, modules and home profiles fit together |
| [System modules](System-Modules) | Looking up what a file in `modules/` owns |
| [Services](Services) | Media stack, VPN namespace, local LLMs, backups, mounts, ports |
| [Offline](Offline-Knowledge-Maps-And-AI-Without-The-Internet) | The offline library, planet map, local AI and the rebuild-without-internet archive |
| [Desktop](Desktop) | Hyprland, keybinds, the Quickshell bar, lock/idle, recording, dictation |
| [Theming](Theming) | `themectl`, palette format, templates, adding a theme |
| [Development](Development) | Languages, editors, templates, tool flakes, the agent VM, foreign binaries |
| [Scripts & commands](Scripts-and-Commands) | Every `dots-*` command, `themectl`, `voxtype`, fish abbrevs |
| [Secrets](Secrets) | Managing the external encrypted SOPS file and host keys |
| [Secure Boot](Secure-Boot) | lanzaboote keys, TPM unlock |
| [Troubleshooting](Troubleshooting) | Something broke — known failure modes and rough edges |
| [Nix cheatsheet](Nix-Cheatsheet) | Quick command reference, mostly for starting projects |

Neovim has its own doc: [`config/nvim/README.md`](https://github.com/Ziad0dev/dots/blob/main/config/nvim/README.md).

These files are the source of truth. The [wiki](https://github.com/Ziad0dev/dots/wiki) is generated from them on every push to `main` — edit here, not there.

## The shape of it

```
flake.nix ──┬─ nixosConfigurations.nixos ── hosts/nixos + modules/* + home-manager(desktop)
            ├─ nixosConfigurations.vm ── hosts/vm: disko + impermanence + console auto-login + home-manager(minimal, pure)
            ├─ nixosConfigurations.installer ── ISO with dots-install and the vm host prebuilt
            ├─ checks.x86_64-linux.vm ── tests/vm.nix
            ├─ darwinConfigurations.mac ── hosts/darwin + home-manager(desktop → darwin profile)
            ├─ homeConfigurations.<user>@{linux,linux-desktop,aarch64-linux,mac}
            ├─ templates.{zig,rust,haskell,c,python,lisp,beam,typst,latex}
            └─ formatter (nixfmt-tree)

home/home.nix ── profiles/base.nix           always
             ├── profiles/linux-desktop.nix  Linux + profile "desktop"
             └── profiles/darwin.nix         macOS

config/  ── linked from the Nix store by default; dots.liveConfig = true links the checkout instead
config/themes/ + themectl ── rendered into ~/.local/state/dots/theme/
```

## Three rules

1. **`git add` before nix sees it.** The flake is a git checkout; untracked files do not exist to Nix.
2. **One owner per path.** A config directory is either a live symlink into `config/` or managed by a home-manager module, never both.
3. **Config, `.nix`, and `scripts/` edits need a rebuild by default.** `dots.liveConfig = true` makes linked `config/` paths live instead. Scripts are packaged with `writeShellApplication`, so the installed copy is always a store path.

---
<sub>Source: [`docs/README.md`](https://github.com/Ziad0dev/dots/blob/main/docs/README.md)</sub>
