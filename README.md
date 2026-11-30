# ENG / Yacoub Lamy

Bilingual (Arabic/English) single-administrator construction project web app.

## Features
- Single administrator login using environment secrets.
- Create and archive project records.
- Upload PDF, DOCX, XLSX, XLS, CSV and image files.
- Extract text from text-based PDF, Word and Excel files.
- Gemini-assisted cross-document review of BOQ text, quantities, units and specifications.
- Optional Google Programmable Search + Gemini price extraction for indicative material prices.
- Unit-rate build-up: materials, labor, equipment, transport and overheads.
- Profit and VAT calculations; saved estimates and CSV export.
- Arabic/English interface toggle.

## Local setup
Python 3.10+:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # On Windows, copy .env.example .env
# Edit .env, then:
streamlit run app.py
```

## Required secrets
- `ADMIN_USERNAME`, `ADMIN_PASSWORD`: single admin login.
- `GEMINI_API_KEY`: Gemini API key.
- `GOOGLE_API_KEY`, `GOOGLE_CSE_ID`: optional Google Programmable Search integration.
- `DATA_DIR`: persistent data directory. Defaults to `./data`.

Never commit `.env`, credentials, API keys, project documents or the `data/` folder.

## Deploy online with persistent storage (Render)
1. Push this repository to a private GitHub repository.
2. Create a Render Web Service from the repository.
3. Runtime: Python. Build command: `pip install -r requirements.txt`.
4. Start command: `streamlit run app.py --server.address 0.0.0.0 --server.port $PORT`.
5. Attach a persistent disk mounted at `/var/data`.
6. Add environment variables in Render: `DATA_DIR=/var/data`, `ADMIN_USERNAME`, a strong `ADMIN_PASSWORD`, `GEMINI_API_KEY`, and optional Google search keys.
7. Restrict access to the app URL; use HTTPS provided by the host.

A persistent disk is essential because SQLite and uploaded documents are stored on disk. Do not deploy on an ephemeral filesystem for real project records. Back up `/var/data` regularly.

## Important engineering limitations
- Text-based PDF, DOCX and Excel extraction is supported. Old `.doc` files should be converted to `.docx`.
- This release does not perform reliable quantity takeoff from CAD drawings, dimension recognition, reinforcement detailing or full image-based drawing interpretation. Scanned pages/images may have no extractable text.
- Gemini findings are review leads, not approved engineering judgments. Confirm every issue against original drawings, specifications and contract documents.
- Web prices are indicative and can be stale, regional, unit-mismatched or exclusive of transport/tax. Confirm with suppliers and record quotations before tender submission.
- VAT treatment depends on the transaction and applicable Egyptian tax rules. Confirm tax treatment with your accountant/tax adviser. The app applies the entered VAT percentage after profit for transparent arithmetic; this is not tax advice.
- Single-admin prototype, not a multi-user or audited enterprise system. Use private repository, strong password, host-level access restrictions and regular backups.
