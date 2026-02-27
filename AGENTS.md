# AGENTS.md

## Cursor Cloud specific instructions

This repository contains a single Jupyter notebook (`条件选股与回测0618.ipynb`) for Chinese A-share stock screening and backtesting using the BaoStock API.

### Running the environment

- Start JupyterLab: `jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --ServerApp.token='' --ServerApp.password=''`
- The notebook requires network access to connect to the BaoStock API (`bs.login()` / `bs.logout()`).
- The notebook references hardcoded local paths (`/home/aq/下载/202106/bs/data/`) for data storage that won't exist in the cloud environment. Individual cells that use these paths will need the paths adjusted or data created in a temporary directory for full backtesting runs.

### Dependencies

All Python dependencies are installed via pip: `pandas`, `numpy`, `baostock`, `tqdm`, `matplotlib`, `jupyter`. There is no `requirements.txt` in the repo; dependencies are inferred from the notebook imports.

### Key gotchas

- `~/.local/bin` must be on `PATH` for `jupyter` commands to work after pip install.
- The notebook has no formal test suite or linter configuration. Validation is done by executing notebook cells.
- BaoStock provides free access to Chinese stock market data; no API key is required, just `bs.login()`.
