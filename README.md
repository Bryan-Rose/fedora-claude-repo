# fedora-claude-repo

Self-built, GPG-signed Claude Desktop RPMs for Fedora, published as a dnf repository on GitHub Pages.

> [!WARNING]
> **Unofficial, with no affiliation to Anthropic.** This repository and its packages are not made, endorsed, or supported by Anthropic. Claude Desktop is Anthropic's proprietary software; these packages repackage Anthropic's official Linux `.deb` using the community [`aaddrick/claude-desktop-debian`](https://github.com/aaddrick/claude-desktop-debian) tooling at a reviewed commit.
>
> It is a personal build, published as-is with no warranty, no support, and no guarantee of updates. If you install from this repository you are trusting this repository's signing key and build. Use at your own risk. Please don't report problems with these packages to Anthropic or upstream.

## Install (Fedora, x86_64)

> Don't install Anthropic's official `claude-desktop` alongside this package. Both use `~/.config/Claude`, so run only one of them at a time.

### 1. Add the repository

```bash
sudo tee /etc/yum.repos.d/claude-desktop.repo >/dev/null <<'EOF'
[claude-desktop-local]
name=Claude Desktop (self-built, unofficial)
baseurl=https://bryan-rose.github.io/fedora-claude-repo/rpm
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://bryan-rose.github.io/fedora-claude-repo/RPM-GPG-KEY
EOF
```

### 2. Check and import the signing key

Download the key once into a private directory, then check that same file before rpm trusts it:

```bash
d=$(mktemp -d)
curl -fsSLo "$d/RPM-GPG-KEY" https://bryan-rose.github.io/fedora-claude-repo/RPM-GPG-KEY
gpg --show-keys "$d/RPM-GPG-KEY"
```

The fingerprint must be `5DAB838BDB269D9E0A1F5F63BB2FAD090BCEB63D` (see [`docs/signing.md`](docs/signing.md)), and it must be the **only** key listed. If either check fails, stop. Only then import it, in the same shell:

```bash
sudo rpm --import "$d/RPM-GPG-KEY"
rm -rf "$d"
```

### 3. Install

```bash
sudo dnf install claude-desktop-fedora
```

This pulls in `claude-desktop-unofficial` plus its runtime dependencies, including Cowork's recommended packages (bubblewrap, qemu-system-x86, edk2-ovmf, virtiofsd). Updates then arrive through `sudo dnf upgrade`.

It also keeps Chromium's sandbox on under Wayland (the launcher turns it off by default). Log out and back in once after installing so your session picks this up. To turn the sandbox off again, put `CLAUDE_FORCE_SANDBOX=0` in `~/.config/environment.d/90-claude-sandbox.conf`. The file name must sort after `60-claude-desktop-fedora.conf`, because environment.d applies files in name order and the last one wins.

See [`docs/desktop-setup.md`](docs/desktop-setup.md) for checking the install, clearing old launcher logs, and removing the packages.

## Status

The build, publish and upstream-watch pipeline is running. Its requirements are in [`openspec/specs/`](openspec/specs/); the original design and task list are archived in [`openspec/changes/archive/2026-11-22-add-rpm-pipeline/`](openspec/changes/archive/2026-11-22-add-rpm-pipeline/). Open work is tracked in [issues](https://github.com/Bryan-Rose/fedora-claude-repo/issues).
