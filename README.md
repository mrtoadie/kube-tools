# ⎈ kube-tools

<div align="center">
    <img src="assets/img/header.svg" alt="kube-tools — Terminal-first Kubernetes CLI collection" >

![badge-go](https://img.shields.io/badge/Go-00ADD5?style=flat-square&logo=go&logoColor=white) ![badge-k8s](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![badge-cli](https://img.shields.io/badge/CLI-Terminal--first-76B900?style=flat-square) ![Platform](https://img.shields.io/badge/platform-linux%20amd64%20%7C%20arm64-blue?style=flat-square&logo=linux&logoColor=white)

**A growing collection of lightweight, terminal-first CLI tools for Kubernetes operators — built and battle-tested on a real homelab cluster.**

</div>

---

## Why this collection?

Every tool in here started the same way: I hit a recurring problem running my k3s homelab (4× Raspberry Pi, mixed control-plane and worker nodes) and got tired of typing the same pipelines over and over. So I built small, focused Go binaries that do one job well — no daemons, no dependencies beyond a kubeconfig, nothing shipped out of your machine.

All tools:

- **Zero-install Go binaries** — static compilation, `CGO_ENABLED=0`, stripped & UPX-compressed where it helps
- **Nothing leaves your machine** — all data stays local, no telemetry, no phone-home
- **Run anywhere** — tested on Arch Linux (amd64) and Raspberry Pi OS (arm64)
- **Open-source** — MIT-licensed

## The tools

### [clustercheck](https://github.com/mrtoadie/go-clustercheck) — Production readiness, scored

Audits a cluster across ~11 weighted categories (control-plane health, pod restarts, PDBs, quotas, PSA labels, PV hygiene, backups …) and produces a color-graded readiness score, as terminal output or Markdown report.

[![clustercheck-release](https://img.shields.io/github/v/release/mrtoadie/go-clustercheck?style=flat-square&label=release)](https://github.com/mrtoadie/go-clustercheck/releases) [![clustercheck-downloads](https://img.shields.io/github/downloads/mrtoadie/go-clustercheck/total?style=flat-square&label=downloads)](https://github.com/mrtoadie/go-clustercheck/releases) ![GitHub Repo stars](https://img.shields.io/github/stars/mrtoadie/go-clustercheck?label=Stars&style=flat-square&logo=github&logoColor=white) [![Last release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmrtoadie%2Fgo-clustercheck%2Fbadges%2Fbadge.json&style=flat-square&logo=github)](https://github.com/mrtoadie/go-clustercheck/releases)

### [kubediff](https://github.com/mrtoadie/go-kubediff) — Snapshot & compare

Takes point-in-time snapshots of your cluster's workloads and diffs the two most recent ones — spot drift, unintended changes and renegade rollouts before they bite.

[![kubediff-release](https://img.shields.io/github/v/release/mrtoadie/go-kubediff?style=flat-square&label=release)](https://github.com/mrtoadie/go-kubediff/releases) [![kubediff-downloads](https://img.shields.io/github/downloads/mrtoadie/go-kubediff/total?style=flat-square&label=downloads)](https://github.com/mrtoadie/go-kubediff/releases) ![GitHub Repo stars](https://img.shields.io/github/stars/mrtoadie/go-kubediff?label=Stars&style=flat-square&logo=github&logoColor=white) [![Last release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmrtoadie%2Fgo-kubediff%2Fbadges%2Fbadge.json&style=flat-square&logo=github)](https://github.com/mrtoadie/go-kubediff/releases)

### [kubecontext-switcher](https://github.com/mrtoadie/go-kubecontext-switcher) — Contexts, without the typing

An interactive selector (Charm `huh`) for your kubeconfig contexts: list, pick, switch — faster than `kubectl config use-context`, friendlier than muscle memory.

[![kubecontext-release](https://img.shields.io/github/v/release/mrtoadie/go-kubecontext-switcher?style=flat-square&label=release)](https://github.com/mrtoadie/go-kubecontext-switcher/releases) [![kubecontext-downloads](https://img.shields.io/github/downloads/mrtoadie/go-kubecontext-switcher/total?style=flat-square&label=downloads)](https://github.com/mrtoadie/go-kubecontext-switcher/releases) ![GitHub Repo stars](https://img.shields.io/github/stars/mrtoadie/go-kubecontext-switcher?label=Stars&style=flat-square&logo=github&logoColor=white) [![Last release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmrtoadie%2Fgo-kubecontext-switcher%2Fbadges%2Fbadge.json&style=flat-square&logo=github)](https://github.com/mrtoadie/go-kubecontext-switcher/releases)

### [velero-manager](https://github.com/mrtoadie/go-velero-manager) — Backups under control

Interactive management for Velero backups and schedules: browse, trigger, edit retention, separate manual vs. scheduled backups — all from one TUI.

[![veleromanager-release](https://img.shields.io/github/v/release/mrtoadie/go-velero-manager?style=flat-square&label=release)](https://github.com/mrtoadie/go-velero-manager/releases) [![veleromanager-downloads](https://img.shields.io/github/downloads/mrtoadie/go-velero-manager/total?style=flat-square&label=downloads)](https://github.com/mrtoadie/go-velero-manager/releases) ![GitHub Repo stars](https://img.shields.io/github/stars/mrtoadie/go-velero-manager?label=Stars&style=flat-square&logo=github&logoColor=white) [![Last release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmrtoadie%2Fgo-velero-manager%2Fbadges%2Fbadge.json&style=flat-square&logo=github)](https://github.com/mrtoadie/go-velero-manager/releases)

## Tested on

Developed on **Arch Linux** with **k3s** and **minikube** as reference environments.

| Platform                                                                                                                       | Notes                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| ![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white)               | Primary development environment (x86_64) |
| ![minikube](https://img.shields.io/badge/minikube-326CE5?style=flat-square&logo=kubernetes&logoColor=white)                    | Local single-node testing                |
| ![k3s](https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black)                                     | Multi-node Raspberry Pi 4 cluster        |
| ![Raspberry Pi OS](https://img.shields.io/badge/Raspberry%20Pi%20OS-A22846?style=flat-square&logo=raspberrypi&logoColor=white) | ARM64                                    |

## Quick start

Each tool ships as a single static binary for `linux/amd64` and `linux/arm64` on its GitHub Releases page:

```bash
curl -sL https://github.com/mrtoadie/go-clustercheck/releases/latest/download/go-clustercheck_linux_arm64.tar.gz | tar xz
./go-clustercheck --kubeconfig ~/.kube/config
```

Arch Linux users can grab the AUR packages instead (`kubecontext` and friends).

## Why a collection repo?

The individual tools live in their own repositories — independent releases, clean CI, per-tool issues. This repo is the front door: one place to see how the tools fit together, where the collection is headed, and how they share the same design philosophy (minimal dependencies, readable terminal output, exit codes you can use in scripts).

---

<div align="center">
<i>No pods were harmed during testing.</i> 🐧
</div>
