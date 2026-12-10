# os-2026-alibaba-trace

Operating Systems Final Project — **Topic 2: CPU and Memory Resource Analysis in Real Computing Systems**

---

## 1. Project Goal

We analyze per-machine CPU and memory utilization in the Alibaba Cluster Trace 2017 to study load variation during peak access, resource imbalance across machines, and how these observations relate to operating-system resource management. We distinguish machine-level OS behavior from cluster-scheduler decisions, and we do not treat high utilization as equivalent to poor user-perceived performance.

---

## 2. Dataset

- Dataset: Alibaba Cluster Trace 2017 (`cluster-trace-v2017`)
- Original source: https://github.com/alibaba/clusterdata
- Files used: `server_usage.csv` (per-machine resource utilization) and `server_event.csv` (machine list, used to cross-check the machine count)
- The data is **not included in this repository** (the files are large, and we link to the original source instead of redistributing them).

---

## 3. Data Access and Reproducibility

1. Download the trace from the original source above, following the `cluster-trace-v2017` instructions. The authors ask users to complete a short survey before the download link is provided.
2. Unpack the archive and place `server_usage.csv` (and `server_event.csv`) in a `data/` folder at the repository root. This folder is excluded by `.gitignore`.
3. Install dependencies and run:

```bash
pip install -r requirements.txt
python reproduce_all.py                   # End-to-end reproducibility test (script, notebooks & 7 PNG charts)
jupyter notebook explore_week1.ipynb       # data exploration and cluster-wide trend
jupyter notebook explore_week2.ipynb       # peak-window CPU & memory distribution
jupyter notebook explore_week3.ipynb       # imbalance analysis, band shifts & OS interpretation
# Also run week1_quality_check.py individually for data-quality checks and peak-window selection.
```

---

## 4. Task 1 — Dataset Exploration

### 4.1 Schema Summary

`server_usage.csv` has no header row. We name the columns following the official schema order:

| Column | Meaning | Unit |
|---|---|---|
| `timestamp` | Sampling time | seconds (relative to the trace) |
| `machine_id` | Machine identifier | — |
| `util_cpu` | CPU utilization | % |
| `util_mem` | Memory utilization | % |
| `util_disk` | Disk utilization | % |
| `load1` / `load5` / `load15` | Load average over 1, 5, and 15 minutes | average number of runnable tasks |

### 4.2 Data-Quality Report

| Item | Result |
|---|---|
| Number of records | 187,963 |
| Number of machines | 1,310 (`server_event` lists 1,313) |
| Time coverage | 39,600–82,500 s, about 11.9 hours |
| Sampling interval | One record every 5 minutes, 144 time points |
| Missing records | 188,640 expected (1,310 × 144); 677 fewer found (about 0.36%) |
| Missing values | 1 record has empty `util_cpu`, `util_disk`, and `load1/5/15`; all other fields are complete |
| Value ranges | `util_cpu`, `util_mem`, and `util_disk` are all within 0–100%; no out-of-range values |

Summary statistics:

| Column | Mean | Min | Max |
|---|---|---|---|
| `util_cpu` (%) | 26.5 | 0.5 | 89.7 |
| `util_mem` (%) | 48.9 | 2.3 | 95.4 |
| `util_disk` (%) | 47.1 | 27.4 | 96.8 |
| `load1` | 18.5 | 0.0 | 132.1 |

Observations and open items:

- **Pattern of missing records:** The histogram (`week1_records_per_machine.png`) shows that most machines have the full 144 records, while a group of machines has 142. This may be the same two time points missing, but we have **not yet verified** it.
- **Three machines have no usage records:** `machine_id` 149, 602, and 930 appear in `server_event` but not in `server_usage`. The reason has not been determined.
- **`load1` reaches 132:** Whether this exceeds the machines' core count depends on the number of cores per machine, which we have not yet confirmed from this dataset.

### 4.3 Sample Records

Five example records from `server_usage.csv` (taken from the output of `explore_week1.ipynb`, unsorted):

