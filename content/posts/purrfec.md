+++
title = "Launching purrfec.com: Patent-Free, Open-Source Forward Error Correction"
date = "2026-12-17"
cover = "posts/purrfec/purrfec_banner.png"
description = "purrrrr + FEC: Five fast, patent-free SIMD error correction and set reconciliation libraries in C/C++, Rust, Go, and Python."
+++

I put together **[purrfec.com](https://purrfec.com)** as one home for five **patent-free, open-source** Forward Error Correction (FEC) and set reconciliation libraries I have been building.

The name is a pun — **purrrrr + FEC** — because your data should always land on its feet.

If you have never worked with **Forward Error Correction** before, the idea is simple: whenever you send UDP packets over a lossy network, broadcast files over multicast, or stripe objects across drives in a storage cluster, pieces go missing. Waiting for a retransmission adds round-trip delay — and for live video, multicast, or a dead disk, waiting is either too slow or impossible. FEC weaves lightweight mathematical parity into your data up front so the receiver can rebuild what was lost on the spot.

A surprising amount of modern error correction is tangled up in patents (from classic fountain codes to newer wireless decoders). Every library on **purrfec.com** is built strictly from open, unencumbered mathematics and released under a permissive **BSD-3-Clause** license so anyone can ship it freely in commercial or open-source software.

## Five Patent-Free Cats, Five Regimes

Instead of cramming unrelated math into one bloated library, each project focuses on one problem domain:

* **[Cheetah](https://github.com/catid/cheetah)** — High-throughput Reed-Solomon block FEC for fixed-rate storage stripes, archival blobs, incremental parity updates, and silent bit-rot healing.
* **[Wirehair](https://github.com/catid/wirehair)** — Patent-free rateless fountain FEC (V3) for UDP file transfer and multicast where packet loss is unpredictable and you want to generate fresh repair packets on demand.
* **[Serval](https://github.com/catid/serval)** — Causal sliding-window streaming FEC for live video, VoIP, gaming, and UDP tunnels where you cannot wait to buffer a full block before sending parity.
* **[Lynx](https://github.com/catid/lynx)** — Storage-native regenerating codes and Maximally Recoverable LRCs designed to cut `4 KiB` disk and network rebuild I/O across storage clusters.
* **[Ocelot](https://github.com/catid/ocelot)** — Rateless set reconciliation for synchronizing large sets of keys across peers (mempools, relays, CRDTs, content-addressed stores) in a single round trip without knowing the difference count up front.

## Shared Design Principles

All five libraries follow the same systems ground rules:

* **100% patent-free & BSD-3-Clause:** Built strictly on open, unencumbered mathematics with prior published work credited in each repo — safe to ship anywhere without licensing headaches.
* **Zero external runtime dependencies:** C/C++20 cores with self-contained Rust, Go, and Python bindings under `bindings/` in each repo.
* **Zero hot-path heap allocations:** Caller-owned aligned workspaces, compiled without exceptions or RTTI.
* **Portable multi-ISA SIMD + formal proofs:** Runtime dispatch from AVX-512+GFNI down to SSSE3, ARM64 NEON, and portable scalar C++, backed by machine-checked Lean 4 proofs for key algebraic invariants.

## Live Benchmarks, Math & Quick Starts

These libraries are under active development and the benchmark numbers keep moving quickly, so rather than duplicating stale tables here, everything up to date lives on **[purrfec.com](https://purrfec.com)** and inside each repository's `README.md`, `BENCHMARKS.md`, and `math.md`.

Head over to **[purrfec.com](https://purrfec.com)** to compare the libraries, pick the right one for your workload, and jump into the code. If you try them out on your own hardware or workloads, I would love to hear how they perform.
