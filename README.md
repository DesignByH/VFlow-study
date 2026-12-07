# VFlow 3.0 *(Transitioning to `GFlow`)*: Cooperative Multi-Layer VRAM Management for Unmodified DirectX 12 Games

**Eliminating Reactive Kernel Eviction Cliffs Across REDengine 4 and Unreal Engine 5.1 — `234` Audited Runs (`144` v2.1 Baseline + `90` New Zero-Configuration v3.0 Runs)**

**Author:** Chris H. · **Updated:** 6 December 2026 (`v2.0.0`; original `v1.0.0` released 5 December 2026) · *Engineered and validated with **AVC (Advanced Vision Coordinator)** · Patent Pending*

[![DOI: 10.5281/zenodo.24862060](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24862060-blue)](https://doi.org/10.5281/zenodo.24862060)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)

**Companion Resources:** [One-Page Executive Study (`ONE_PAGE_STUDY.md`)](ONE_PAGE_STUDY.md) · [300-DPI Print Sheet (`VFlow3_GFlow_One_Page_Study.pdf`)](VFlow3_GFlow_One_Page_Study.pdf) · [Sister Local AI Study (`VFlow Local`)](https://github.com/DesignByH/VFlow-Local-study)

> [!NOTE]
> **Upcoming Product Rename (`VFlow` -> `GFlow`):** Going forward, the DirectX 12 gaming architecture evaluated in this repository (**VFlow / VFlow 3.0**) is transitioning to the new name **`GFlow`** to distinguish it cleanly from its sister local-AI workstation architecture, **[VFlow Local](https://github.com/DesignByH/VFlow-Local-study)** (`194` audited ComfyUI runs). All existing `v1.0.0` (`VFlow 2.1`, `144` runs) results remain preserved verbatim in Sections 1–8 alongside the new **`VFlow 3.0` (`GFlow`) `90`-run zero-configuration multi-cliff study** in [Section 9](#9-vflow-30-gflow-zero-configuration-multi-cliff-study-90-audited-runs).

---

## Abstract

Modern real-time 3D games combining high-resolution texture pools with hardware ray tracing frequently exceed the physical video memory (VRAM) budgets of mainstream 8 GB GPUs. Operating below the graphics API semantic layer, Windows' kernel video memory manager (WDDM) intervenes reactively only after physical memory saturates, evicting whole GPU resources over PCIe without distinguishing cold background texture mips from actively sampled surfaces or ray-tracing bounding-volume hierarchies (BVHs). These reactive kernel evictions routinely trigger severe frame-time cliffs, erratic 1% lows, and multi-second stutters.

We introduce **VFlow** *(transitioning to **`GFlow`** for DirectX 12 gaming)*, a user-space, game-agnostic multi-layer VRAM management system that integrates transparently into **unmodified DirectX 12 binaries**—requiring zero game source code, zero engine patches, zero game-specific pass names, and zero visual quality loss. Rather than replacing or competing with OS kernel memory arbitration, VFlow operates as a cooperative architectural layer above WDDM: splitting eligible textures at sub-resource (mip) granularity across fast local VRAM and system memory, preserving verified hot assets via read-only content-derived cross-launch caching, and proactively bounding fast-VRAM texture consumption prior to saturation so Windows WDDM never displaces critical non-texture ray-tracing structures.

Across **`234` audited, randomized, position-balanced runs** (`144` pre-registered `VFlow 2.1` runs across **REDengine 4** [*Cyberpunk 2077*] and **Unreal Engine 5.1** [*EzBench*] plus **`90` new `VFlow 3.0` (`GFlow`) zero-configuration multi-cliff & warm-seed runs** in *Cyberpunk 2077*, alongside a **`92`-run `i9-13900K` CPU parity audit**, exact permutation tests with Holm-Bonferroni family-wise control, and zero excluded outliers), the architecture establishes both its acceleration envelope and its physical operating boundaries:
- **`VFlow 2.1` Baseline (`144` runs, Sections 4–8):** Up to **+27.44% higher average FPS**, **+30.95% higher 1% low FPS**, **zero `>50 ms` severe stalls** and **35.3× fewer hitches** under 8 GB-class pressure, **zero BVH collapses**, **lossless 400% nearest-neighbor visual preservation**, and exact characterization of the UE 5.1 small-pool bypass boundary.
- **`VFlow 3.0` (`GFlow`) Zero-Configuration Upgrade (`90` new runs, Section 9):** Replaces manual per-cliff tuning with continuous automatic adaptation—delivering **`+24.92%` higher deep-cliff FPS** (`57.65` vs `46.15 fps`, `-22.34%` frame time, `holm_p = 0.0234` SIG), **`+19.66%` 1% low** (`holm_p = 0.0483` SIG), **`-79.09%` fewer `>50 ms` stalls**, **`0 / 12` vs `2 / 12` BVH collapses**, and **`+5.63%` faster than manually tuned warm-cache `VFlow 2.1`** with zero cliff flags (**non-inferiority PASS**). On the moderate `6.7 GiB` cliff, cold-start auto-adaptation won steady-state `57–80 s` (`-11.16%` vs `VFlow 2.1 Static`, `9/12` wins) while lagging full-run warm-up (`+17.60%` ms); adding a zero-flag read-only warm seed (`n = 6` addendum) erased **88%** of that cold-start gap to statistical parity (`+1.92%`, `3/6` wins, `p = 0.531`) while delivering **`+36.52%` 1% low**, **`-29.69%` p99**, and **`-98.5%` fewer hitches** (`482 -> 7`) vs. Windows WDDM—all with **`-0.29%` uncapped `16 GB` passive overhead**, **`0` new Direct3D 12 GPU-Based Validation errors**, **`33 / 33` monotonic curve stability**, and verified **`92`-run CPU parity**.

> **Table 1 — At-a-Glance Validation Summary (`234` Audited Runs Across `VFlow 2.1` & `VFlow 3.0 / GFlow`)**
>
> | Validation Regime & Release | Throughput vs. WDDM | Tail Pacing (`1% Low` / `p99`) | Stalls & Consistency | Rigor & Safety Integrity |
> | :--- | :---: | :---: | :---: | :--- |
> | **`VFlow 3.0` (`GFlow`) Deep Cliff** (`5.6 GiB` free, zero-flag cold, `36` runs) | **+24.92%** (`57.65` vs `46.15 fps`; `-22.34%` ms) | **+19.66%** 1% low / **-14.84%** p99 | **-79.09%** `>50 ms` stalls (`175` vs `837`); **0/12** collapses (vs `2/12`) | **Holm sig.** (`p = 0.0234` ms / `0.0483` 1% low); **beats Static v2.1 (+5.63%, NI PASS)** |
> | **`VFlow 3.0` (`GFlow`) 8 GB Cold / Warm-Seed** (`6.7 GiB` free, `36` + `18` runs) | Cold `-7.3%` full (**`-12.7%` late ms vs. WDDM**; `-11.2%` vs. Static); Warm-Seed **`+8.34%`** (`77.77` vs `71.79 fps`) | Warm-Seed: **+36.52%** 1% low / **-29.69%** p99 | Warm-Seed: **-98.5% hitches** (`7` vs `482`); **88%** of cold gap erased | Warm-Seed full-run parity vs Static (`+1.92%`, `p = 0.531`); **-8.06%** late vs Static |
> | **`VFlow 3.0` (`GFlow`) Passive, GBV & CPU Parity** (`92` audited runs) | Uncapped `16 GB`: **`-0.29%`** (`+0.026 ms`, `0` spills) | **0** new D3D12/DXGI GBV IDs (full D3D12 Debug + GBV) | **33/33 (`100%`)** monotonic stability; CPU `>= 4,006 MHz` (`0` throttling) | Invariant per-frame CPU cost (`p >= 0.188`); **0** leaks, **0.0 MiB** residual* |
> | **`VFlow 2.1` Deep VRAM Cliff (`C2`)** (*Cyberpunk 2077*, `5.31 GiB` free, `36` runs) | **+27.44%** (`50.07` vs `39.29 fps`) | **+19.11%** 1% low / **-18.20%** p99 | **4.6× fewer** `>50 ms` stalls; **0/12** collapses (vs `3/12`) | **12/12** wins; **3/4** Holm sig. (`4/4` vs Legacy `+49.56%` FPS) |
> | **`VFlow 2.1` 8 GB-Class Cliff (`C1`)** (*Cyberpunk 2077*, `6.42 GiB` free, `36` runs) | **+13.93%** (`82.23` vs `72.18 fps`) | **+30.95%** 1% low / **-28.30%** p99 | **0** stalls `>50 ms`; **35.3× fewer** hitches (`10/12` hitch-free) | **3/4** Holm sig. (`p <= 0.0205`); **3/4** sig. vs Legacy (`+49.65%` 1% low) |
> | **`VFlow 2.1` Compute Floor (`C3`)** (*Cyberpunk 2077*, `6.42 GiB`, `1,185 MHz`, `36` runs) | **+4.30%** (`+0.01 ms` Δp50, NS) | **+16.92%** 1% low / **-15.59%** p99 | **0** stalls `>50 ms` (vs `44`); **20.1× fewer** hitches; **2.1× tighter** SD | `10/12` tail wins (exact `p <= 0.0215`; Holm `0.0508 / 0.0645` NS) |
> | **`VFlow 2.1` UE 5.1 Boundary (`C4`)** (*EzBench*, `4.56 GiB` free, `1,185 MHz`, `36` runs) | **-3.35%** (`32.64` vs `33.77 fps`, Holm NS) | **-5.74%** 1% low / **+1.16%** p99 | **1.55× tighter** SD (`1.44` vs `2.22 fps`); avoids Legacy `-10.19%` drop | `99.8%–100.0%` Hardware Independent Flip; **0** faults, **0** leaks |
> | **Visual, API & Unpressured Hygiene (`v2.1` & `v3.0`)** | `99.67%` native (`15.22 GiB` free, split ablation) | **400% NEAREST** static parity (`PSNR 39.1–41.3 dB`, `SSIM 0.988–0.999`) | **0** corrupted static blocks; **0** new D3D12/DXGI GBV IDs | `0` memory leaks, `0` runtime disk flushes, `0.0 MiB` un-reverted across all runs* |
>
> *\*`2 / 72` deep-cliff `VFlow 3.0` runs (`1` Static, `1` Auto) exited mid-restoration right at benchmark shutdown with active restoration verified back to `0.0 MiB` residual un-reverted memory, `0` leaks, and `0` timeouts (see Section 9.4).*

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

## 9. `VFlow 3.0` *(Transitioning to `GFlow`)*: Zero-Configuration Multi-Cliff Study (`90` Audited Runs)

While `VFlow 2.1` (Sections 4–8) proved cooperative sub-resource VRAM management across `144` runs using workload-selected static profiles, **`VFlow 3.0` *(transitioning to `GFlow`)*** introduces **continuous automatic pressure-curve adaptation** — eliminating manual VRAM sliders and per-cliff flags across a single sealed binary (`0` binary rebuilds across all `90` runs + safety gates).

### 9.1 Pre-Campaign Safety, Full GBV & Uncapped `16 GB` Passive Bypass

Before running confirmatory multi-cliff blocks, the sealed `VFlow 3.0` binary cleared every safety, API validation, and unpressured overhead gate on the `RTX 5080 (16 GB)` + `i9-13900K` Windows 11 testbed:

- **Direct3D 12 Debug & Full GPU-Based Validation (GBV, `5.6 GiB` free):** Logged **`0` new D3D12 or DXGI validation IDs** (`37` D3D12 + `5` DXGI, all within the clean `38 + 5` baseline), `0` memory leaks, `0.0 MiB` un-reverted memory, and `0` post-startup curve shifts.
- **Uncapped `16 GB` Passive Bypass (`0` Filler):** Against the native uncapped reference (`113.622 fps`, `8.801 ms`, `p99 11.15 ms`, `1% low 84.0 fps`, `276.8 W` active GPU power), zero-flag `VFlow 3.0 Auto` automatically settled into passive bypass at **`113.293 fps` (`8.827 ms`)** — a paired delta of **`-0.29%` / `+0.026 ms`** with **`0` spills**.
- **Monotonic Curve Stability (`H4`):** Across all `33` automatic `VFlow 3.0` runs (`3` safety/passive gates + `24` locked multi-cliff runs + `6` warm-seed addendum runs), **`33 / 33` (`100%`)** settled cleanly with `<= 2` post-startup curve transitions (zero oscillation).

### 9.2 Multi-Cliff Performance & Zero-Rebuild Warm-Seed Recovery (`90 / 90` Runs)

![VFlow 3.0 (GFlow) Zero-Configuration Multi-Cliff Performance, Warm-Seed Parity & Passive Safety](figures/vflow_fig6_v3_zero_config_multicliff.png)

*Figure 6: `VFlow 3.0` (`GFlow`) zero-configuration performance across `90` new audited Cyberpunk 2077 `1440p` RT Ultra runs (isolated desktop `Composed: Flip`, zero excluded outliers) — Deep VRAM Starvation `5.6 GiB` (`n = 12`, Panel A), Moderate `8 GB` Cliff `6.7 GiB` Cold Auto `n = 12` vs. Warm-Seed Auto `n = 6` (Panel B), and Active GPU Power Utilization & Safety Gates (Panel C).*

**Table 6 — `VFlow 3.0` (`GFlow`) Confirmatory Multi-Cliff (`72` Runs) & Warm-Seed Addendum (`18` Runs) Summary**

| Campaign (`2560×1440` RT Ultra) | Arm | Mean FPS (`%` Native) | Mean ms (`SD`) | `p99` ms | `1%` Low FPS | Late `57–80s` ms | Busy GPU Power (`%` Native) | Collapses / Stalls `>50 ms` | Cache Recall (Med) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deep Cliff (`5.6 GiB`, `n = 12`)** | Stock Windows WDDM | `46.15` (`40.62%`) | `22.670 (5.664)` | `51.64` | `18.80` | `27.576` | `139.1 W` (`50.2%`) | `2/12` · `837` stalls | — |
| | `VFlow 2.1` Static (Warm) | `54.58` (`48.04%`) | `18.481 (1.769)` | `44.09` | `22.05` | `23.955` | `152.5 W` (`55.1%`) | `0/12` · `227` stalls | `97.16%` |
| | **`VFlow 3.0` Auto (Cold)** | **`57.65`** (`50.74%`) | **`17.607 (2.263)`** | **`43.97`** | **`22.49`** | `24.438` | **`154.2 W`** (`55.7%`) | **`0/12` · `175` stalls (`-79.1%`)** | `31.58%` |
| **8 GB Cliff Cold (`6.7 GiB`, `n = 12`)** | Stock Windows WDDM | `81.10` (`71.37%`) | `12.621 (2.127)` | `26.22` | `38.67` | `12.552` | `200.7 W` (`72.5%`) | `0/12` | — |
| | **`VFlow 2.1` Static (Warm)** | **`86.23`** (`75.89%`) | **`11.725 (1.344)`** | **`20.76`** | **`44.50`** | `12.330` | **`221.1 W`** (`79.9%`) | `0/12` | `96.28%` |
| | `VFlow 3.0` Auto (Cold) | `75.20` (`66.19%`) | `13.789 (2.743)` | `27.06` | `36.21` | **`10.954`** (`#1`) | `201.9 W` (`72.9%`) | `0/12` | `43.22%` |
| **8 GB Warm-Seed (`6.7 GiB`, `n = 6`)** | Stock Windows WDDM | `71.79` (`63.18%`) | `14.147 (1.893)` | `33.32` | `29.33` | `17.020` | `175.9 W` (`63.6%`) | `0/6` · `482` hitches | — |
| | `VFlow 2.1` Static (Warm) | `78.62` (`69.20%`) | `12.751 (0.689)` | `22.78` | `41.15` | `14.229` | `204.5 W` (`73.9%`) | `0/6` · `1` hitch | `96.50%` |
| | **`VFlow 3.0` Auto + Warm Seed** | **`77.77`** (`68.45%`) | **`12.996 (1.486)`** | **`23.43`** | **`40.05`** | **`13.083`** (`#1`) | **`200.5 W`** (`72.4%`) | **`0/6` · `7` hitches (`-98.5%`)** | **`98.82%`** |

**Table 7 — Exact Paired Permutation Contrasts (`2^12 = 4,096` for `n = 12`; `2^6 = 64` for `n = 6`; BCa 95% CIs & 4-Endpoint Holm-Bonferroni)**

| Campaign | Contrast | Endpoint | Mean Diff (`%`) | BCa 95% CI | Wins | Exact `p` | Holm `p` | Verdict |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Deep Cliff (`5.6 GiB`, `n = 12`)** | `v3.0 Auto` vs. WDDM | Mean Frame Time† | **`-5.063 ms (-22.34%)`** | `[-8.306, -2.471]` | `10/12` | `0.00586` | **`0.02344`** | **Holm Sig. (`H1` PASS)** |
| | `v3.0 Auto` vs. WDDM | `1% Low FPS`† | **`+3.696 fps (+19.66%)`** | `[+1.432, +6.543]` | `10/12` | `0.01611` | **`0.04834`** | **Holm Sig.** |
| | `v3.0 Auto` vs. WDDM | `p99` Frame Time† | `-7.664 ms (-14.84%)` | `[-14.201, -1.419]` | `9/12` | `0.05127` | `0.10254` | CI `< 0` (Holm NS) |
| | `v3.0 Auto` vs. WDDM | Average FPS *(sec.)* | **`+11.503 fps (+24.92%)`** | `[+4.900, +17.113]` | `10/12` | `0.00732` | — | **Exact Sig.** |
| | `v3.0 Auto` vs. `v2.1 Static` | Mean Frame Time† *(NI)* | **`-0.874 ms (-4.73%)`** | `[-2.351, +0.132]` | `6/12` | `0.20996` | `0.83984` | **NI PASS (`+0.71% <= +3.0%`)** |
| **8 GB Cold (`6.7 GiB`, `n = 12`)** | `v3.0 Auto` vs. `v2.1 Static` | Mean Frame Time† *(NI)* | `+2.064 ms (+17.60%)` | `[+0.911, +3.392]` | `2/12` | `0.00781` | `0.02344` | Cold Full-Run Regressed (`NI FAIL`) |
| | `v3.0 Auto` vs. `v2.1 Static` | Late `57–80s` ms† | **`-1.376 ms (-11.16%)`** | `[-2.441, +0.805]` | **`9/12`** | `0.09961` | `0.09961` | **Steady-State Crossover Win** |
| **8 GB Warm-Seed (`6.7 GiB`, `n = 6`)** | `v3.0 Seed` vs. `v2.1 Static` | Mean Frame Time† | **`+0.245 ms (+1.92%)`** | `[-0.344, +0.894]` | `3/6` | `0.53125` | `1.00000` | **Parity (`88%` cold gap erased)*** |
| | `v3.0 Seed` vs. `v2.1 Static` | Late `57–80s` ms† | **`-1.146 ms (-8.06%)`** | `[-2.681, +0.670]` | `4/6` | `0.21875` | `0.87500` | Retains Late Steady-State Edge |
| | `v3.0 Seed` vs. WDDM | `1% Low FPS`† | **`+10.712 fps (+36.52%)`** | `[+3.714, +15.931]` | `5/6` | `0.06250` | `0.25000` | `n = 6` Floor (`5/6`, CI `> 0`) |
| | `v3.0 Seed` vs. WDDM | `p99` Frame Time† | **`-9.892 ms (-29.69%)`** | `[-14.457, -3.623]` | `5/6` | `0.06250` | `0.25000` | `n = 6` Floor (`5/6`, CI `< 0`) |

*\*On the `n = 6` warm-seed addendum, the point estimate (`+1.92%` / `+0.245 ms`) sits comfortably inside the `<= +3.0%` margin (`3/6` block wins, `p = 0.531`), while the wider `n = 6` upper 95% BCa bound (`+7.01%`) does not clear strict formal non-inferiority at `n = 6` sample size.*

### 9.3 Temporal Phase Crossover (`0–80 s`) & `92`-Run `i9-13900K` CPU Parity Audit

![Temporal Phase Crossover and 92-Run i9-13900K CPU Performance Parity Audit](figures/vflow_fig7_v3_temporal_and_cpu_parity.png)

*Figure 7: Panel A decomposes the `6.7 GiB` moderate cliff across `Early (0–25 s)`, `Mid (25–57 s)`, and `Late Steady (57–80 s)` windows, illustrating why cold auto wins steady state (`10.954 ms`, `9/12` blocks) and how a read-only warm seed eliminates the early `0–25 s` warm-up penalty (`20.43 -> 15.53 ms` vs. WDDM, `-23.98%`). Panel B verifies zero CPU throttling, balanced non-game background CPU, and statistically invariant per-frame CPU compute across all `92` runs.*

**Table 8 — `92`-Run `i9-13900K` (`24C / 32T`) CPU Performance Parity & Background Contention Audit**

| Regime (`i9-13900K`) | Arm | Active Clock Med (`Min` Run) | Active Total CPU Med (`Max`) | Active Game Cores Med | Non-Game BG CPU % Med | Per-Frame CPU `core-ms/f` Mean (`SD`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Uncapped `16 GB` (`n = 2`)** | Native Ref (`OFF`) | `4,289.5 MHz` (`4,142`) | `49.4%` (`65.8%`) | `12.43` | `9.18%` | `109.39` (`111.47` mean) |
| | `VFlow 3.0` Passive | `4,336.1 MHz` (`4,114`) | `46.2%` (`59.4%`) | `12.84` | `7.06%` | `113.34` (`113.53` mean) |
| **Deep Cliff `5.6 GiB` (`n = 12`)** | Stock WDDM | `4,909.4 MHz` (`4,444`) | `19.5%` (`51.6%`) | `4.53` | `4.73%` | `97.34 (9.81)` |
| | `VFlow 2.1` Static | `4,868.5 MHz` (`4,269`) | `22.5%` (`58.3%`) | `5.45` | `5.23%` | `99.17 (12.34)` |
| | `VFlow 3.0` Auto | `4,832.5 MHz` (`4,119`) | `23.7%` (`51.5%`) | `5.80` | `5.18%` | `99.84 (10.48)` (`p >= 0.518` NS) |
| **8 GB Cold `6.7 GiB` (`n = 12`)** | Stock WDDM | `4,537.6 MHz` (`4,026`) | `36.5%` (`66.2%`) | `9.27` | `7.44%` | `113.31 (10.41)` |
| | `VFlow 2.1` Static | `4,447.0 MHz` (`4,006`) | `39.3%` (`70.2%`) | `10.01` | `7.81%` | `115.97 (5.21)` |
| | `VFlow 3.0` Auto | `4,559.7 MHz` (`4,015`) | `34.6%` (`65.6%`) | `8.62` | `7.41%` | `114.31 (4.93)` (`p >= 0.317` NS) |
| **8 GB Warm-Seed (`n = 6`)** | Stock WDDM | `4,632.9 MHz` (`4,060`) | `32.7%` (`64.9%`) | `7.93` | `7.83%` | `109.55 (11.76)` |
| | `VFlow 2.1` Static | `4,567.9 MHz` (`4,102`) | `36.1%` (`66.8%`) | `8.89` | `7.77%` | `113.02 (3.34)` |
| | `VFlow 3.0` Warm-Seed | `4,431.4 MHz` (`4,097`) | `39.2%` (`62.4%`) | `9.22` | `9.52%` | `118.62 (4.60)` (`p >= 0.188` NS) |

1. **Zero CPU Throttling (`92 / 92` Runs):** Minimum instantaneous CPU frequency stayed **`>= 4,006 MHz`** across all `92` runs (`4,006–5,013 MHz`). Higher clock frequencies on slower arms simply reflect normal `i9-13900K` all-core turbo behavior when fewer threads are active during GPU/PCIe stalls.
2. **Zero Background Contention Bias:** Non-game background CPU % remained balanced within `<= 0.51%` across arms in both `n = 12` campaigns (`p = 0.259–0.967` across all arms; `0.283–0.967` for `v3.0 Auto` contrasts) and non-significant in the `n = 6` addendum (`p = 0.094–0.969`).
3. **Invariant Per-Frame CPU Cost:** Normalized per-frame CPU compute (`core-ms/frame`) showed zero statistically significant difference across all arms (`p = 0.188–0.854`), confirming both deep-cliff speedups and moderate-cliff cold-start warm-up reflect pure GPU/VRAM residency mechanics.

### 9.4 Transparent Disclosures & Deferred Scope (`VFlow 3.0` -> `GFlow`)

- **Internal Verification Disclosure:** Raw-disk telemetry verification (`<= 0.0005 ms` max recomputation discrepancy vs. logged frame totals) and exact statistical inference across all `90` runs were executed by internal audit scripts (not an external third party).
- **Presentation Mode (`Composed: Flip`):** All `90` *Cyberpunk 2077* `VFlow 3.0` runs executed inside an isolated desktop session under Windows Desktop Composition (`Composed: Flip`, identical across all paired arms within every block).
- **Shutdown-Truncated Restoration Edge Case (`2 / 72` Deep-Cliff Runs):** Two deep-cliff runs (`1` `VFlow 2.1` Static + `1` `VFlow 3.0` Auto; `0 / 36` in `6.7 GiB` Cold and `0 / 18` in `6.7 GiB` Warm-Seed) terminated mid-restoration right as the benchmark process shut down, with active restoration verified monotonically back to `0.0 MiB` residual un-reverted memory, `0` leaks, `0` timeouts, and `0` halts.
- **Deferred UE 5.1 Confirmation:** UE 5.1 *EzBench* automated menu input timed out inside the isolated non-interactive desktop session (`0` new D3D12 debug IDs); native interactive desktop confirmation (`Hardware: Independent Flip`) is queued as the next milestone under the **`GFlow`** brand alongside automatic persistent warm-seed caching.

---

## 10. Conclusion

Across **`234` audited DirectX 12 runs** (`144` `VFlow 2.1` + `90` `VFlow 3.0 / GFlow`), this study—engineered with **AVC (Advanced Vision Coordinator)**—demonstrates that the 8 GB VRAM cliff in modern ray-traced games is largely an artifact of semantically blind, reactive OS-level eviction rather than an immutable GPU compute ceiling. By uniting lossless sub-resource mip tiering, read-only cross-launch asset seeding, and `VFlow 3.0`'s zero-configuration automatic pressure adaptation above WDDM, **`VFlow 3.0` *(transitioning to `GFlow`)*** delivers up to **`+27.44%` (`v2.1`) / `+24.92%` (`v3.0` zero-flag) higher deep-cliff FPS**, **`+36.52%` higher 1% lows**, **`-98.5%` fewer hitches**, **`0` ray-tracing BVH collapses**, **`-0.29%` uncapped `16 GB` passive overhead**, **`0` new Direct3D 12 GPU-Based Validation errors**, and verified **`92`-run CPU parity**—while transparently documenting both the UE 5.1 small-pool boundary and the cold-start-to-warm-seed transition.

---

## 11. Citation & License

All manuscript text, tables, and figures in this repository are licensed under **[Creative Commons Attribution 4.0 International (`CC BY 4.0`)](LICENSE)**. The `VFlow` / `GFlow` runtime software is proprietary and excluded; patent and trademark rights are expressly reserved under Section 2(b)(2) of `CC BY 4.0` (*U.S. Provisional Patent Applications Pending*).

```bibtex
@techreport{h2026vflowgflow,
  author      = {H., Chris},
  title       = {{VFlow 3.0 (Transitioning to GFlow): Zero-Configuration Cooperative DirectX 12 VRAM Management (234-Run Study)}},
  institution = {VFlow Systems Research},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.24862060},
  url         = {https://github.com/DesignByH/VFlow-study}
}
```