| timestamp | machine_id | util_cpu | util_mem | util_disk | load1 | load5 | load15 |
|---|---|---|---|---|---|---|---|
| 41700 | 237 | 23.38 | 30.08 | 42.20 | 15.82 | 13.86 | 12.64 |
| 39600 | 265 | 26.36 | 29.54 | 57.60 | 17.46 | 18.90 | 16.70 |
| 42600 | 770 | 49.14 | 60.10 | 41.86 | 33.20 | 31.22 | 30.52 |
| 40800 | 776 | 33.24 | 47.52 | 43.60 | 21.84 | 22.10 | 24.02 |
| 42900 | 393 | 45.72 | 58.72 | 42.00 | 34.10 | 36.24 | 36.92 |

---

## 5. Peak Access Window

**Method:** We compute the cluster-wide mean CPU utilization at each time point, then slide a 4-hour window (48 sampling points) over the series and select the window with the highest mean CPU utilization.

**Result:** The highest-CPU 4-hour window is **hours 0–4**.

| | Inside window (0–4 h) | Outside window |
|---|---|---|
| Mean CPU utilization | 34.8% | 22.4% |
| Mean memory utilization | 54.4% | 46.3% |

Across the whole trace, the gap "memory utilization − CPU utilization" has a median of 22.4 percentage points, with the middle half of values between 20.1 and 25.0 and a full range of 6.5 to 34.3. Memory utilization stays above CPU utilization throughout.

**Limitation:** CPU utilization declines steadily from the start of the trace, so the highest-CPU window necessarily falls at the beginning. Hour 0 is the start of this dataset and earlier behavior is not observed, so the "peak" here is only a relative comparison within the available window, not necessarily the cluster's all-day peak.

![Cluster-wide average utilization with selected peak window](week1_peak_window.png)

---

## 6. Figures and Tables

| File | Content | Status |
|---|---|---|
| `week1_cluster_trend.png` | Cluster-wide average CPU and memory utilization over 12 hours | Done |
| `week1_peak_window.png` | Same, with the selected 4-hour peak window highlighted | Done |
| `week1_records_per_machine.png` | Distribution of record counts per machine | Done |
| `week2_peak_resource_dist.png` | Distribution of per-machine mean CPU and memory utilization during peak hours (0–4 h) | Done |
| `week3_rq1_variability_persistence.png` | Peak CPU mean vs. std and persistence comparison (CPU vs. memory) | Done |
| `week3_rq2_cpu_mem_mismatch.png` | Peak CPU vs. memory mismatch and 5-min CPU vs. `load1` (64-core runqueue) | Done |
| `week3_rq3_band_shifts.png` | Low/medium/high CPU and memory band shifts across 0–4 h, 4–8 h, and 8–12 h | Done |

**Preliminary Week 2 observations (`explore_week2.ipynb`):** During the 0–4 h peak window across all 1,310 machines, per-machine mean CPU utilization averages 34.8% (range 0.7%–55.3%) and exhibits a bimodal distribution, with a secondary cluster around 22–27% (~188 machines) and the main cluster between 28–50% (~1,094 machines). Per-machine mean memory utilization is noticeably higher at 54.4% (range 4.4%–90.2%) and likewise splits into two clusters (around 30–40% and 45–75%). Overall, memory appears to be the more heavily occupied resource across the cluster during peak hours, and the bimodal split raises the question of whether distinct hardware tiers or workload types exist across machines.

---

## 7. Research Questions & Week 3 Findings (`explore_week3.ipynb`)

### 7.1 Resolving Week 1 Open Items
- **Missing records pattern:** Out of 335 machines with fewer than 144 records (333 with 142 records, 1 with 139, 1 with 138), **334 machines are missing the exact same two timestamps (`50100` s and `54300` s)**, indicating a synchronized telemetry collection dropout (~25.5% of machines) rather than individual crashes.
- **3 machines absent from `server_usage`:** In `server_event.csv`, machine `930` logged **12 consecutive `softerror` (`machine_fail`) events** across `t = 777–81179` s, explaining why it produced no usage samples; `149` and `602` only logged `add` at `t = 0`.
- **Core count vs. `load1`:** All 1,313 machines in `server_event.csv` have **`cap_cpu = 64` cores** (and `cap_mem` is `~0.69` for 1,300 machines, `1.0` for 12 machines, and `~0.57` for 1 machine). Only **297 out of 187,962 samples (0.16%, across 84 machines)** exceed `load1 > 64`.

