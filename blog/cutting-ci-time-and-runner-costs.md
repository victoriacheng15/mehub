---
title: "Cutting CI Time and Runner Costs"
description: "Consolidating fragmented polyglot pipelines into a unified runner reduced cloud virtual machine overhead, eliminated setup waste, and ran approximately 28 seconds faster."
date: 2026-12-29
tags: ["automation", "platform", "cloud"]
draft: true
---

## The Hidden Cost of Micro-Jobs

Segmenting every testing tool into its own continuous integration job creates an illusion of modularity. A separate job box appears neat in the user interface, but it hides a major operational penalty. In GitHub Actions, each job does not just run a separate process. According to the [official GitHub documentation on GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners), every job allocates an isolated, ephemeral cloud virtual machine provisioned on Microsoft Azure.

Running isolated jobs for Go vetting, Python checking, and Markdown linting resulted in excessive setup overhead:

```text
  [ Push Event ]
        |
        +---> [ VM 1: File Changes Check ] ~6s
        +---> [ VM 2: Python Lint & Test ] ~13s
        +---> [ VM 3: Go Lint & Test ]     ~19s
        +---> [ VM 4: Go BDD Tests ]       ~19s
        +---> [ VM 5: Markdown Lint ]      ~11s
        +---> [ VM 6: Kubernetes Lint ]    ~15s
```

The evidence is visible directly inside the `Set up job` step of any GitHub Actions log:

```text
App Lint & Test  Set up job  Runner Image Provisioner: Hosted Compute Agent
App Lint & Test  Set up job  Worker ID: {c4102b69-6433-4004-8537-67c688bee0e5}
App Lint & Test  Set up job  Azure Region: northcentralus
App Lint & Test  Set up job  Operating System: Ubuntu 24.04.5 LTS
App Lint & Test  Set up job  Runner Image: ubuntu-24.04
```

The mismatch lies between virtual machine startup time and actual tool execution speed:

- Each job spins up a dedicated Azure virtual machine provisioned with 4 vCPUs, 16 GB RAM, and 14 GB of SSD storage (detailed in [GitHub's standard runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories)). Booting the operating system, cloning the repository, and installing toolchains spends significant time repeating setup steps on every separate runner.
- Modern compiled utilities like `ruff` finish checking in just 15 milliseconds. Dedicating a full virtual machine to a sub-second task means almost all runner time is spent on environment setup.
- Across the runners, approximately 53 cumulative seconds were spent purely on setup steps (virtual machine provisioning, repository checkout, and toolchain installation) before any tests or checks actually ran.

---

## Architectural Shift: Single Runner Consolidation

The solution collapses polyglot application steps into a unified runner while preserving an isolated container runner for Kubernetes manifests. Instead of allocating six virtual machines across regions, three runners handle changes detection, application verification, and cluster manifest linting.

```text
  [ Push Event ]
        |
        +---> [ VM 1: File Changes Check ] ~6s
        |
        +---> [ VM 2: Unified App Runner ] ~47s
        |          |
        |          +--> Setup Go & uv (Once)
        |          +--> Unified Lint: Go + Python + Markdown
        |          +--> Python Unit Tests
        |          +--> Go Unit & BDD Tests
        |
        +---> [ VM 3: Kubernetes Lint ]    ~15s
                   |
                   +--> Containerized Kube-Linter Action
```

This consolidation relies on four specific architectural rules:

- Single application checkout: The repository is cloned once for Go, Python, and Markdown, eliminating redundant network pulls.
- Warm dependency caching: Go modules and Python virtual environments stay resident in local disk caches.
- Isolated container linting: A dedicated third runner executes `kube-linter-action` in a self-contained container without polluting local application dependencies.
- Native toolchain speed: Compiled utilities run fast enough that sequential execution outperforms cloud VM provisioning latency.

---

## Measured Outcomes and Telemetry

Benchmarking consecutive workflow runs demonstrated immediate improvements across duration and cloud consumption:

| Pipeline Dimension | Before (Split Jobs) | After (Unified Runner) | Efficiency Gain |
| :--- | :--- | :--- | :--- |
| Active Cloud VMs | 6 VMs | 3 VMs | 50% fewer VMs (6 -> 3) |
| Cumulative Setup Latency | ~53s across VMs | ~5.5s on app VM | ~48s waste eliminated |
| Total Pipeline Duration | ~1m 15s | ~47s | ~28s faster |

Sequential execution inside a single virtual machine finished faster than parallel multi-VM execution. Skipping redundant operating system boots removed ~28 seconds of total wall-clock latency.

---

## Conclusion

Micro-job pipelines create an illusion of modularity, but they introduce a severe compute tax. In GitHub Actions, every parallel job provisions an independent, ephemeral cloud virtual machine. When modern compiled linters complete in milliseconds, spending runner time on repeated operating system boots and repository checkouts makes setup overhead the primary bottleneck.

My goal was to eliminate runner sprawl by consolidating application checks into a single runner. The trade-off is deliberate: sequential execution inside a single virtual machine foregoes theoretical multi-machine parallelism, but it eliminates redundant environment setups and cuts wall-clock pipeline duration by ~28 seconds. Aligning co-located checks to their shared blast radius while isolating containerized linters keeps the pipeline lean, predictable, and fast.

---

## References

- [GitHub Docs: Standard runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories) (standard Linux runners allocate 4 vCPUs, 16 GB RAM, and 14 GB SSD storage).
- [GitHub Docs: About GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners) (ephemeral, dedicated virtual machines provisioned per job).
- [GitHub Docs: Understanding GitHub Actions - Jobs](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#jobs) (each job runs in an independent virtual machine instance).


