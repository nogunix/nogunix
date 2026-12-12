# Hi, I'm Nogunix

I'm Masaharu Noguchi, an Associate Consultant at Red Hat based in Tokyo, Japan.

I work across the whole Linux stack — from the kernel up to the platforms built on it.

## What I work on

- **Kernel** — kernel internals, crash dump analysis (kdump / vmcore), and upstream contributions across bug fixes, KUnit tests, and documentation ([lore.kernel.org](https://lore.kernel.org/all/?q=f:nogunix@gmail.com))
- **RHEL / Fedora** — distribution-level troubleshooting and OSS packaging; I maintain personal Copr builds of user-facing packages ([My Copr repos](https://copr.fedorainfracloud.org/coprs/nogunix/))
- **OpenShift** — automated cluster deployment (SNO, Compact HA, disconnected environments), OpenShift Virtualization (CNV), and release / upgrade / CVE investigation
- **AI & MCP tooling** — building and contributing to MCP servers and agent workflows for Linux and OpenShift troubleshooting, knowledge search, and source analysis

## Projects

What I build and maintain in my personal capacity:

- [usb-wakeup-blocker](https://github.com/nogunix/usb-wakeup-blocker) — a script and systemd service to precisely control which devices can wake a Linux system from sleep
- [linux-japanese-font-fix](https://github.com/nogunix/linux-japanese-font-fix) — a Fontconfig setting that fixes common Japanese font rendering issues (the "Chinese font problem") on non-Japanese locales
- [fedora-vm-builder](https://github.com/nogunix/fedora-vm-builder) — an Ansible + OpenTofu builder for disposable Fedora VMs with kdump and kernel debuginfo pre-configured
- [sno-auto-builder](https://github.com/nogunix/sno-auto-builder) — automated full OpenShift (SNO and 3-node Compact HA, including proxy/disconnected setups) deployment on Fedora / CentOS Stream / Ubuntu + libvirt using Ansible and OpenTofu
- [oc-help-ja](https://github.com/nogunix/oc-help-ja) — unofficial Japanese translation of all `oc` (OpenShift CLI) `--help` outputs, auto-updated weekly via GitHub Actions
- [ocp-source-collector](https://github.com/nogunix/ocp-source-collector) — builds an offline source corpus for an OpenShift release: payload component sources, node-OS SRPMs, operator catalogs and their operands, and the Go/Rust/Node/Python dependencies underneath, packaged as one mountable squashfs you can grep, browse in OpenGrok/Zoekt, or query over MCP
- [janus](https://github.com/nogunix/janus) — a Claude Code & Antigravity plugin that runs an OpenShift / RHEL / CNV research and investigation pipeline

Check out [all my repositories](https://github.com/nogunix?tab=repositories) for more.

## About the name

**Nogunix** reflects my appreciation for the Unix philosophy:

> Write programs that do one thing and do it well. Write programs to work together. Handle text streams, because that is a universal interface.
>
> — Doug McIlroy

I try to apply this principle in my projects — keeping them simple, modular, and composable.

## GitHub

<details>
<summary>Stats for nerds</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nogunix&theme=github_dark">
  <img alt="GitHub profile summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nogunix&theme=default">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=nogunix&theme=github_dark">
  <img alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=nogunix&theme=default">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=nogunix&theme=github_dark&utcOffset=9">
  <img alt="Commits by time of day" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=nogunix&theme=default&utcOffset=9">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nogunix&theme=github_dark">
  <img alt="Repositories per language" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nogunix&theme=default">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=nogunix&theme=github_dark">
  <img alt="Most-committed languages" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=nogunix&theme=default">
</picture>

</details>