### 7.2 Answers to Research Questions
1. **RQ1 — Peak variability, persistence, and inequality:**
   - During the 0–4 h peak window, per-machine CPU std. dev. averages `4.96` pp (median `4.84`, range `0.01–9.89`). Inequality across machine means is modest (**Gini = `0.1062` for CPU, `0.1054` for memory**; `P90/P10 = 1.78` and `1.92`), meaning the cluster is not dominated by a tiny extreme tail, but rather split into a bimodal structure.
   - **High CPU is bursty, whereas high memory is persistent:** While 467 machines touch `CPU >= 50%` (47 touch `>= 60%`) at least once, **only 3 machines** stay at `CPU >= 50%` for `>= 50%` of the peak window (**0 machines** stay at `>= 60%`). By contrast, **403 machines (30.8%)** stay at `Mem >= 60%` for `>= 50%` of the peak window (51 machines for 100%). Meanwhile, **17 machines** stay at `CPU <= 20%` for `>= 80%` of peak hours, confirming that persistently lightly loaded machines coexist with bursty machines.
2. **RQ2 — CPU vs. memory correlation and asymmetric mismatch:**
   - Across all 1,310 machines, peak CPU and memory means correlate strongly (**Pearson `r = 0.824`**, Spearman `rho = 0.653`), largely driven by the two-regime split (`low cluster` around ~23% CPU / ~33% Mem vs. `main cluster` around ~37% CPU / ~59% Mem). Within the main cluster (`CPU >= 27%`, `n = 1,098`), correlation drops to **`r = 0.422`**, showing substantially more independent variation.
   - **0 / 1,310 machines** have mean `CPU > Mem`. Using mismatch thresholds, **185 machines (14.1%)** exhibit high memory with low/moderate CPU (`Mem >= 55% & CPU < 35%`), and **273 machines (20.8%)** have `Mem − CPU >= 25` pp, whereas only **3 machines (0.2%)** have `CPU >= 35% & Mem < 45%`. Notably, all **12 `cap_mem = 1.0` high-memory nodes** remain lightly utilized (mean `9.3%` CPU, `29.0%` Mem).
3. **RQ3 — Utilization band shifts across windows (0–4 h → 4–8 h → 8–12 h):**
   - Justified bands: CPU **Low (`< 25%`) / Medium (`25–40%`) / High (`>= 40%`)** (separating the lower bimodal cluster and above-mean load) and Memory **Low (`< 40%`) / Medium (`40–60%`) / High (`>= 60%`)** (separating the lower memory cluster and upper-pressure tail).
   - **CPU drops sharply after peak, while memory stays sticky:** From `0–4 h` to `8–12 h`, High-CPU machines fall from **`19.9%` → `0.2%` → `0.0%`** and Low-CPU machines rise from **`15.7%` → `45.3%` → `78.5%`**. Over the same period, High-Memory falls (`33.0%` → `10.9%` → `1.3%`), but **Medium-Memory grows from `51.1%` to `71.1%`**, showing most nodes retain substantial resident memory even when CPU falls idle.

### 7.3 Operating Systems Interpretation & Limitations
- **Single-machine OS behavior vs. cluster-scheduler decisions:**
  - *OS level:* CPU is instantaneously time-multiplexed by the kernel scheduler—when runnable threads block or finish, utilization drops immediately (`78.5%` Low-CPU in `8–12 h`). Memory is stateful and resident (heap allocations, long-lived containers, and OS page cache remain occupied unless reclaimed), explaining why `71.1%` of machines remain at `40–60%` memory during off-peak hours.
  - *Cluster scheduler level:* The bimodal split (and `12` underutilized `cap_mem = 1.0` nodes) reflects heterogeneous scheduling pools/reservations and static container placement, where memory reservation/footprint often constrains co-location before CPU saturates.
