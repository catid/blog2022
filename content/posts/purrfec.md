+++
title = "Launching purrfec.com: Patent-Free, Open-Source Forward Error Correction"
date = "2026-12-17"
lastmod = "2026-12-22"
cover = "posts/purrfec/purrfec_banner.png"
description = "purrrrr + FEC: Six patent-free SIMD error correction and set reconciliation libraries plus Caracal 3D fiducials (0.1.0-alpha) — backed by 201 Lean 4 proofs, live Palomar registrations, and open defensive prior-art whitepapers."
+++

I put together **[purrfec.com](https://purrfec.com)** as one home for a family of **patent-free, open-source** Forward Error Correction (FEC), set reconciliation, and soft-decision coding libraries I have been building — six core libraries plus **Caracal**, a new **0.1.0-alpha** 3D fiducial marker preview built with the same zero-allocation radio-receiver philosophy.

The name is a pun — **purrrrr + FEC** — because your data should always land on its feet.

If you have never worked with **Forward Error Correction** before, the idea is simple: whenever you send UDP packets over a lossy network, broadcast files over multicast, stripe objects across drives in a storage cluster, or pull weak radio and optical frames out of noise, pieces go missing or get corrupted. Waiting for a retransmission adds round-trip delay — and for live video, multicast, weak-signal links, or a dead disk, waiting is either too slow or impossible. FEC weaves lightweight mathematical parity into your data up front so the receiver can rebuild what was lost on the spot.

A surprising amount of modern error correction is tangled up in patents (from fountain and Turbo codes to wireless LDPC/Polar decoders). Every library on **purrfec.com** is built strictly from open, unencumbered mathematics and released under a permissive **BSD-3-Clause** license — and all newly originated methods, algorithms, and wire formats described in our technical whitepapers are dedicated to the **public domain as open defensive prior art**, so anyone can ship them freely in commercial or open-source software.

## Six Core PurrFEC Libraries

Instead of cramming unrelated math into one bloated library, each project focuses on one problem domain (all single- and multi-core throughput figures below are measured on an idle AMD Ryzen Threadripper 9980X):

* **[Cheetah v3.0.0](https://github.com/catid/cheetah)** ([release](https://github.com/catid/cheetah/releases/tag/v3.0.0)) — High-speed **Reed–Solomon Error Correction** across 2 to 16,777,216 (2²⁴) shards (healing both erasures and silent bit-rot errors) via dual-regime Cauchy and Artin–Schreier Tower LCH-FFT, unpadded 1/2/4-byte shard lengths, zero-workspace in-place delta parity updates (1,854.7 GB/s 8T, up to 57.2× faster than full re-encoding), and built-in silent bit-rot scrub and self-healing (1,360.1 GB/s scrub, zero extra parity bytes). Reaches **524.6 GB/s** 8T encode and **1,199.3 GB/s** 1-loss repair on RS(10+6) (1.32×–2.97× faster than 512-bit Intel ISA-L on 1T warm encode and 6-loss decode), backed by 35 Lean 4 theorems registered on Palomar ([PALOMAR-2026-12-22-000036](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000036)).
* **[Wirehair](https://github.com/catid/wirehair)** — Patent-free rateless fountain FEC (K = 2..262,144, 7 B–64 MiB chunks) for UDP file transfer, multicast, multi-path bonding, and high-RTT links where packet loss is unpredictable. Its GF(2⁶⁴) binary matrix pencil + M4RI core drops exact-K rank misses to **~1 in 4.5 million** (vs. ~1 in 300 for byte-field RaptorQ) while sustaining **5.49 GB/s** encode and **5.19 GB/s** full decode on a single core (1,408 B, 50% loss), backed by 18 Lean 4 theorems.
* **[Serval](https://github.com/catid/serval)** — Unified causal sliding-window streaming FEC (W up to 16,384) for live video, VoIP, gaming, and UDP tunnels with zero block-buffering delay, 3-tier priority keyframe protection (**37% fewer freeze seconds** across 24 1080p60 traces), and automatic 67-byte tiny-packet framing (100–110 ns emit in 30.56 KiB workspace). Emits rolling repairs in **351 ns** (W = 128, 4.01 GB/s repair output) and **631 ns** (W = 1,024, 2.23 GB/s repair output — 4.9×–12.1× faster than Siamese), sustains **10.10 GB/s** stream goodput / **0.49 GB/s** rebuilt output (1T, 5% loss) and **48.63 GB/s** stream / **4.69 GB/s** rebuilt (8T, 10% loss; **18.73 GB/s** rebuilt at 99% loss), and scales 16T priority media to **209.3 GB/s** encode and **41.1 GB/s** SFU relay (6.23 GB/s rebuilt, 51.4 GB/s relayed wire) across 512 cold streams — backed by 31 Lean 4 theorems and **[TDCommons #14146](https://www.tdcommons.org/dpubs_series/14146)**.
* **[Lynx](https://github.com/catid/lynx)** — Low-I/O storage erasure coding across MDS regenerating stripes (6+4..20+4 and 6+6..24+6: **63%–68% less** single-drive rebuild traffic with zero extra storage overhead and **2.4×–3.0× faster** cold-DRAM and 25/100 GbE cluster rebuilds than Intel ISA-L and RS), wide 64+16 transposed-parity archives (**86% less** rebuild I/O in one contiguous read per helper), and rack-aware Maximally Recoverable LRCs down to 4 KiB+ objects (50%–75% less local I/O), with optional schedule-bound SHA-256 Verify-Then-Commit and 19 Lean 4 theorems cleanly registered on Palomar v2 ([PALOMAR-2026-12-18-000098](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-18-000098)).
* **[Ocelot](https://github.com/catid/ocelot)** — Fast algebraic set reconciliation built to break the **Set-Reconciliation Trilemma** (near-raw wire cost, rateless unknown-d, and millisecond CPU with 32 B SHA-256 keys). Now streamlined onto two focused engines along the 2D wire-vs-CPU Pareto frontier — `ocelot_sync_*` (0 RTT one-way sync down to **9.19 B/diff** for 8 B keys and **33.05 B/diff** / 1.033× raw for 32 B keys in 13.7–18.7 ms 8T inside < 16 MiB RAM) and `ocelot_stream_*` (degree-2 PAIR3 coded-cell peeling with live O(1) add/remove in **2.62–4.42 ms** 8T, retiring the legacy singleton cell mode) — guarded by 128-bit Verify-Then-Commit (< 2⁻¹²⁶ false reconciliation) and 34 Lean 4 theorems.
* **[Bobcat](https://github.com/catid/bobcat)** — Clean-room fixed-point soft-decision FEC and frame verification for weak-signal wireless, HF/VHF/satellite radio, IoT/RFID, and 2D optical codes (+0.25 to **+5.16 dB** coding gain over hard slicers, 195.8 ns branchless QRN impulse blanking, up to 586× batched optical byte-RS speedup) with strict H₀ null-noise gating (`bobcat_verify`, **0 false accepts across 150,994,944 null-noise trials**), 64 Lean 4 theorems, and **[TDCommons #14144](https://www.tdcommons.org/dpubs_series/14144)**.

## New Research Preview: Caracal (0.1.0-alpha)

{{< rawhtml >}}
<div style="display:flex;flex-wrap:wrap;align-items:flex-start;gap:16px 18px;padding:16px 18px;margin:18px 0;border:1px solid rgba(52,211,153,0.45);border-left:4px solid #10b981;background:rgba(16,185,129,0.06);">
  <img src="/posts/purrfec/caracal_logo.svg" alt="Caracal tufted-ear pixel-art logo beside an X-saddle checkerboard fiducial marker" width="64" height="64" style="width:64px;height:64px;flex:0 0 64px;margin:2px 0 0 0;padding:0;border:none;background:transparent;image-rendering:pixelated;" />
  <div style="flex:1 1 260px;min-width:0;">
    <strong><a href="https://github.com/catid/caracal">Caracal (0.1.0-alpha)</a></strong> &mdash; Soft-decision, zero-corner 3D fiducial markers in zero-allocation C99 (BSD-3-Clause). Instead of hard-thresholding four outer corners like classic AprilTag/ArUco detectors, Caracal combines exact integer <strong>Fast Walsh&ndash;Hadamard Transform (FWHT)</strong> decoding (d = 24 across rotations), <strong>Verify-Then-Commit</strong> clutter rejection (<strong>0 false accepts across 120,000 null clutter frames</strong>, 0 wrong IDs across 65,400 positive trials), and un-nested interior checkerboard <strong>X-saddle</strong> meshes (<code>CARACAL_FAR</code>, <code>CARACAL_GRID</code>, <code>CARACAL_ARRAY16</code>) that hold continuous 6-DoF pose from 15.0 m down to 0.18 m even at 82&deg; grazing tilt or with 0 / 4 outer corners visible. <em>(Early preview &mdash; APIs and print dictionaries will evolve before 1.0.)</em>
  </div>
</div>
{{< /rawhtml >}}

## Shared Design Principles

Every library in the family follows the same systems ground rules:

* **100% patent-free, BSD-3-Clause & public-domain methods:** Built strictly on open, unencumbered mathematics with prior published work credited in each repo, backed by four technical whitepapers dedicating every newly originated construction into the public domain as defensive prior art.
* **Zero external runtime dependencies:** Self-contained C99/C++20 cores, with Rust, Go, and Python bindings under `bindings/` for the six core FEC libraries.
* **Zero hot-path heap allocations:** Caller-owned 64-byte-aligned workspaces, compiled without exceptions or RTTI.
* **Portable multi-ISA SIMD + 201 Lean 4 proofs + live Palomar registrations:** Runtime dispatch from AVX-512+GFNI down to SSSE3, ARM64 NEON, WASM SIMD128, and portable scalar C++, backed by **201 machine-checked Lean 4 theorems** (zero `sorry`s) across all six FEC libraries — including two archived formalizations live on the **[Palomar Registry](https://palomar-registry.org/)**: Cheetah's `TowerLchShardEc` (35 theorems, [PALOMAR-2026-12-22-000036](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000036)) and Lynx's `TransposedParityMds` v2 (19 theorems, [PALOMAR-2026-12-18-000098](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-18-000098)).

## Whitepapers, Visual Explainers & Live Benchmarks

These libraries are under active development and the benchmark numbers keep moving quickly, so rather than duplicating giant tables here, everything up to date lives on **[purrfec.com](https://purrfec.com)** — including animated explainers, headline benchmark charts, and each repository's `README.md`, `BENCHMARKS.md`, and `math.md`.

All four technical whitepapers in the defensive prior-art portfolio are published with permanent Zenodo DOIs, live TDCommons defensive publications where applicable, and canonical PDF + LaTeX sources under each repository's `docs/papers/` directory:

* **Block Fountain, Tower-FFT & Distributed Storage (Wirehair, Cheetah, Lynx):** [Zenodo DOI 10.5281/zenodo.25497474](https://doi.org/10.5281/zenodo.25497474) · [PDF](https://github.com/catid/wirehair/blob/master/docs/papers/01_block_tower_storage_fec.pdf)
* **Causal Sliding-Window Streaming & UEP (Serval):** [TDCommons #14146](https://www.tdcommons.org/dpubs_series/14146) · [Zenodo DOI 10.5281/zenodo.25472227](https://doi.org/10.5281/zenodo.25472227) · [PDF](https://github.com/catid/serval/blob/main/docs/papers/02_streaming_uep_fec.pdf)
* **Algebraic Rateless Set Reconciliation (Ocelot):** [Zenodo DOI 10.5281/zenodo.25497765](https://doi.org/10.5281/zenodo.25497765) · [PDF](https://github.com/catid/ocelot/blob/main/docs/papers/03_algebraic_rateless_set_reconciliation.pdf)
* **Clean-Room Wireless & Optical Soft-Decision FEC (Bobcat):** [TDCommons #14144](https://www.tdcommons.org/dpubs_series/14144) · [Zenodo DOI 10.5281/zenodo.25472467](https://doi.org/10.5281/zenodo.25472467) · [PDF](https://github.com/catid/bobcat/blob/main/docs/papers/04_cleanroom_wireless_radio_fec.pdf)

Head over to **[purrfec.com](https://purrfec.com)** to compare the libraries, pick the right one for your workload, and jump into the code. If you try them out on your own hardware or workloads, I would love to hear how they perform.
