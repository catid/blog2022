+++
title = "Launching purrfec.com: Five Open-Source Forward Error Correction Libraries"
date = "2026-12-17"
cover = "posts/purrfec/purrfec_banner.png"
description = "purrrrr + FEC: Five fast, patent-free SIMD error correction and set reconciliation libraries in C/C++, Rust, Go, and Python."
+++

I put together **[purrfec.com](https://purrfec.com)** as one home for five open-source coding-theory libraries I have been building: **[Cheetah](https://github.com/catid/cheetah)**, **[Wirehair](https://github.com/catid/wirehair)**, **[Serval](https://github.com/catid/serval)**, **[Lynx](https://github.com/catid/lynx)**, and **[Ocelot](https://github.com/catid/ocelot)**.

The name is a pun — **purrrrr + FEC** — because your data should always land on its feet.

If you have not worked with **Forward Error Correction (FEC)** before, the idea is straightforward. Whenever you send UDP packets across the internet, broadcast files over multicast, or stripe objects across drives in a storage cluster, pieces go missing. Waiting for a retransmission costs round-trip latency, and in live video, multicast, or a dead-drive rebuild, waiting is either too slow or impossible. FEC weaves lightweight mathematical parity into your data up front so the receiver can rebuild what was lost on the spot.

## Why Five Cats Instead of One Library?

Every real system lives in a different mathematical and hardware regime. A block Reed-Solomon code cannot eliminate buffering latency on live video; a fountain code cannot cut `4 KiB` NVMe rebuild reads on an 80-drive storage rack; and a streaming window codec is the wrong tool for synchronizing two 1-million-key mempools in a single round trip.

Instead of forcing five mismatched modes into one bloated library, each cat owns its regime cleanly. All benchmark numbers below were measured on an idle 64-core AMD Ryzen Threadripper 9980X (`AVX-512+GFNI`, zero hot-path heap allocations):

| Problem | Library | Coding Family | Verified 9980X Headline |
| :--- | :--- | :--- | :--- |
| Fixed-rate block FEC, archival stripes, or bit-rot healing | [Cheetah](https://github.com/catid/cheetah) | Exact MDS Reed-Solomon (`0x11D`) | `57.8-71.1 GB/s` 1T (`10+6`) / `1,009 GB/s` 8T repair / up to `16.7M` shards |
| UDP file transfer or multicast with unknown packet loss | [Wirehair](https://github.com/catid/wirehair) | Rateless fountain (`XOR` + `GF(2^64)` pencil) | `< 10^-6` exact-`K` failure / `1.77-5.26 GB/s` 1T cold enc / `26.8 GB/s` 8T |
| Live video, VoIP, gaming, or UDP tunnels (no block delay) | [Serval](https://github.com/catid/serval) | Causal sliding-window streaming FEC | `380-691 ns` `R4` emit / `120-160 ns` `64 B` `T32` / `221 GB/s` 64T |
| NVMe / disk clusters bottlenecked by drive rebuild traffic | [Lynx](https://github.com/catid/lynx) | Storage MSR & Maximally Recoverable LRC | `2.57x-7.37x` less `4 KiB` repair I/O / `1.69x-6.48x` faster repair vs SIMD RS |
| Syncing two large ID/hash sets with unknown diff size | [Ocelot](https://github.com/catid/ocelot) | Rateless set reconciliation (`PAIR3`) | `13.14-13.77 B/diff` / `19.1 ms` 1T (`2.34 ms` 8T) / `1 RTT` |

---

## Meet the Five Libraries

### 1. Cheetah — Exact MDS Reed-Solomon & Silent Bit-Rot Healing

**[github.com/catid/cheetah](https://github.com/catid/cheetah)** | **[math.md](https://github.com/catid/cheetah/blob/main/math.md)**

Cheetah is an exact Maximum Distance Separable (MDS) Reed-Solomon codec over standard primitive `GF(2^8)` (`0x11D`), built on Subfield-Collapsed Tower-LCH additive FFTs (`PhiLCH16` up to `65,536` shards and `PhiLCH32` up to `16.7M` shards, following Lin, Chung, and Han 2014).

Beyond fast bulk encode and erasure recovery, Cheetah adds two capabilities I have always wanted in a single RS library:

* **Incremental parity updates:** On single-shard writes, `update_parity` and delta updates recompute parity without re-reading unchanged data shards — hitting `177-236 GB/s` (1T) and `1,319-1,506 GB/s` (8T) on `10+6` stripes.
* **In-place silent bit-rot healing:** Scrubs stripes at up to `1.36 TB/s` (64T) with zero workspace and locates + heals unknown corruptions (`2e + s <= R`) over the exact same wire format with zero extra parity bytes.

On `10+6` stripes on the 9980X, Cheetah reaches `57.8-71.1 GB/s` 1T warm encode (`21.8-22.0 GB/s` 1T cold DRAM, `34.4-34.9 GB/s` 8T cold DRAM), `1,009 GB/s` 8T warm single-shard repair, and `1.88 TB/s` 64T repair across 7 ISAs with 21 Lean 4 theorems. It improves on ecosystems like Intel ISA-L (`isal_rs`), James Plank's Jerasure / GF-Complete, Klauspost `reedsolomon`, `reed-solomon-simd`, and my older Leopard-RS library. Cheetah `v1.1` (incremental parity updates and `10+6` tuning) is actively rolling out alongside the core release.

### 2. Wirehair — Patent-Free Rateless Fountain Codes (V3)

**[github.com/catid/wirehair](https://github.com/catid/wirehair)** | **[math.md](https://github.com/catid/wirehair/blob/master/math.md)**

When you transfer a file over lossy UDP or multicast to peers seeing different drop rates, picking a fixed parity ratio ahead of time either wastes bandwidth or stalls delivery. Wirehair splits any block into `K = 2..262,144` unpadded packets (`7 B` to `64 MiB` — `4.65x` larger single-block capacity than RFC 6330 RaptorQ's `56,403` limit) and emits fresh repair packets on demand across 32-bit IDs.

Wirehair V3 pairs sparse binary XOR peeling with a tiny `24/32/48`-row carry-less matrix pencil over `GF(2^64)` (`0x1B`). Nearly every row solves with pure SIMD XOR, while the compact `GF(2^64)` pencil drives the exact-`K` failure rate below `10^-6` (zero extra packets needed across all 96 tested configurations).

Every Wirehair V3 number below measures strictly **full end-to-end one-shot cold encode** (init + solve + emit) and **full end-to-end decode** (init + feed all `K` packets + solve + reconstruct output bytes) — no warm-plan or solve-only shortcuts:

* **1T full cold encode (`1,408 B` MTU, `50%` loss):** `1.77-5.26 GB/s` (`1.75x-2.35x` faster than Wirehair V2; up to `5.91 GB/s` at `10%` loss).
* **1T full end-to-end decode (`1,408 B` MTU, `50%` loss):** `1.81-4.87 GB/s` (`1.92x-2.88x` faster than Wirehair V2; up to `6.62 GB/s` on `64 KiB` blocks at `10%` loss).
* **8T full end-to-end (`64 KiB` bulk, `K = 64`, `50%` loss):** `26.75 GB/s` cold encode and `21.52 GB/s` full decode, with zero-copy output decoding at `1.004x-1.094x` live RAM overhead for `K >= 4,096`.

Wirehair V3 preserves all 53 backwards-compatible `WIREHAIR_2.0` C exports alongside 20 new `WIREHAIR_3.0` arena APIs across 7 ISAs. It builds on the fountain coding lineage of Michael Luby (LT codes), Amin Shokrollahi (Raptor10 / RaptorQ), and open-source implementations like `cberner/raptorq`, `libRaptorQ`, and OpenFEC LDPC-Staircase.

### 3. Serval — Causal Zero-Delay Sliding-Window Streaming FEC

**[github.com/catid/serval](https://github.com/catid/serval)** | **[math.md](https://github.com/catid/serval/blob/main/math.md)**

Live video, VoIP, cloud gaming, and interactive UDP tunnels cannot wait to accumulate a block before emitting parity. Serval is a pure causal sliding-window codec over the same primitive `GF(2^8)` (`0x11D`) tower: each outgoing packet immediately updates rolling state and emits parity with zero block-buffering delay and no backchannel.

Serval combines **v1** origin-translated subspace-Cauchy sliding windows (`W = 16..16,384`) with **v2** rolling DFT+moment encoders (`R4`/`R6`), the `M2-DEC` rectangular RREF decoder (handling up to `R = 16` packet reordering in `1.46-2.77 MiB` fixed workspace), and tiny-packet `64 B` burst codecs (`T32`/`T64`):

* **Sub-microsecond emit:** `R4` emits repair packets in `380 ns` (`W = 128`) to `691 ns` (`W = 1,024`) on 1T, with `1.30 us` `p99` at `W = 4,096` (`37.7x` tighter than AVX2 Siamese).
* **Throughput & bursts:** `6.97 GB/s` (1T) to `221 GB/s` (64T), `120-160 ns` emit in `29-38 KiB` RAM on `64 B` VoIP/game packets (`T32`), `31 us` p50 32-packet burst recovery, and `100%` survival across `2,048`-datagram blackouts.

Serval dispatches across 8 ISAs with 27 Lean 4 theorems and improves on WebRTC FlexFEC / ULPFEC (RFC 5109), Luigi Rizzo's `fec.c` (`UDPspeeder`, `tinyfecVPN`, KCP FEC), SRT / Pro-MPEG 2D XOR, OpenFEC / TetrYS / RFC 8681 sliding-window RLC, and my older Siamese and CauchyCaterpillar codecs.

### 4. Lynx — Storage-Native Regenerating Codes & MR-LRCs

**[github.com/catid/lynx](https://github.com/catid/lynx)** | **[math.md](https://github.com/catid/lynx/blob/main/math.md)**

In distributed storage, standard Reed-Solomon makes single-drive rebuilds expensive: losing one disk in `16+4` or `64+16` reads `16` or `64` full surviving drives. Classical regenerating codes like all-helper CLAY cut logical bytes, but their sub-packetization explodes to `1,024` or `1,048,576` pieces, fragmenting `4 KiB` NVMe reads into dozens of tiny random extents.

Lynx caps sub-packetization at `16` or `1` across four profiles behind one 47-export C11 ABI so single-disk repairs issue just `1-2` contiguous `4 KiB` extents per helper:

* **`Clay101 Shared16` (`6+4..20+4` MDS):** `2.11x-2.76x` less planned `4 KiB` repair read (`2.57x` on `10+4`, `2.69x` on `16+4`).
* **`Cyc230 Flat-T16` (`64+16` wide MDS):** **`7.37x`** less planned `4 KiB` repair I/O (`8.69` vs `64` shard-equivalents, `1` extent per helper) with exact 16-failure MDS tolerance backed by 19 Lean 4 theorems.
* **`LRC300` (Sum-Rank MR-LRC) & `LRC301` (1-byte Cauchy LRC):** `2.0x-4.0x` less data-disk repair fanout (`1` extent per helper) plus optional `SHA-256` Verify-Then-Commit integrity (`0` mutated caller bytes on any rejected call).

On the 9980X, Lynx delivers `1.69x-6.48x` faster single-disk CPU repair than SIMD RS (`Intel ISA-L`, `Cheetah`, `Leopard2`), `48.4x-58.2x` faster repair than scalar reference CLAY/LESS, `113.1 GB/s` warm `LRC300 (12,2,2)` encode, and on `10+6` stripes `LRC301 (10,2,4)` beats 512-bit Intel ISA-L on `32/32` warm and cold cells (`1.43x-4.42x`, up to `351 GB/s` local repair). Honest tradeoff: on bulk cold-DRAM encode, standard SIMD RS (`alpha = 1`) still leads because it avoids sub-packet coupling work; Lynx wins when rebuild I/O dominates.

Lynx builds on Dimakis et al. (2010), Ye & Barg (2017), Vajha et al. (FAST '18, Ceph CLAY), Huang et al. (ATC '12, Azure LRC), Blaum et al. (2013), Tamo & Barg (2014), and Martinez-Penas & Kschischang (2019). Wider `r = 6` geometry support is actively evolving alongside the four shipping profiles.

### 5. Ocelot — Zero-Allocation SIMD Rateless Set Reconciliation

**[github.com/catid/ocelot](https://github.com/catid/ocelot)** | **[math.md](https://github.com/catid/ocelot/blob/main/math.md)**

Set reconciliation shows up in P2P mempools, Nostr relay sync, CRDT replicas, and content-addressed storage: two peers hold nearly identical sets of `4 B`, `8 B`, `16 B`, or `32 B` keys and want to discover the differences without sending both sets or guessing the diff count `d` up front.

Classical Rateless IBLTs (Yang, Gilad, and Alizadeh, SIGCOMM 2024) only peel 1-item cells. Each Ocelot `PAIR3` cell also stores a cubic power sum `s_3 = XOR x^3` over `GF(2^64)` (`0x1B`), solving **2-item collisions directly** with a `512 B` Artin-Schreier GFNI solver (`8` `VGF2P8AFFINEQB` instructions per `8` solves). To defeat XOR-cancellation attacks where forged item groups XOR to zero, Frame 0 carries a 128-bit wrapping modular accumulator over `Z / 2^128 Z` inside a 6-step zero-mutation Verify-Then-Commit barrier.

On `N = 1,000,000` uniform keys with `d = 1,000` unknown differences on the 9980X (`PAIR3_21B`, opt-in `AES-128-MMO`):

* **Bandwidth & speed:** `13.77 B/diff` (`13.14 B/diff` in `PAIR3_20B`) in **1 RTT** on `8 B` keys and `45.96 B/diff` on `32 B` SHA-256 keys, finishing in `19.1 ms` sender build + `2.6 ms` decode at 1T (`2.34 ms` build / `4.92 ms` 3-stage subtotal at 8T) — **`150x-190x` faster and `2.43x` smaller than streaming Go/Rust/C++ RIBLTs**, scaling `18.4x` (`8 B`) and `31.5x` (`32 B`) from scalar across 6 x86-64 ISAs.
* **Continuation & portability:** Streams continuation cells over the same session when `d` exceeds the initial prefix (`18.51 B/diff` on `SINGLETON+S3` mempool churn), ships 9 isolated per-ISA TUs (including baseline `ARMv8.0-A NEON`, `ARM64 PMULL+AES`, and decoupled `WASM SIMD128`), and is backed by 28 audited Lean 4 theorems.

Honest tradeoffs: for tiny `4 B` sets with small `d` (like Bitcoin Erlay at `N = 210, d = 16`), `bitcoin-core/minisketch` and `djwj233/XYZ-Sketch` send fewer wire bytes; for deeply clustered range holes over timestamp-ordered keys at 2-3 RTTs, `hoytech/negentropy` uses less wire (`35.05` vs `45.96 B/diff`, while Ocelot finishes `3.3x-5.7x` faster in `1 RTT`). Ocelot builds on Goodrich & Mitzenmacher (2011), Eppstein et al. (SIGCOMM '11), Minsky-Trachtenberg-Zippel (2003), Dodis-Reyzin-Smith (PinSketch), Naumenko-Maxwell-Wuille et al. (Erlay / `minisketch`), Aljoscha Meyer (`negentropy`), and Yang-Gilad-Alizadeh (`riblt`). `OCELOT_1.0` is live in public preview while next-generation `<= 8 B/diff` and sub-millisecond decode work continues.

---

## Shared Engineering Principles

Across all five libraries, I kept the same systems invariants:

* **Zero hot-path allocations:** Caller-owned 64-byte-aligned arenas and fixed workspaces, compiled with `-fno-exceptions -fno-rtti` and zero hidden heap allocations.
* **C99/C11 + C++20 cores with Rust, Go, and Python bindings:** Zero external runtime dependencies, with self-contained `bindings/{rust,go,python}/` packages in every repo.
* **Runtime multi-ISA SIMD dispatch:** Isolated per-ISA translation units from `AVX-512+GFNI` down to `SSSE3`, baseline `ARMv8.0-A NEON`, `WASM SIMD128` (Ocelot), and portable `Scalar` — audited for ISA isolation and bit-identical wire outputs across architectures.
* **95 machine-checked Lean 4 theorems:** Finite-field reductions, MDS nonsingularity, repair-bandwidth formulas, skip-sampler monotonicity, and Verify-Then-Commit soundness checked in Lean 4 with zero `sorry`s across Cheetah (`21`), Serval (`27`), Lynx (`19`), and Ocelot (`28`).
* **Patent-free and BSD-3-Clause:** Every line of C/C++ and every binding is permissive BSD-3-Clause.

Head over to **[purrfec.com](https://purrfec.com)** to explore all five libraries, or dive into any repo's `README.md` and `math.md` for copy-paste quick starts and full mathematical proofs. If you test them on your own workloads or hardware, open an issue on GitHub — I would love to hear how they perform.
