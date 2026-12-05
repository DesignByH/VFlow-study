# VFlow: Cooperative Multi-Layer VRAM Management for Unmodified DirectX 12 Games

**Eliminating Reactive Kernel Eviction Cliffs Across REDengine 4 and Unreal Engine 5.1 with Lossless Visual Parity**

**Author:** Chris H. · **Released:** 5 December 2026 · *Engineered and validated with **AVC (Advanced Vision Coordinator) Factory** · Patent Pending*

[![DOI: 10.5281/zenodo.24862060](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24862060-blue)](https://doi.org/10.5281/zenodo.24862060)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)

---

## Abstract

Modern real-time 3D games combining high-resolution texture pools with hardware ray tracing frequently exceed the physical video memory (VRAM) budgets of mainstream 8 GB GPUs. Operating below the graphics API semantic layer, Windows' kernel video memory manager (WDDM) intervenes reactively only after physical memory saturates, evicting whole GPU resources over PCIe without distinguishing cold background texture mips from actively sampled surfaces or ray-tracing bounding-volume hierarchies (BVHs). These reactive kernel evictions routinely trigger severe frame-time cliffs, erratic 1% lows, and multi-second stutters.

We introduce **VFlow**, a user-space, game-agnostic multi-layer VRAM management system that integrates transparently into **unmodified DirectX 12 binaries**—requiring zero game source code, zero engine patches, zero game-specific pass names, and zero visual quality loss. Rather than replacing or competing with OS kernel memory arbitration, VFlow operates as a cooperative architectural layer above WDDM: splitting eligible textures at sub-resource (mip) granularity across fast local VRAM and system memory, preserving verified hot assets via read-only content-derived cross-launch caching, and proactively bounding fast-VRAM texture consumption prior to saturation so Windows WDDM never displaces critical non-texture ray-tracing structures.

Across **144 pre-registered, randomized, position-balanced runs** (`n = 12` paired blocks per regime across four campaigns; exact `2^12` sign-flip permutation tests with Holm-Bonferroni family-wise control and zero excluded outliers) spanning **REDengine 4** (*Cyberpunk 2077*) and **Unreal Engine 5.1** (*EzBench*), VFlow establishes both its acceleration envelope and its exact physical operating boundary: delivering up to **+27.4% higher average throughput**, **+31.0% higher 1% low FPS**, **zero `>50 ms` severe stalls** and **35.3× fewer hitches** under 8 GB-class pressure, **zero ray-tracing BVH collapses**, **lossless visual preservation**, and **zero memory leaks**, while revealing the compact-pool boundary where fixed tracking overhead outweighs VRAM savings.

> **Table 1 — At-a-Glance Validation Summary (`144` Confirmatory Runs + Visual, API & Unpressured Checks)**
>
> | Validation Regime | Throughput vs. WDDM | Tail Pacing (`1% Low` / `p99`) | Stalls & Consistency | Rigor & Safety Integrity |
> | :--- | :---: | :---: | :---: | :--- |
> | **Deep VRAM Cliff (`C2`)** (*Cyberpunk 2077*, `5.31 GiB` free, stock clocks) | **+27.44%** (`50.07` vs `39.29 fps`) | **+19.11%** 1% low / **-18.20%** p99 | **4.6× fewer** `>50 ms` stalls; **0/12** collapses (vs `3/12`) | **12/12** wins; **3/4** Holm sig. (`4/4` vs Legacy `+49.56%` FPS) |
> | **8 GB-Class Cliff (`C1`)** (*Cyberpunk 2077*, `6.42 GiB` free, stock clocks) | **+13.93%** (`82.23` vs `72.18 fps`) | **+30.95%** 1% low / **-28.30%** p99 | **0** stalls `>50 ms`; **35.3× fewer** hitches (`10/12` hitch-free) | **3/4** Holm sig. (`p <= 0.0205`); **3/4** sig. vs Legacy (`+49.65%` 1% low) |
> | **Compute Floor (`C3`)** (*Cyberpunk 2077*, `6.42 GiB` free, `1,185 MHz` core) | **+4.30%** (`+0.01 ms` Δp50, NS) | **+16.92%** 1% low / **-15.59%** p99 | **0** stalls `>50 ms` (vs `44`); **20.1× fewer** hitches; **2.1× tighter** SD | `10/12` tail wins (exact `p <= 0.0215`; Holm `0.0508 / 0.0645` NS); **3/4** sig. vs Legacy |
> | **UE 5.1 Small-Pool Boundary (`C4`)** (*EzBench*, `4.56 GiB` median free, `1,185 MHz`) | **-3.35%** (`32.64` vs `33.77 fps`, Holm NS) | **-5.74%** 1% low / **+1.16%** p99 | **1.55× tighter** SD (`1.44` vs `2.22 fps`); avoids Legacy `-10.19%` drop | `99.8%–100.0%` Hardware Independent Flip; **0** faults, **0** leaks, **0.0 MiB** un-reverted |
> | **Visual, API & Unpressured Hygiene** | `99.67%` native (`15.22 GiB` free, split ablation) | **400% NEAREST** static parity (`PSNR 39.1–41.3 dB`, `SSIM 0.988–0.999`) | **0** corrupted static blocks; **0** new D3D12/DXGI GBV IDs | `0` memory leaks, `0` runtime disk flushes, `0.0 MiB` un-reverted across all `48` VFlow confirmatory runs |

---

## 1. The 8 GB VRAM Cliff Problem

Across contemporary PC gaming, a structural mismatch has emerged between GPU shader/ray-tracing throughput and local VRAM capacity. Mainstream discrete GPUs—particularly 8 GB desktop and laptop accelerators—deliver ample compute performance for `1440p` and upscaled high-detail rendering, yet routinely exhaust physical VRAM when ultra-resolution texture pools, G-buffers, and ray-tracing acceleration structures (BVHs) coexist.

Windows' kernel video memory manager (**WDDM**) provides safe, general-purpose multi-application arbitration across the operating system. Because WDDM operates below the graphics API's semantic layer, it exhibits three structural blind spots under heavy DirectX 12 workloads:

1. **Semantic Blindness:** WDDM observes opaque GPU memory allocations without distinguishing an actively sampled hero texture or a ray-tracing BVH from a cold background surface's finest mip level.
2. **Coarse-Grained Eviction:** When physical VRAM oversubscribes, WDDM demotes entire memory allocations across PCIe rather than selectively offloading only the highest-footprint finest mip level while keeping compact fallback mips resident in local memory.
3. **Reactive Post-Cliff Intervention:** WDDM acts *after* local memory saturates. When scene transitions or large non-texture allocations (such as a `~2.1–2.2 GiB` ray-tracing BVH load observed in *Cyberpunk 2077* telemetry) push residency over budget, reactive kernel eviction displaces hot acceleration structures or active render targets over PCIe—collapsing frame rates by `30–60%` and injecting sustained `>50 ms` stall cliffs.

---

## 2. Background & Related Systems Positioning

Prior approaches to GPU memory oversubscription fall into three categories, each leaving an architectural gap for already-shipped DirectX 12 titles:

- **OS / Driver Memory Virtualization (WDDM 2.x/3.x & Unified Virtual Memory):** Modern Windows WDDM exposes `MakeResident`, `Evict`, and `IDXGIAdapter3::QueryVideoMemoryInfo` budgets for cross-process fairness. However, kernel and driver pagers lack visibility into per-mip shader criticality and cannot restructure standard committed or placed game textures (`ID3D12Resource`) into sub-resource memory tiers without application cooperation.
- **Engine-Integrated Streaming (Unreal Engine Virtual Texturing, DX12 Sampler Feedback, DirectStorage):** Hardware Sampler Feedback (`ID3D12Device8`), virtual texturing, and DirectStorage eliminate wasted mip uploads when built directly into an engine's renderer, shader compiler, and asset pipeline. However, they cannot be retrofitted onto compiled, unmodified shipping games that rely on legacy committed or placed texture heaps.
- **Naive User-Space Whole-Resource Tiering (`Legacy Tiering`):** Interception layers that demote whole textures between local VRAM and host RAM avoid kernel eviction APIs, yet introduce a destructive trade-off: evicting an entire texture removes its lower mips from fast VRAM, causing severe GPU copy stalls and bandwidth penalties whenever a shader re-samples that surface.

**VFlow** bridges this gap by operating as an unobtrusive **middle cooperative layer**: transparently giving unmodified DirectX 12 executables sub-resource mip granularity, persistent cross-launch hotness recognition, and proactive headroom preservation while leaving WDDM's OS arbitration intact.

---

## 3. VFlow Architecture (High-Level)

![System Architecture: Reactive WDDM Eviction vs. VFlow Cooperative Multi-Layer Management](figures/vflow_fig0_architecture_schematic.png)

*Figure 0: Conceptual comparison between stock Windows WDDM's semantically blind post-cliff eviction (left) and VFlow's cooperative multi-layer user-space architecture (right). By separating finest mip data from compact local fallback levels and preserving pre-cliff VRAM headroom, VFlow shields ray-tracing BVHs and render targets from reactive PCIe displacement without modifying game binaries or OS kernel drivers.*

### 3.1 Four Synergistic Pillars

1. **Cooperative Zero-Evict Multi-Layer Tiering (`L1` + `L0`):**  
   VFlow intercepts standard DirectX 12 texture creation and residency flows transparently, partitioning eligible texture residency across fast local VRAM (`L1`) and host system memory (`L0`) without invoking OS eviction APIs. WDDM retains full authority over desktop composition, process isolation, and non-texture allocations.
2. **Lossless Per-Mip Sub-Resource Separation with Guaranteed Revert Safety:**  
   Rather than relocating whole textures, VFlow separates heavy finest mip levels (`L0`) from compact fallback mip tails (`L1`), preserving native block-compressed texture bitmaps unmodified (`0` re-encoding, `0` mip-bias shifts) under strict format/usage safety gates and deterministic cleanup (`0.0 MiB` residual un-reverted memory across all runs).
3. **Content-Derived Cross-Launch Hotness Caching:**  
   Analogous in user workflow to shader pre-compilation, an initial warm-up launch identifies actively critical textures via engine-agnostic, content-derived signatures. Subsequent launches load this cache **read-only (`0` runtime disk flushes)** with live verification—achieving `98.7%` cache recall in Unreal Engine 5.1 validation without per-game pass hardcoding.
4. **Pre-Cliff BVH-Headroom Cooperation:**  
   A central empirical finding of this work is that **preventing kernel memory panic is as decisive as accelerating textures**. By proactively bounding `L1` texture footprint *before* physical VRAM saturates—while keeping proven hot textures in fast local memory—VFlow preserves clean local headroom so WDDM keeps non-texture ray-tracing BVHs and render targets resident without emergency eviction.

> **Key Architectural Insight — Why Naive Whole-Texture Tiering (`Legacy`) Loses to Windows:**  
> Across all four confirmatory campaigns, `Legacy Whole-Texture Tiering` scored **-5.4% to -14.8% lower average FPS** than stock Windows WDDM (`-10.19%` 1% low in `C4`, Holm `p = 0.0488`) and suffered an incomplete resource-restoration timeout under `C3`. Without per-mip fallback tails, cross-launch hotness memory, and pre-cliff headroom shaping, whole-resource tiering repeatedly demotes active surfaces and collides with WDDM paging. VFlow's four-pillar architecture converts that net regression into up to **+49.56% higher FPS** over whole-texture tiering.

---

## 4. Experimental Methodology & Statistical Rigor

Every confirmatory campaign executed under a frozen, pre-registered protocol designed to eliminate run-order drift, thermal throttling, WDDM cold-state bias, and selective reporting:

**Table 2 — Locked Experimental Protocol & Hardware Specification**

| Protocol Parameter | Locked Specification |
| :--- | :--- |
| **Testbed Hardware & OS** | Intel Core i9-13900K (24C/32T), 32 GB DDR5-6000, NVIDIA GeForce RTX 5080 (16 GiB GDDR7, `960 GB/s`, `PCIe x16`), Windows 11 Pro (`Build 26200`), Steam Offline Mode |
| **Simulated VRAM Regimes** | Deterministic pinned GPU reservation helper verified pre/post run (36-run medians): `C2` (`5.6 GB` target = `5.31 GiB` free), `C1`/`C3` (`6.7 GB` target = `6.42 GiB` free), `C4` (`4.85 GB` target = `4.56 GiB` median free, `4.50–4.58 GiB` range) |
| **Clock & Thermal Gates** | Pre-run cool-down gate + continuous telemetry (`0` thermal throttle events across all `144` runs); `C3` & `C4` core/memory locked at `1,185.0 MHz / 15,001.0 MHz` (`0 MHz` drift) |
| **Experimental Design** | `n = 12` randomized, counterbalanced paired blocks per campaign (`36` runs/campaign, `144` total; `4` appearances per arm in positions `1`, `2`, `3`; `0` excluded statistical outliers) |
| **Arms Tested** | **`Windows WDDM`** (unmodified native game), **`Legacy Tiering`** (whole-texture baseline), **`VFlow`** (frozen binary + read-only warm cache, `0` disk flushes; workload-appropriate operating profile) |
| **Primary Endpoints (`4`-ep Holm)** | **(1) Mean Frame Time**, **(2) `p99` Frame Time**, **(3) `1% Low FPS`** (canonical slowest `floor(N/100)` frames uniformly across `C1–C4`), **(4) Late-Scene Window (`57–80 s` Mean Frame Time; spans `57.0–~64.2 s` in *Cyberpunk 2077* `C1–C3` and `57.0–80.0 s` in UE 5.1 `C4`)** |
| **Secondary Metrics** | `Average FPS`, `p50` Frame Time, `>50 ms` Severe Stalls, Relative Hitches (`frame > max(33.3 ms, 2× run median)`), Severe Collapse (`C1–C3`: `>100` stalls `>50 ms` or `<35 fps` mean) |
| **Exact Non-Parametric Inference** | Two-sided exact `2^12 = 4,096` paired sign-flip permutation test + `10,000`-resample BCa 95% CIs + Holm-Bonferroni family-wise error control (`alpha = 0.05`) across the 4 primary endpoints |
| **Independent Audit & Flip Mode** | Independent raw-telemetry recomputation verified (`<= 0.0005 ms` max mean/median discrepancy, `0.0 ms` p99 discrepancy). `C1–C3` executed in an isolated desktop (`Composed: Flip`, identical across paired arms); `C4` executed on the native interactive desktop (`99.8%–100.0%` `Hardware: Independent Flip`, `100.0%` median). |

> **Pre-Registered Integrity Guarantee:**  
> Zero statistical outliers were excluded in any campaign. One single *Cyberpunk 2077* `C2` baseline run experienced a truncated telemetry log on a non-metric system failure before campaign completion and was replaced per pre-registered hardware-fault rules (`144` clean paired runs retained). Presentation mode (`Composed: Flip` in `C1–C3` vs. `Hardware: Independent Flip` in `C4`) remained invariant across all three arms within every block.

---

## 5. Results: Three Operating Regimes in *Cyberpunk 2077* (`108 / 108` Pre-Registered Runs)

All three *Cyberpunk 2077* campaigns evaluated `2560×1440` **Ray Tracing Ultra** using the identical frozen VFlow binary with zero game-specific pass overrides.

![VFlow vs. Windows WDDM and Legacy Whole-Texture Tiering Across 108 Pre-Registered Runs](figures/vflow_fig1_three_regimes.png)

*Figure 1: Mean performance (`±1 SD` error bars) across all three Cyberpunk 2077 VRAM/compute regimes (`n = 12` paired blocks per regime, `108` runs total, `Composed: Flip`). Panel 1 displays `Average Throughput (FPS)` with exact `2^12` permutation `p`-values (`*` denotes regimes where the paired `Mean Frame Time` primary endpoint is Holm-Bonferroni significant). Panels 2 and 3 display pre-registered Holm endpoints (`1% Low FPS` and `p99 Frame Time`).*

### 5.1 Master Quantitative Summary (`n = 12` Paired Blocks per Regime)

**Table 3 — *Cyberpunk 2077* Performance & Tail Pacing Across Three Regimes (`108` Runs)**

| Regime (`2560×1440` RT Ultra) | Arm (`n = 12`) | Avg FPS (`Mean ± SD`) | Med FPS | Mean (ms) | `p50` (ms) | `p99` (ms) | 1% Low (fps) | Late `57–80s` (ms) | Stalls `>50 ms` | Hitches (`0`-Hitch Runs) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **C2 — Deep Cliff** (`5.31 GiB` free \| `2,887 MHz`) | Windows WDDM | 39.29 ± 8.60 | 41.99 | 27.67 | 24.53 | 58.15 | 17.07 | 32.42 | 1,594 | 2,192 (0/12) |
| | Legacy Tiering | 33.48 ± 4.58 | 34.10 | 30.44 | 27.52 | 57.79 | 16.78 | 31.94 | 1,621 | 1,030 (1/12) |
| | **VFlow** | **50.07 ± 5.05** | **49.28** | **20.15** | **15.91** | **47.57** | **20.33** | **25.65** | **349 (4.6×↓)** | 4,423* (0/12) |
| **C1 — 8 GB Cliff** (`6.42 GiB` free \| `2,857 MHz`) | Windows WDDM | 72.18 ± 9.84 | 73.54 | 14.10 | 11.93 | 29.72 | 33.27 | 15.61 | 12 | 282 (5/12) |
| | Legacy Tiering | 67.37 ± 11.27 | 64.63 | 15.21 | 12.88 | 34.08 | 29.11 | 13.88 | 37 | 977 (1/12) |
| | **VFlow** | **82.23 ± 6.62** | **85.15** | **12.24** | **11.42** | **21.31** | **43.57** | **12.89** | **0** | **8 (35.3×↓; 10/12)** |
| **C3 — Compute Floor** (`6.42 GiB` free \| `1,185 MHz`) | Windows WDDM | 45.51 ± 3.81 | 45.76 | 22.12 | 19.87 | 37.74 | 25.60 | 19.43 | 44 | 261 (2/12) |
| | Legacy Tiering | 42.47 ± 2.57 | 42.50 | 23.63 | 20.59 | 41.73 | 23.19 | 22.13 | 17 | 691 (1/12) |
| | **VFlow** | **47.47 ± 1.85** | **47.54** | **21.10** | **19.88** | **31.86** | **29.93** | **20.43** | **0** | **13 (20.1×↓; 10/12)** |

*\*Note on C2 relative hitch count: Relative hitches count frames exceeding `max(33.3 ms, 2× run median)`. Because VFlow reduced median frame time from `24.53 ms` (`2× = 49.05 ms`) down to `15.91 ms` (`2× = 31.8 ms`, hitting the `33.3 ms` floor), moderate `33.4–49 ms` frames on VFlow counted as relative hitches even as severe absolute stalls (`>50 ms`) plunged **4.6×** (`349` vs. `1,594`). Conversely, Windows' worst C2 collapse run (`58.92 ms` median, `2× = 117.84 ms`) logged `798` severe stalls `>50 ms` yet registered only `1` relative hitch.*

### 5.2 Exact Statistical Contrasts (`VFlow` vs. Windows WDDM & Legacy Tiering)

Every pre-registered primary endpoint (`†`) and `Average FPS` is reported individually on its own row with exact permutation `p`, BCa 95% confidence interval, and Holm-Bonferroni adjusted `p`:

**Table 4 — Exact `2^12` Permutation Contrasts, BCa 95% CIs & Holm-Bonferroni Adjusted `p`-Values (`C2`, `C1`, `C3`)**

| Campaign | Contrast | Endpoint | Paired Δ (%) | BCa 95% CI | Exact `p` | Holm `p` (4-ep) | Wins | Verdict |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **C2 (`5.31 GiB`)** | VFlow vs. WDDM | Average FPS *(sec.)* | **+10.78 (+27.44%)** | [+6.89, +21.56] | 0.00049 | — | 12/12 | Exact Sig. (All 12) |
| | | Mean Frame Time† | **-7.52 ms (-27.18%)** | [-21.52, -3.53] | 0.00049 | **0.00195** | 12/12 | **Holm Sig.** |
| | | `p99` Frame Time† | **-10.58 ms (-18.20%)** | [-29.83, -4.04] | 0.00488 | **0.01465** | 9/12 | **Holm Sig.** |
| | | 1% Low FPS† | **+3.26 (+19.11%)** | [+1.50, +7.70] | 0.00684 | **0.01465** | 9/12 | **Holm Sig.** |
| | | Late Window (`57–80s`)† | -6.78 ms (-20.90%) | [-17.25, -1.03] | 0.09326 | 0.09326 | 9/12 | NS (CI < 0) |
| | VFlow vs. Legacy | Average FPS *(sec.)* | **+16.59 (+49.56%)** | [+13.83, +19.70] | 0.00049 | — | 12/12 | Exact Sig. (All 12) |
| | | Mean Frame Time† | **-10.29 ms (-33.81%)** | [-13.29, -8.37] | 0.00049 | **0.00195** | 12/12 | **Holm Sig.** |
| | | `p99` Frame Time† | **-10.22 ms (-17.68%)** | [-15.48, -5.75] | 0.00244 | **0.00732** | 11/12 | **Holm Sig.** |
| | | 1% Low FPS† | **+3.55 (+21.14%)** | [+1.79, +5.25] | 0.00293 | **0.00732** | 10/12 | **Holm Sig.** |
| | | Late Window (`57–80s`)† | **-6.30 ms (-19.72%)** | [-10.39, -0.30] | 0.03369 | **0.03369** | 11/12 | **Holm Sig. (4/4)** |
| **C1 (`6.42 GiB`)** | VFlow vs. WDDM | Average FPS *(sec.)* | **+10.05 (+13.93%)** | [+4.58, +16.98] | 0.00830 | — | 9/12 | Exact Sig. |
| | | Mean Frame Time† | **-1.86 ms (-13.18%)** | [-3.27, -0.83] | 0.01025 | **0.02051** | 9/12 | **Holm Sig.** |
| | | `p99` Frame Time† | **-8.41 ms (-28.30%)** | [-14.15, -5.06] | 0.00098 | **0.00391** | 11/12 | **Holm Sig.** |
| | | 1% Low FPS† | **+10.30 (+30.95%)** | [+6.11, +15.57] | 0.00147 | **0.00440** | 11/12 | **Holm Sig.** |
| | | Late Window (`57–80s`)† | -2.73 ms (-17.46%) | [-6.99, -0.36] | 0.10742 | 0.10742 | 7/12 | NS |
| | VFlow vs. Legacy | Average FPS *(sec.)* | **+14.86 (+22.06%)** | [+4.20, +21.77] | 0.01172 | — | 11/12 | Exact Sig. |
| | | Mean Frame Time† | **-2.97 ms (-19.54%)** | [-4.51, -1.17] | 0.00635 | **0.01270** | 11/12 | **Holm Sig.** |
| | | `p99` Frame Time† | **-12.77 ms (-37.47%)** | [-17.78, -7.44] | 0.00195 | **0.00781** | 11/12 | **Holm Sig.** |
| | | 1% Low FPS† | **+14.46 (+49.65%)** | [+7.68, +19.21] | 0.00293 | **0.00879** | 11/12 | **Holm Sig. (3/4)** |
| | | Late Window (`57–80s`)† | -0.99 ms (-7.15%) | [-3.87, +1.45] | 0.50488 | 0.50488 | 7/12 | NS |
| **C3 (`1,185 MHz`)** | VFlow vs. WDDM | Average FPS *(sec.)* | +1.96 (+4.30%) | [-0.14, +4.59] | 0.14307 | — | 7/12 | NS (Δp50 = +0.01 ms) |
| | | Mean Frame Time† | -1.02 ms (-4.63%) | [-2.36, +0.01] | 0.13672 | 0.27344 | 7/12 | NS |
| | | 1% Low FPS† | **+4.33 (+16.92%)** | [+1.73, +7.18] | **0.01270** | 0.05078 | 10/12 | Exact Sig. (Holm NS) |
| | | `p99` Frame Time† | **-5.89 ms (-15.59%)** | [-10.65, -2.15] | **0.02148** | 0.06445 | 10/12 | Exact Sig. (Holm NS) |
| | | Late Window (`57–80s`)† | +1.00 ms (+5.15%) | [-0.48, +2.42] | 0.21924 | 0.27344 | 3/12 | NS |
| | VFlow vs. Legacy | Average FPS *(sec.)* | **+5.00 (+11.77%)** | [+3.32, +6.66] | 0.00098 | — | 11/12 | Exact Sig. |
| | | Mean Frame Time† | **-2.53 ms (-10.71%)** | [-3.41, -1.67] | 0.00098 | **0.00391** | 11/12 | **Holm Sig.** |
| | | `p99` Frame Time† | **-9.87 ms (-23.66%)** | [-12.94, -6.62] | 0.00098 | **0.00391** | 11/12 | **Holm Sig.** |
| | | 1% Low FPS† | **+6.74 (+29.07%)** | [+4.49, +8.43] | 0.00098 | **0.00391** | 11/12 | **Holm Sig. (3/4)** |
| | | Late Window (`57–80s`)† | -1.70 ms (-7.70%) | [-3.95, +0.06] | 0.14453 | 0.14453 | 6/12 | NS |

*(Legacy Tiering never outperformed Windows WDDM in any regime—failing significance in `C1–C3` at `Holm p = 0.223–1.000` NS and suffering a statistically significant `-10.19%` 1% low regression in `C4` at `Holm p = 0.0488`. In `C2`, VFlow won `3/4` Holm-adjusted endpoints vs. WDDM and `4/4` vs. Legacy; in `C1`, VFlow won `3/4` vs. both; in `C3`, VFlow's `+16.92%` 1% low and `-15.59%` p99 gains reached exact `p < 0.022` with `10/12` block wins and CIs excluding zero, sitting narrowly at `Holm p = 0.0508 / 0.0645` under 4-endpoint correction because `Late Window` had `p = 0.219` NS.)*

### 5.3 Eliminating WDDM Collapse Cliffs (Paired Blocks & Frame-Time Traces)

![Paired Block-by-Block Outcomes Across All Three Regimes](figures/vflow_fig2_paired_blocks.png)

*Figure 2: Paired block-by-block average FPS trajectories (`n = 12` randomized blocks per regime, `Composed: Flip`). Every line anchors exact dot centers for Windows WDDM and VFlow within the same block; horizontal bars mark campaign means.*

Across all `36` matched blocks:
- **C2 (`5.31 GiB` free):** Windows WDDM suffered **three severe collapse blocks** (`15.87 fps` with `798` stalls `>50 ms`, `32.00 fps` with `166` stalls `>50 ms`, and `34.80 fps` with `276` stalls `>50 ms`; `SD = 8.60 fps`), and `Legacy Tiering` suffered five `>100`-stall collapses (peaking at `403` stalls `>50 ms`; **`8/12`** blocks meeting `>100` stalls `>50 ms` or `<35 fps`). **VFlow won `12/12` blocks** with a strict floor of **`44.78 fps`** and **zero severe collapses (`0/12`; plus `0/5` in pre-campaign `5.31 GiB` verification runs where the minimum was `41.65 fps`, `66` stalls `>50 ms`)**.
- **C1 (`6.42 GiB` free):** VFlow lifted median throughput to **`85.15 fps`**, eliminated **all `>50 ms` severe stalls (`0` vs. `12`)**, and reduced relative hitches **35.3×** (`8` vs. `282`, with `10/12` runs completely hitch-free).
- **C3 (`1,185 MHz` conservative floor):** Windows WDDM logged `3` low-FPS blocks (`39.52–40.23 fps`, two incurring `21–22` severe stalls `>50 ms` and up to `105` hitches), whereas VFlow held a narrow `44.40–50.27 fps` band (**`2.06×` tighter SD**, `0` stalls `>50 ms`, `10/12` zero-hitch runs).

![Raw Per-Frame Time Trace Comparison](figures/vflow_fig3_frametime_traces.png)

*Figure 3: Unfiltered per-frame timing traces (`zero smoothing`) comparing Windows WDDM (red) and VFlow (blue) in C2's worst-case WDDM collapse block (#9 of 12, top), C2's mean-matched block (#4 of 12, middle), and C1's mean-matched block (#3 of 12, bottom). Note that the initial `~2.1–2.2 GiB` RT BVH load completed during pre-benchmark scene loading (`~13–15 s` prior to benchmark `t = 0`).*

**Figure 3** directly visualizes the mechanism behind VFlow's stability:
- In **C2's worst-case WDDM collapse block (#9)**, reactive WDDM eviction leaves the entire `0–25 s` and `50–64 s` segments stuck at **`60–120 ms` (`15.87 fps`, `p99 = 107.97 ms`, `798` stalls `>50 ms`)**, whereas VFlow inside the identical randomized block stays smoothly under **`41 ms` (`62.34 fps`, `0` stalls `>50 ms`)**.
- In **C2's mean-matched block (#4)**, after brief `0–15 s` opening streaming convergence, VFlow pulls ahead into the dense late-scene traversal (`49–64 s`) where Windows repeatedly spikes past `50 ms` (`55.77 ms` peak, `24` stalls) while VFlow maintains **`20–38 ms` pacing (`50.15` vs. `41.59 fps`)**.
- In **C1's mean-matched block (#3)**, VFlow removes the early (`0–22 s`) and late (`48–64 s`) paging swells (`20–31 ms` on WDDM down to `11–18 ms` on VFlow), lifting average throughput **`80.79` vs. `69.53 fps`**.

---

## 6. Cross-Engine Generalization & Operating Boundary (Unreal Engine 5.1)

A decisive test of any DirectX 12 memory manager is zero-hack transfer across structurally different engines. Whereas *Cyberpunk 2077* (REDengine 4) relies primarily on standalone texture allocations with a large streamable texture working set (`~1.5+ GiB`), **Unreal Engine 5.1 (*EzBench* Photogrammetry, `2560×1440`, DLSS Off)** exercises shared-heap sub-allocations, asynchronous GPU streaming reallocations, transient virtual-texture staging buffers, and a far smaller streamable texture pool (`~298 MiB` managed footprint alongside heavy non-texture geometry/RT shading).

We evaluated the **exact same compiled VFlow binary** on Unreal Engine 5.1 on the native interactive desktop (`99.8%–100.0%` `Hardware: Independent Flip`, `100.0%` median; `4.85 GB` target cap = `4.56 GiB` median free VRAM, `4.50–4.58 GiB` range):

1. **Exploratory Stock-Clock Functional & Cache-Recall Verification (`n = 1` Cold vs. Warm Pass, `2,857 MHz`):**  
   On its cold learning launch, VFlow ran at `53.79 fps` (`p50 = 18.16 ms`, `5` stalls `>50 ms`); on its subsequent read-only warm launch (`0` disk flushes), VFlow achieved **`98.7%` cache recall (`152/154` recognized textures)** and ran at **`56.40 fps`** (`p50 = 17.22 ms`, `0` hitches in the `57–80 s` late window; `12` hitches and `6` stalls `>50 ms` across the full run including startup) with `0.0 MiB` un-reverted allocations and `0` memory leaks. *(Because stock-clock UE 5.1 validation consisted of single exploratory runs rather than a randomized `n = 12` block design, confirmatory statistical inference on UE 5.1 rests strictly on Campaign C4 below.)*
2. **Confirmatory Cross-Engine Boundary Campaign (`Campaign C4`, `n = 12` Blocks / `36` Complete Runs, `1,185.0 / 15,001.0 MHz`, Native Independent Flip):**  
   All `36` runs passed pre- and post-run hardware clock locks (`0 MHz` drift), maintained `99.8%–100.0%` `Hardware: Independent Flip` (`100.0%` median), tripped `0` runtime safety faults, left `0.0 MiB` un-reverted memory, logged `0` leaks and `0` disk flushes, and matched raw-frame recomputation (`<= 0.0005 ms` max diff).

**Table 5 — Unreal Engine 5.1 (*EzBench*) Boundary Campaign (`C4`, `n = 12` Paired Blocks / `36` Runs)**

| Arm (`C4`, UE 5.1 *EzBench*, `n = 12`) | Avg FPS (`Mean ± SD`) | Med FPS | Mean (ms) | `p50` (ms) | `p99` (ms) | 1% Low (fps)* | Late `57–80s` (ms) | Stalls `>50 ms` | Hitches |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Windows WDDM** | 33.77 ± 2.22 | 33.18 | 29.72 | 29.57 | 37.87 | 14.77 | 32.70 | 98 | 90 |
| **Legacy Tiering** | 31.94 ± 1.73 | 31.74 | 31.39 | 31.40 | 39.44 | 13.27 | 34.30 | 125 | 95 |
| **VFlow** | 32.64 ± **1.44** | 32.58 | 30.70 | 30.67 | 38.31 | 13.92 | 33.79 | 107 | 90 |

*\*Note on C4 1% Low definition: Table 5 reports the canonical slowest `floor(N/100)` frames uniformly with `C1–C3` (`14.77 / 13.27 / 13.92 fps`); an alternate secondary export using `ceil(N/100)` yields `14.99 / 13.49 / 14.15 fps` (`-5.59%`, `Holm p = 0.2227`) with identical statistical conclusions.*

### 6.1 Exact Diagnosis of the `C4` Operating Boundary

Campaign `C4` intentionally stressed VFlow beyond its intended texture-cliff regime (visualized across all 144 runs in Figure 5, Section 8.1) and reveals two critical systems insights:

1. **Exact Statistical Picture:** After 4-endpoint Holm-Bonferroni correction, `VFlow` vs. `Windows WDDM` in `C4` did not cross family-wise statistical significance (`Mean Frame Time +3.27% / +0.97 ms`, `Holm p = 0.300`; `1% Low -5.74% / -0.85 fps`, `exact p = 0.0547`, `Holm p = 0.219`; `p99 +1.16%`, `Holm p = 0.558`; `Late Window +3.34%`, `Holm p = 0.300`; `Average FPS -3.35% / -1.13 fps`, `exact p = 0.108`). However, **4 of 5 BCa 95% CIs exclude zero in Windows' favor** (`Average FPS [-2.71, -0.12]`, `Mean ms [+0.06, +2.16]`, canonical `1% Low [-1.60, -0.12]`, `Late [+0.04, +2.27]`, `4/12` block wins), reflecting a modest `~3–6%` (`~0.97 ms/frame`) overhead drag in this specific regime—while VFlow still cut run-to-run variance **`1.55×`** (`SD 1.44` vs. `2.22 fps`) and avoided `Legacy Tiering`'s statistically significant **`-10.19%` 1% low drop (`Holm p = 0.0488`)**.
2. **Physical Root Cause (`~298 MiB` Streamable Pool vs. Fixed Tracking Overhead):** Downclocking the RTX 5080 core to `1,185 MHz` stretched GPU frame execution to `~29.5 ms` (`~43.3%` PresentMon CPU-bound share due to swapchain/pipeline pacing) while `EzBench` exposed only `~298 MiB` of streamable block-compressed textures (dominated instead by non-texture geometry and ray-tracing buffers). Because Windows suffered no texture-eviction cliff (`98` vs. `107` stalls `>50 ms`; `90` vs. `90` hitches), VFlow's fixed user-space pool and tracking overhead (`~0.97 ms/frame`) slightly increased dedicated VRAM (`~4,439 vs. ~4,362 MiB` in representative block telemetry) rather than rescuing an eviction cliff. **C4 therefore establishes VFlow's exact lower boundary condition: a runtime manager should bypass sub-resource tiering automatically whenever streamable texture capacity falls below a small-pool threshold.**

---

## 7. Visual Parity, API Hygiene & Safety Verification

Unlike mip-bias degradation or dynamic resolution scaling, **VFlow is architecturally lossless at the texture-bitmap level**: native compressed mip blocks are stored and transferred verbatim across memory tiers without re-encoding, downsampling, or LOD bias modification.

![Visual Integrity Under Active Per-Mip Splitting: Lossless 2560x1440 Captures and 400% Nearest-Neighbor Crops](figures/vflow_fig4_lossless_visual_parity.png)

*Figure 4: Controlled lossless `2560×1440` swapchain captures comparing a split-disabled pass-through baseline (left) against VFlow active per-mip splitting (`314–322` textures actively split across local VRAM and system RAM under unpressured headroom, right) with `400%` nearest-neighbor pixel magnification (`zero resampling`).*

- **Visual Fidelity Verification Under Active Per-Mip Splitting:** In a controlled unpressured ablation (`15.22 GiB` free VRAM) comparing split-disabled pass-through rendering (`116.23 fps`) against active per-mip splitting across `314–322` textures (`115.84 fps`, `+0.028 ms/frame`, `99.67%` native throughput), **400% nearest-neighbor crops** across three static scene regions confirm zero mip blur, zero block corruption (`0` corrupted blocks), and preserved crisp detail:
  - **ROI 1 (`"NIGHT CITY JOURNAL"` Poster Typography):** `PSNR = 41.28 dB`, `SSIM = 0.9943`, `Sharpness Ratio = 0.998×` *(aligned `(-2, 0)` px for live-launch camera phase; raw unaligned: `35.4 dB`, `SSIM = 0.965`)*.
  - **ROI 2 (`Foreground Table Surface & Specular Rim`):** `PSNR = 40.45 dB`, `SSIM = 0.9989`, `Sharpness Ratio = 1.008×` *(aligned `(-1, 0)` px; raw unaligned: `39.5 dB`, `SSIM = 0.998`)*.
  - **ROI 3 (`Bar Stool & Floor Geometry`):** `PSNR = 39.06 dB`, `SSIM = 0.9880`, `Sharpness Ratio = 0.991×` *(exact `(0, 0)` px, zero shift)*.  
  *(Because captures were acquired across two separate live moving-camera benchmark launches at `105` vs. `106` FPS, dynamic NPCs and volumetric regions exhibit `~180 ms` launch-phase and stochastic ray-tracing denoising variance—producing `28.37 dB` full-frame raw difference when unaligned—whereas static textured geometry confirms lossless block preservation.)*
- **Direct3D 12 Debug & GPU-Based Validation (GBV):** Live validation under standard D3D12 debug layers and GPU-Based Validation logged **zero new D3D12 or DXGI validation errors** independently during both live cross-launch cache remapping (`388` remaps) and live per-mip splitting (`71–322` splits).
- **Zero Leaks & Deterministic Cleanup Across `144 / 144` Runs:** Across every VFlow run in `C1`, `C2`, `C3`, and `C4`, VFlow logged **`0` memory or resource leaks**, **`0` runtime disk flushes** in read-only cache mode, **`0` driver TDRs or crashes**, and **`0.0 MiB` residual un-reverted memory**.

---

## 8. Operating Envelope, Honest Limitations & Real-World 8 GB Translation

### 8.1 Unified 4-Regime Operating Envelope

![Cross-Engine Operating Envelope & UE 5.1 Boundary Across All 144 Pre-Registered Runs](figures/vflow_fig5_operating_envelope.png)

*Figure 5: Unified 4-regime operating envelope across all `144` pre-registered runs (`n = 12` blocks per campaign; Panel A plots paired-ratio relative `%` BCa 95% CIs defined as `100 × (mean(VFlow) / mean(WDDM) − 1)`). Panel A charts `Average FPS` and canonical `1% Low FPS` gains vs. Windows WDDM from VRAM-starved acceleration (`C2`, `C1`, `C3`) to the small-pool boundary (`C4`). Panel B details `C4` (`UE 5.1 EzBench`, `99.8%–100.0%` Hardware Independent Flip).*

1. **VRAM-Starved Fast-Frame Regime (`C2`, `C1`):** When large streamable texture pools (`~1.5+ GiB`) collide with ray-tracing BVHs under `11–16 ms` frame budgets, WDDM eviction stalls dominate frame pacing—yielding **+13.9% to +27.4% FPS**, **+19.1% to +31.0% 1% lows**, and up to **35.3× fewer hitches**.
2. **Compute-Stretched High-Bandwidth Floor (`C3`):** Downclocking only the GPU core (`1,185 MHz`) while preserving the RTX 5080's `960 GB/s` GDDR7 bus stretches frame compute to `~20 ms`, masking average paging latency yet still exposing VFlow's tail rescue: **`0` stalls `>50 ms` (vs. `44`)**, **`20.1×` fewer hitches**, **`2.06×` tighter SD**, and **`+16.92%` higher 1% low FPS** (`10/12` wins).
3. **Small-Pool / Unpressured Boundary (`C4`, Unpressured Check):** When VRAM is abundant (`15.22 GiB` free), per-mip splitting imposes `+0.028 ms/frame` (`99.67%` native). When streamable texture volume shrinks to `~298 MiB` without texture starvation (`C4`), fixed user-space pool and tracking overhead (`~0.97 ms/frame`) imposes a modest `~3–6%` drag (`Holm NS`), marking the exact automatic bypass boundary.

### 8.2 Honest Limitations & Translating to Physical 8 GB GPUs

To maintain full hardware credibility, five external-validity boundaries must be noted explicitly:

1. **Presentation Mode (`Composed: Flip` vs. `Hardware: Independent Flip`):** All `108` *Cyberpunk 2077* runs (`C1–C3`) executed in an isolated desktop (`Composed: Flip`, held identical across paired arms within every block), whereas `C4` confirmed `99.8%–100.0%` `Hardware: Independent Flip` compatibility and safety. Statistically powered `n >= 12` *Cyberpunk 2077* confirmation under native `Hardware: Independent Flip` remains an essential next milestone.
2. **Simulated 8 GB Bus & `PCIe x8` Bidirectional Trade-Off:** Our testbed simulated `4.56–6.42 GiB` median free VRAM via static memory pinning on an RTX 5080 (`960 GB/s` GDDR7, `PCIe x16`, `32 GB` DDR5-6000), leaving `DXGI` physical adapter capacity at `16 GiB` and eliminating background desktop GPU contention. Real mainstream 8 GB cards (`RTX 3070 / 4060 / 4060 Ti / 5060 8 GB`) combine `2.1×–3.5×` narrower VRAM buses (`272–448 GB/s`)—which intensify local memory pressure and reduce usable headroom—with **`PCIe x8` host links** (on `4060`/`5060`-class cards). Importantly, narrower `PCIe x8` bandwidth cuts both ways: it amplifies the cost of WDDM BVH eviction *and* doubles transfer latency for VFlow's own `L0` system-memory mip reads/promotions. Direct benchmarking on physical `8 GB / PCIe x8` hardware is the logical next step.
3. **Host RAM Overhead:** Holding demoted finest mips in `L0` and tracking metadata in host memory adds roughly `~1–3 GiB` of host system-memory usage under heavy deep-cliff workloads (`C2`), which is negligible on `32 GB` desktops but warrants care on `16 GB` systems running heavy background browsers/overlays.
4. **Workload Profiles & Warm-Up Pass:** While the compiled VFlow binary remained identical across engines, `Cyberpunk 2077` (`C1–C3`) and `EzBench` (`C4`) used distinct high-level operating profiles (active headroom reservation for heavy RT/texture cliffs vs. compact footprint mode), and read-only zero-flush operation relies on a prior warm-up pass (whose cold run shows minimal uplift while learning asset hotness; new DLC or unvisited regions require either re-warming or active learning mode).
5. **Offline / Single-Player Scope:** Because VFlow operates via user-space DirectX 12 interception, it targets single-player / offline titles without kernel-level anti-cheat.

---

## 9. Conclusion

**VFlow** demonstrates that the 8 GB VRAM cliff in modern ray-traced DirectX 12 games is substantially an artifact of semantically blind, reactive OS-level eviction rather than an immutable GPU compute ceiling. By pairing lossless sub-resource mip tiering, read-only cross-launch hotness caching, and proactive pre-cliff headroom preservation above WDDM, VFlow delivers statistically verified gains of up to **+27.44% average FPS**, **+30.95% 1% lows**, **zero `>50 ms` stalls under 8 GB-class pressure**, and **zero ray-tracing BVH collapses** with zero memory leaks and verified visual integrity—while transparently characterizing both its UE 5.1 small-pool bypass boundary and the path to native `PCIe x8` 8 GB hardware validation.
