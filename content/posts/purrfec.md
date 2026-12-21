+++
title = "Launching purrfec.com: Patent-Free, Open-Source Forward Error Correction"
date = "2026-12-17"
lastmod = "2026-12-21"
cover = "posts/purrfec/purrfec_banner.png"
description = "purrrrr + FEC: Six fast, patent-free SIMD error correction and set reconciliation libraries in C/C++, Rust, Go, and Python — backed by 200 Lean 4 proofs and open defensive prior-art whitepapers."
+++

I put together **[purrfec.com](https://purrfec.com)** as one home for six **patent-free, open-source** Forward Error Correction (FEC) and set reconciliation libraries I have been building.

The name is a pun — **purrrrr + FEC** — because your data should always land on its feet.

If you have never worked with **Forward Error Correction** before, the idea is simple: whenever you send UDP packets over a lossy network, broadcast files over multicast, stripe objects across drives in a storage cluster, or pull weak radio and optical frames out of noise, pieces go missing or get corrupted. Waiting for a retransmission adds round-trip delay — and for live video, multicast, weak-signal links, or a dead disk, waiting is either too slow or impossible. FEC weaves lightweight mathematical parity into your data up front so the receiver can rebuild what was lost on the spot.

A surprising amount of modern error correction is tangled up in patents (from fountain and Turbo codes to wireless LDPC/Polar decoders). Every library on **purrfec.com** is built strictly from open, unencumbered mathematics and released under a permissive **BSD-3-Clause** license — and all newly originated methods, algorithms, and wire formats described in our technical whitepapers are dedicated to the **public domain as open defensive prior art**, so anyone can ship them freely in commercial or open-source software.

## Six Patent-Free Cats, Six Regimes

Instead of cramming unrelated math into one bloated library, each project focuses on one problem domain:

* **[Cheetah](https://github.com/catid/cheetah)** — High-throughput Reed-Solomon block FEC for fixed-rate storage stripes, massive blocks up to 16.7 million shards, unpadded shard lengths, zero-workspace delta parity updates, and in-place silent bit-rot healing.
* **[Wirehair](https://github.com/catid/wirehair)** — Patent-free rateless fountain FEC for UDP file transfer, multicast, and high-RTT links where packet loss is unpredictable and you want to generate fresh repair packets on demand with near-zero exact-`K` overhead.
* **[Serval](https://github.com/catid/serval)** — Unified causal sliding-window streaming FEC for live video, VoIP, gaming, and UDP tunnels where you cannot wait to buffer a full block before sending parity, with built-in multi-tier priority protection for keyframes and automatic tiny-packet framing.
* **[Lynx](https://github.com/catid/lynx)** — Storage-native regenerating codes and Maximally Recoverable LRCs designed to cut `4 KiB` disk and network rebuild I/O across storage clusters while preserving full Reed-Solomon fault tolerance.
* **[Ocelot](https://github.com/catid/ocelot)** — Fast algebraic set reconciliation for synchronizing large sets of keys across peers (mempools, relays, CRDTs, content-addressed stores) with near-floor bandwidth, one-way rateless streaming, and 128-bit Verify-Then-Commit soundness.
* **[Bobcat](https://github.com/catid/bobcat)** — Clean-room soft-decision FEC and frame verification for weak-signal wireless, HF/VHF/satellite radio, IoT/RFID, and 2D optical codes — using deterministic fixed-point integer LLR decoding, impulse noise blanking, and strict null-noise gating (`bobcat_verify`) to recover deeper into the noise without false accepts.

## Shared Design Principles

All six libraries follow the same systems ground rules:

* **100% patent-free, BSD-3-Clause & public-domain methods:** Built strictly on open, unencumbered mathematics with prior published work credited in each repo, backed by four technical whitepapers dedicating every newly originated construction into the public domain as defensive prior art.
* **Zero external runtime dependencies:** C/C++20 cores with self-contained Rust, Go, and Python bindings under `bindings/` in each repo.
* **Zero hot-path heap allocations:** Caller-owned 64-byte-aligned workspaces, compiled without exceptions or RTTI.
* **Portable multi-ISA SIMD + 200 formal Lean 4 proofs:** Runtime dispatch from `AVX-512+GFNI` down to `SSSE3`, `ARM64 NEON`, `WASM SIMD128`, and portable scalar C++, backed by **200 machine-checked Lean 4 theorems** (zero `sorry`s) across all six libraries, including curated novel-math theorem suites prepared for the Palomar formal math registry.

## Whitepapers, Visual Explainers & Live Benchmarks

These libraries are under active development and the benchmark numbers keep moving quickly, so rather than duplicating stale tables here, everything up to date lives on **[purrfec.com](https://purrfec.com)** — including 3D animated explainers for every codec, headline benchmark charts, and each repository's `README.md`, `BENCHMARKS.md`, and `math.md`.

All four technical whitepapers in the defensive prior-art portfolio are now published with permanent Zenodo DOIs and mirrored in each repository's `docs/papers/` directory (PDF, Markdown, and LaTeX):

* **Block Fountain, Tower-FFT & Distributed Storage (Wirehair, Cheetah, Lynx):** [Zenodo DOI 10.5281/zenodo.25497474](https://doi.org/10.5281/zenodo.25497474) · [PDF](https://github.com/catid/wirehair/blob/master/docs/papers/01_block_tower_storage_fec.pdf) · [Markdown](https://github.com/catid/wirehair/blob/master/docs/papers/01_block_tower_storage_fec.md)
* **Causal Sliding-Window Streaming & UEP (Serval):** [Zenodo DOI 10.5281/zenodo.25472227](https://doi.org/10.5281/zenodo.25472227) · [PDF](https://github.com/catid/serval/blob/main/docs/papers/02_streaming_uep_fec.pdf) · [Markdown](https://github.com/catid/serval/blob/main/docs/papers/02_streaming_uep_fec.md)
* **Algebraic Rateless Set Reconciliation (Ocelot):** [Zenodo DOI 10.5281/zenodo.25497765](https://doi.org/10.5281/zenodo.25497765) · [PDF](https://github.com/catid/ocelot/blob/main/docs/papers/03_algebraic_rateless_set_reconciliation.pdf) · [Markdown](https://github.com/catid/ocelot/blob/main/docs/papers/03_algebraic_rateless_set_reconciliation.md)
* **Clean-Room Wireless & Optical Soft-Decision FEC (Bobcat):** [Zenodo DOI 10.5281/zenodo.25472467](https://doi.org/10.5281/zenodo.25472467) · [PDF](https://github.com/catid/bobcat/blob/main/docs/papers/04_cleanroom_wireless_radio_fec.pdf) · [Markdown](https://github.com/catid/bobcat/blob/main/docs/papers/04_cleanroom_wireless_radio_fec.md)

Head over to **[purrfec.com](https://purrfec.com)** to compare the libraries, pick the right one for your workload, and jump into the code. If you try them out on your own hardware or workloads, I would love to hear how they perform.
