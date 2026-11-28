<div align="center">

<img src="assets/icon/src/icon_512x512_v1.0.0.svg" width="64" alt="KAI icon">

# KAI

### Calcium Imaging Periodic Signal Analyzer

</div>

# Overview

KAI analyzes periodic calcium imaging traces. Load a CSV or Excel file to subtract an optional ambient signal, smooth the trace, detect peaks, review periods, and calculate per-period and summary metrics.

The web app is available on [Streamlit](https://kai-caipulse.streamlit.app).

## Screenshots

<p>
  <img src="assets/signal_example.png" width="360" alt="KAI Signal tab">
  <img src="assets/overlay_example.png" width="360" alt="KAI Overlay tab">
</p>


## Run the desktop app

Use Python 3.12 with Tkinter and install [uv](https://docs.astral.sh/uv/getting-started/installation/). From the repository root, run these commands.

```sh
uv sync --locked --no-default-groups
uv run --locked --no-default-groups python main.py
```

## Try the sample

Load the [sample raw signal](data/samples/1/sample_raw_signal_data.csv) and select **Detect peaks**. The `t` column contains time in seconds, and `i` contains signal intensity. Review the detected periods and metrics before exporting an Excel workbook, PNG figures, and a JSON file with the analysis settings.

See the [user guide](docs/User-Guide.md) for input formats, analysis settings, and export details.

## License

[MIT](LICENSE)