- **High utilization ≠ poor user performance:** Across 187,962 samples, `util_cpu` correlates tightly with `load1` (`r = 0.926`), yet runqueue saturation (`load1 > 64` cores) occurs in only `0.16%` of samples (mean CPU `53.9%`, ranging down to `30.9%`, with mean disk utilization `44.5%` vs. `47.1%` overall). Short micro-bursts or thread wakeup storms can briefly push `load1 > 64` even at moderate 5-min CPU averages, whereas steady high CPU utilization below `load1 = 64` does not imply runqueue starvation.
- **Limitations:** (1) The trace starts at peak (`0–4 h`) and declines monotonically, so no pre-peak baseline exists; (2) 5-minute averages smooth out sub-second CPU bursts and tail latency; (3) `server_usage.csv` aggregates machine-wide usage without separating kernel page cache vs. process RSS or per-container throttling; (4) `cap_mem` is normalized (`0–1`) without physical GiB units.

---

## 8. Week 4 Deliverables & GitHub Pages Deployment

| File | Description |
|---|---|
| `index.html`, `assets/style.css` | Main English static project report (GitHub Pages entry covering Task 1–4 narrative, references, and team contributions) |
| `report_zh.html`, `assets/styles.css`, `assets/app.js` | Bilingual (EN / ZH) interactive project website with RQ2/RQ3 explorers and chart lightbox |
| `slides.html` | 11-slide interactive web presentation (arrow-key navigation, `N` for speaker notes, print-to-PDF) |
| `OS_Final_Project_Topic2_Presentation.pptx` | 16:9 PowerPoint presentation with embedded figures and slide speaker notes |
| `PRESENTATION.md` | Slide-by-slide outline, full speaker script, and anticipated Q&A |
| `PROPOSAL.md` / `PROPOSAL_zh.md` | Week 1 bilingual project proposal and analysis plan |
| `reproduce_all.py` | Automated end-to-end verification runner covering `week1_quality_check.py`, all 3 notebooks, and all 7 PNG figures |

**GitHub Pages Deployment:** After pushing to GitHub, open **Settings → Pages → Build and deployment**, choose `Deploy from a branch`, select `main` and `/ (root)` to publish `index.html` and `slides.html`.

---

## 9. Progress

- [x] Week 1: data access, Task 1 exploration, peak-window selection
- [x] Week 1: proposal and analysis plan (`PROPOSAL.md` / `PROPOSAL_zh.md`)
- [x] Week 2: preliminary CPU and memory charts and code
- [x] Week 3: imbalance analysis, OS interpretation, limitations
- [x] Week 4: website, reproducibility test, presentation

## 10. Team

| Member (Name / ID / GitHub) | Responsibilities & Key Deliverables |
|---|---|
| 楊濬嘉 (1140366 / `nubejj`) | Consolidated Week 2 bimodal findings into bilingual READMEs; led **Week 3** inter-machine imbalance analysis, RQ1–RQ3 experiments and figures (`explore_week3.ipynb`, `week3_rq1~rq3` charts), `load1 > 64` runqueue & OS vs. cluster-scheduler interpretation, and limitations; led **Week 4** bilingual interactive report (`report_zh.html`), PowerPoint & web slide decks (`.pptx`, `slides.html`, `PRESENTATION.md`), proposal docs (`PROPOSAL.md` / `PROPOSAL_zh.md`), and end-to-end reproducibility runner (`reproduce_all.py`) |
| 張澤宇 (1140309 / `zuuu-svg`) | Repository setup & `.gitignore`; **Week 1** initial exploration and 12-hour trend (`explore_week1.ipynb`, `week1_cluster_trend.png`), sliding-window peak verification, and **Week 4** main English GitHub Pages report (`index.html`, `assets/style.css`) |
| 游峻愷 (1140460 / `yu_chun_kai`) | OS scheduling and trace literature review, benchmark metric lookup, webpage data synchronization, and cross-section numerical verification (`index.html`) |
| `rgttirpaz` / `victorsty` | Additional Git commit contributors: `week1_quality_check.py`, Week 1 quality/peak charts & initial bilingual READMEs, and Week 2 peak-window bimodal distribution (`explore_week2.ipynb`, `week2_peak_resource_dist.png`) |
| 陳竑甫 (1140452/`PaulChen96`)|**Week 1** execution and verification of data quality checks (`week1_quality_check.py`) and peak-window chart simulations|
