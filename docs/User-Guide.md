# KAI — Calcium Imaging Periodic Signal Analyzer
_User Guide_  
**Version:** 1.0 • **Last updated:** 2026-11-27

---

## 1) What this app does

KAI loads a **raw periodic calcium imaging signal** and an optional **ambient** signal. It can subtract ambient, smooth the trace, detect peaks and periods, and calculate per-period and summary metrics. You can review and edit the detected periods and export an Excel workbook, PNG figures, and a JSON file with the analysis settings.

The app runs as a **web UI** (Streamlit) and can also be used locally.

---

## 2) Inputs and sample data

- Provide the raw signal as a CSV, `.xlsx`, or `.xls` file with at least two columns. Use time in **seconds** and headers such as `time` or `t` and `signal`, `intensity`, or `i`.
- Provide the optional ambient signal in the same format. KAI interpolates it onto the raw trace's timestamps. The ambient offset control is in milliseconds.
- **Sampling**: non-uniform sampling is supported; the app resamples where needed for period overlays.
- Try the [sample raw signal](../data/samples/1/sample_raw_signal_data.csv).
- For Excel files, the apps read the first worksheet. Place the data you want to analyze on that sheet.

---

## 3) Typical workflow (TL;DR)

1. **Load data**  
   - Upload **Raw** (required) and **Ambient** (optional).  
   - If ambient is provided, KAI shows _raw – ambient_ as the working trace.

2. **Smooth / filter** (optional)  
   - Choose **Smoothing level S** (0–5).  
   - S=0 leaves the trace as-is. S=1–2 are gentle. S=3–5 progressively stronger (see §4).

3. **Detect peaks**  
   - Click **Detect peaks**. The app estimates pacing/cycle length and locates **peak maxima** and **minima**, forming **periods**.

4. **Curate periods**  
   - Click a **peak max** to **remove** its period (toggle).  
   - Click a **peak min** to **insert/remove** a boundary. (Min–max alternation is enforced so periods remain valid.)  
   - Repeat until the periods align with your expectation.

5. **Review overlay & metrics**  
   - **Overlay tab**: see all retained periods normalized/time-warped; view mean ± dispersion.  
   - The **Metrics** tab shows the mean and standard deviation across retained periods. The export includes individual period metrics.

6. **Export**  
   - Click **Export** to save an Excel workbook, PNG figures, and the session JSON file.

---

## 4) Smoothing (S levels)

Select a smoothing strength that keeps morphology intact.

| S level | Intended effect | Notes |
|---:|---|---|
| **0** | No smoothing | Pure raw (or raw–ambient) trace |
| **1** | Gentle | Keep morphology; preferred default |
| **2** | Moderate | Visible denoising; still preserves shape |
| **3** | Strong | Use cautiously; may round sharp upstrokes |
| **4** | Very strong | Often **too smooth** for research; verify metrics |
| **5** | Heaviest | Diagnostic use only; may oversmooth to near-sinusoid |

> If you see over-smoothed sinusoids, reduce S to 1–2. For highly noisy data, try 2 first, then test 3 while monitoring morphology and APD metrics.

---

## 5) Peak detection & period editing

- **Detect peaks** uses pacing-aware heuristics and robust thresholds to find **peak maxima** and **minima**.  
- **Remove a period**: click its **peak max** (toggle on/off).  
- **Insert/remove a minimum**: click where the **min** should be; the app maintains proper min–max alternation.  
- **Goal**: Each **period** spans **min → next min** and contains a single physiological upstroke/peak.

> After editing, revisit the **Overlay** and **Metrics** tabs to verify that retained periods are consistent and informative.

---

## 6) Overlay visualization

- All kept periods are **time-normalized** to a common scale for direct comparison.  
- The **mean** (and optionally **±SD** band) is displayed.  
- Outlier periods you remove are excluded from the overlay and from aggregated metrics.

---

## 7) Metrics (per‑period and aggregated)

KAI reports time to peak, 10–90% rise time, 90–10% decay time, upstroke and downstroke slopes and angles, and area above baseline. It reports these metrics for the unsmoothed and smoothed traces.

For APD20, APD50, and APD90, KAI measures the time between the rising and falling crossings of the same amplitude level. The levels are 80%, 50%, and 10% of the peak height above baseline, respectively. KAI interpolates each crossing between samples.

> **Note on correctness:** If APD values appear reversed (e.g., APD20 > APD90), check smoothing (S too high), period boundaries, or verify baseline estimation for that period.

---

## 8) Exported outputs

Click **Export** to generate these files.

- The **Excel workbook** contains session parameters, period durations, per-period and aggregate metrics for the unsmoothed and smoothed traces, and the resampled periods used in the overlay.
- The **PNG figures** show the signal and the period overlay.
- The **session JSON** records the detected extrema, removed periods, smoothing level, and ambient correction settings.

Use these artifacts for statistics, plotting in external tools, and reproducible pipelines.

---

## 9) Using the Streamlit web app

- Open the published web link (provided in the repository **README**).  
- **Left sidebar** guides you through: **Load → Smooth → Detect → Curate → Overlay → Metrics → Export**.  
- The **User Guide** is also available as a Markdown download in the web app.

> The app shows status messages as you progress (e.g., “Peaks detected”, “0 periods kept”); read them if something looks off.

---

## 10) Local (optional) usage

Follow the [README](../README.md#run-the-desktop-app) to run the Tkinter desktop app. To run the browser interface locally, run `uv run --locked --isolated streamlit run app_streamlit.py` from the repository root and open the local URL shown in the terminal.

---

## 11) Good practices for reliable metrics

- Prefer **S=1–2** unless the signal is extremely noisy.  
- Manually **remove** periods with motion artifacts, clipped peaks, or missed minima.  
- Ensure **ambient** truly reflects your setup; otherwise, omit it.  
- Convert timestamps to seconds before loading the trace.
- When publishing, export **Session JSON** and share it with data/figures for reproducibility.

---

## 12) Troubleshooting (FAQ)

**Q: The Metrics tab is empty.**  
A: Make sure you clicked **Detect peaks** and that at least **one period** is kept. Switch tabs once after detection to force a refresh if needed.

**Q: Everything looks over‑smoothed (near‑sinusoid).**  
A: Lower **S** to 1–2. Re‑detect peaks and re‑evaluate APD/overlay.

**Q: Period removal merged two periods or shifted boundaries.**  
A: Ensure you’re clicking the **peak max** of the period you want to toggle. If boundaries look off, insert a **minimum** at the correct location, then re‑detect if necessary.

**Q: “Wrong columns” after loading.**  
A: Rename your columns to `time` and `signal` before upload.

**Q: APD20/APD50/APD90 seem swapped.**  
A: Verify baseline and decay crossings; high smoothing or incorrect minima can invert perceived durations. Reduce S and re‑check boundaries first.

**Q: Exported Excel is missing a sheet I expect.**  
A: Re-run **Detect peaks** and ensure **Export** completes with at least one kept period.

---

## 13) Citing / Acknowledgments

If KAI supports your research, please cite your manuscript’s methods section accordingly.

---

## 14) Changelog

- **1.0 (initial release)**: End‑to‑end pipeline (load → ambient subtraction → smoothing → peak detection → period curation → overlay → metrics → export); Streamlit UI with in‑app user guide link.
