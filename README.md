# PixDrug - Pixemantic medicine-package fraud checker

Reads a photo of a medicine package, extracts the printed details, compares them with a reference catalogue,
and flags anything suspicious. Successor to the PharmaCare / PixOCR internship project.

```
photo (upload | camera | web address | sample)
  -> OCR    : Tesseract | EasyOCR | vision-language model (VLM)         ocr.py
  -> NER    : regex + fuzzy gazetteer -> DRUGNAME, COMPOSITION, DOSAGE, ... nlp.py
  -> verify : catalogue match + rules -> risk 0-100, red flags          nlp.py
  -> save   : SQLite (scans, distributors, declarations)                db.py
  -> use    : PDF summary | declaration to a distributor | dashboard    report.py, analytics.py, app.py
```

## Install and run (macOS / Linux)

```bash
brew install tesseract python@3.12          # Ubuntu: sudo apt install tesseract-ocr
/opt/homebrew/bin/python3.12 -m venv .venv  # Intel Mac: /usr/local/bin/python3.12
source .venv/bin/activate
pip install -r requirements.txt
python run.py --check                       # verifies dependencies + self-test
python scripts/seed_demo_data.py            # optional: SYNTHETIC demo data for the dashboard
python run.py                               # http://127.0.0.1:5000
python -m unittest discover -s tests -v     # 22 tests
```
Windows: install Tesseract (UB-Mannheim build) and `set TESSERACT_CMD="C:\Program Files\Tesseract-OCR\tesseract.exe"`.

## Features

- **Check package** (`/`): upload, camera, **web address** of an image (private addresses are blocked), or a sample.
- **NLP analytics**: per scan (readability, noisy words, share of key fields recognised, frequent terms); across scans
  (look-alike brand spellings, words that stand out on high-risk packs, flag frequencies, photo readability).
- **PDF summary**: `/api/scans/<id>/report.pdf`, also the "Download PDF summary" button.
- **Declaration to a distributor**: pick or add a distributor, describe where it was bought, get a PDF declaration
  (reference `PXD-00001`) and a pre-filled email draft. Status moves draft / sent / acknowledged / closed on the dashboard.
  PixDrug does **not** send email itself: you attach the PDF and send it from your mail app.
- **Dashboard** (`/dashboard`): KPIs, checks per day, red flags, products and places with most high-risk checks, NLP analytics, declarations, recent checks.
- **REST use from scripts**: `export PIXDRUG_API_KEY=secret`, then
  `curl -H "X-API-Key: secret" -F image=@box.jpg localhost:5000/api/analyze`

## Test data

- `samples/` : 10 synthetic packages (genuine, expired, wrong dose, wrong manufacturer, future date, look-alike name,
  unknown product, blurry, sideways). Regenerate with `python samples/make_samples.py`.
- `scripts/seed_demo_data.py` : ~300 invented checks and 32 declarations (fictional distributors, `.example` emails).
  Use `--reset` to replace, or `PIXDRUG_DB=/tmp/demo.db` for a separate database. Demo rows are marked `demo`.

## Marketing screenshots

```bash
pip install -r requirements-dev.txt && playwright install chromium
python scripts/capture_screenshots.py       # -> marketing/*.png (2880 px wide), uses a temporary demo database
```
The pictures show synthetic demo data. Say so wherever you publish them.

## OCR options

| Method | Setup |
|---|---|
| Tesseract (classical) | default, CPU only |
| EasyOCR (deep learning) | `pip install easyocr` (downloads PyTorch + models) |
| VLM, Claude | `export ANTHROPIC_API_KEY=...` (optional `PIXDRUG_VLM_MODEL`) |
| VLM, local / OpenAI-compatible | `export PIXDRUG_VLM_URL=http://localhost:11434/v1 PIXDRUG_VLM_MODEL=qwen2.5vl:7b` (Ollama) |

"Best available" prefers VLM, then EasyOCR, then Tesseract; a failing engine falls back to Tesseract with a warning.
The VLM prompt demands literal transcription, so a misspelled brand is not silently corrected. VLM mode sends the image to that model's server.

## Important limits

- `pixdrug/catalog.csv` is a **small demo catalogue**. Replace it with a validated, current registry before real use.
- Results are a **review signal from printed text**, not proof of counterfeiting. Declarations ask a distributor to verify; they do not accuse.
- Not included: image appearance checks (colour, shape, pill markings), model retraining from feedback, sending email, user login.
  Runs on 127.0.0.1 only. Add authentication before putting it on a network.
- Scans are stored in `data/pixdrug.db` with a small thumbnail of the photo. Delete the file to erase history.
