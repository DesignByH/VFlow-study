# VFlow 3.0 *(Transitioning to `GFlow`)* — One-Page DirectX 12 Study (`234` Audited Runs)

**Zero-Configuration Multi-Cliff VRAM Management for Unmodified DirectX 12 Games (`144` v2.1 Runs + `90` New v3.0 Runs)**  
*Author: Chris H. · Updated: 6 December 2026 · Engineered and validated with **AVC (Advanced Vision Coordinator)** · Patent Pending*

[![DOI: 10.5281/zenodo.24862060](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24862060-blue)](https://doi.org/10.5281/zenodo.24862060)
![Paper & Figures: CC BY 4.0](https://img.shields.io/badge/paper%20%26%20figures-CC%20BY%204.0-blue)

> [!NOTE]
> **Upcoming Brand Transition (`VFlow` -> `GFlow`):** The DirectX 12 gaming architecture studied in this repository (**VFlow / VFlow 3.0**) is transitioning to the new name **`GFlow`** going forward to distinguish it cleanly from its sister local-AI workstation architecture, **[VFlow Local](https://github.com/DesignByH/VFlow-Local-study)** (`194` audited ComfyUI runs).

---

![Windows WDDM vs. VFlow 3.0 (GFlow) — One-Page Study](figures/vflow3_one_page_study.png)

*Full-resolution 300-DPI PDF: [VFlow3_GFlow_One_Page_Study.pdf](VFlow3_GFlow_One_Page_Study.pdf) · Complete technical manuscript: [README.md](README.md) · Sister AI Study: [VFlow Local](https://github.com/DesignByH/VFlow-Local-study)*

---

## Plain-English Summary: Stock Windows WDDM vs. `VFlow 3.0` (`GFlow`)

When a modern ray-traced DirectX 12 game (*Cyberpunk 2077* `2560×1440` RT Ultra) exceeds an 8 GB-class GPU's VRAM budget, **Stock Windows WDDM** reacts only *after* memory saturates — evicting entire textures and displacing ray-tracing acceleration structures (BVHs) over PCIe, triggering `>50 ms` stall cliffs and `30–60%` FPS collapses.

**`VFlow 3.0` *(transitioning to `GFlow`)*** upgrades `VFlow 2.1`'s manually tuned static profiles into **zero-configuration automatic multi-cliff adaptation** across unmodified DirectX 12 binaries (`0` game patches, `0` manual VRAM flags, lossless texture bitmaps):

- **Deep VRAM Starvation (`5.6 GiB` free, `n = 12` = `36` runs) — `H1` CONFIRMED:** Zero-flag `VFlow 3.0 Auto` (running cold) delivered **`+24.92%` higher average FPS** (`57.65` vs `46.15 fps`, `-22.34%` frame time, `10/12` wins, **`holm_p = 0.0234` SIG**), **`+19.66%` higher 1% low FPS** (`22.49` vs `18.80 fps`, **`holm_p = 0.0483` SIG**), **`-79.09%` fewer severe stalls `>50 ms`** (`175` vs `837`), and **`0 / 12` vs. `2 / 12` BVH collapses** — while **beating warm-cache static `VFlow 2.1` (`54.58 fps`) by `+5.63%` FPS** (Non-Inferiority **PASS**, upper 95% BCa bound `+0.71% <= +3.0%`).
- **Moderate `8 GB` Cliff (`6.7 GiB` free) — Honest Cold Start + Warm-Seed Recovery (`36` + `18` runs):**
  - *Cold Start (`n = 12`):* Starting cold (`43.22%` recall) lagged warm static `VFlow 2.1` (`96.28%` recall) during `0–57 s` warm-up (`+17.60%` full-run frame time, `NI FAIL`), then **flipped to `#1` in steady state `57–80 s`** (`10.954` vs `12.330 ms` static [`-11.16%`] and `12.552 ms` Windows [`-12.72%`], `9/12` wins).
  - *Zero-Rebuild Warm-Seed Addendum (`n = 6`, `98.82%` recall, `0` disk flushes):* Pairing zero-flag `VFlow 3.0 Auto` with a read-only warm asset seed **erased `88%` of the cold-start gap** to statistical parity with static `VFlow 2.1` (`77.77` vs `78.62 fps`, `+1.92%` ms, `3/6` wins, `p = 0.531`; note that at `n = 6`, the upper 95% BCa bound `+7.01%` does not clear formal `<= +3.0%` non-inferiority) while retaining **`-8.06%` faster late-scene pacing** — and beating Stock Windows by **`+36.52%` 1% low** (`40.05` vs `29.33 fps`), **`-29.69%` p99** (`23.43` vs `33.32 ms`), and **`-98.5%` fewer hitches** (`7` vs `482`).
- **Zero-Cost Passive Safety & `92`-Run CPU Parity (`100% PASS`):**
  - **Uncapped `16 GB` Passive Bypass:** `113.622` -> `113.293 fps` (**`-0.29%` / `+0.026 ms`**, `0` spills).
  - **Full DX12 GPU-Based Validation (GBV):** **`0` new D3D12 or DXGI validation IDs** (`37 + 5` within the clean `38 + 5` baseline), `0` leaks, `0.0 MiB` un-reverted memory, and **`33 / 33` (`100%`)** monotonic post-startup curve stability.
  - **`92`-Run `i9-13900K` CPU Parity Audit:** Minimum active frequency `>= 4,006 MHz` across every run (`0` CPU throttling), balanced non-game background CPU %, and statistically invariant per-frame CPU compute (`p = 0.188–0.854`).

---

## Side-by-Side `VFlow 3.0` (`GFlow`) Summary Table (`90` New Audited Runs)

| Regime (*Cyberpunk 2077* `1440p` RT Ultra) | Stock Windows WDDM | `VFlow 2.1` Static (Warm) | `VFlow 3.0` (`GFlow`) Auto | Key Contrast & Safety |
| :--- | :---: | :---: | :---: | :--- |
| **Deep Cliff (`5.6 GiB`, `n = 12`)** | `46.15 fps` · `18.80` 1% low (`2/12` collapses) | `54.58 fps` · `22.05` 1% low (`0/12` collapses) | **`57.65 fps` · `22.49` 1% low** *(Cold, Zero-Flag)* | **`+24.92%` FPS (`-22.34%` ms, `holm=0.023`)** · **`-79.1%` >50 ms stalls** · **NI PASS vs Static** |
| **8 GB Cliff Cold (`6.7 GiB`, `n = 12`)** | `81.10 fps` · Late `12.55 ms` | **`86.23 fps`** · Late `12.33 ms` | `75.20 fps` · **Late `10.95 ms` (`#1`)** | Cold warm-up lags `0–57 s` -> **wins `57–80 s` (`-11.2%` vs Static, `9/12`)** |
| **8 GB Cliff Warm-Seed (`6.7 GiB`, `n = 6`)** | `71.79 fps` · `29.33` 1% low · `482` hitches | `78.62 fps` · `41.15` 1% low · `1` hitch | **`77.77 fps` · `40.05` 1% low · `7` hitches** | **`+36.5%` 1% low** · **`-29.7%` p99** · **`-98.5%` hitches** · **Parity vs Static (`p=0.531`)** |
| **Uncapped `16 GB` Passive Gate** | `113.622 fps` (`8.801 ms`, `276.8 W`) | — | **`113.293 fps` (`8.827 ms`)** | **`-0.29%` / `+0.026 ms`** · **`0` spills** · **`0` new GBV IDs** |

*Transparency disclosures: All `90` `VFlow 3.0` runs executed in an isolated desktop session (`Composed: Flip`, identical across paired arms); raw-disk verification and statistical inference were conducted by internal audit scripts (not an external third party); `2 / 72` deep-cliff runs (`1` Static, `1` Auto) exited mid-restoration right at benchmark shutdown (`0.0 MiB` residual, `0` leaks, `0` timeouts); UE 5.1 `VFlow 3.0` confirmation is deferred to native interactive desktop validation for `GFlow`.*

---

*Engineered and validated with **AVC (Advanced Vision Coordinator)** · Permanent Archive: [doi:10.5281/zenodo.24862060](https://doi.org/10.5281/zenodo.24862060) · Study & figures licensed `CC BY 4.0` (Patent Pending).*
