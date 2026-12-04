# Early Brain Tumor Detection — Dynamic Spectrum ROI Highlighting

Computational image-processing experiments for highlighting candidate tumor regions of interest (ROIs) in brain MRI scans using intensity thresholding and multi-tier RGB spectrum filtering.

---

## Repository Contents

| File | Purpose |
| :--- | :--- |
| `spectrum1.py` | **Intensity-Based Highlighting** — Converts input BGR images to grayscale luminance (`0.299R + 0.587G + 0.114B`) and masks high-intensity regions (`> 200` across luminance and RGB channels), overlaying detected regions in red (`(0, 0, 255)`). |
| `spectrum2.py` | **Priority Dynamic Spectrum Filtering** — Applies three cascading RGB threshold bands (`Option 1` strictest to `Option 3` broadest) in priority order, stopping at the first spectrum that detects candidate regions and saving `processed_<filename>`. |
| `REAEDME.txt` | Original quick-run notes (note: clear `output_folder` between runs of `spectrum1.py` and `spectrum2.py` to avoid mixing outputs). |

---

## Dependencies

- Python 3.8+
- `opencv-python`
- `numpy`
- `tqdm`

Install dependencies:

```bash
pip install opencv-python numpy tqdm
```

---

## Usage

1. Update `input_folder` and `output_folder` in `spectrum1.py` or `spectrum2.py` to point to your local MRI image directory and desired output directory.
2. Run either script:

```bash
python spectrum1.py
# or
python spectrum2.py
```

---

## Author

**Shreyansh Kumar Basotia** · KIIT University (`22053630@kiit.ac.in`)
