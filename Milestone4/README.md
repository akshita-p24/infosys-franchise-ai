# Milestone 4 — Docker, Question Feeding and Copilot Tuning

**Project:** FranchiseOps AI  
**Programme:** Infosys Springboard Internship 7.0 · Batch 4  
**Presentation:** Use the team's existing PowerPoint file. This folder contains the application and technical documentation, not a replacement presentation.

## 1. Implementation updates

The application structure and core business modules are retained. The Milestone 4 code updates focus on deployment modes, retrieval options and question-bank support:

1. **Runtime selection:** `gpu.py` supports `AI_MODE=auto|full|lite|off` and selects FULL, LITE-GPU, LITE-CPU or OFF according to available hardware and GGUF model configuration.
2. **GPU LITE:** Qwen can load in 4-bit NF4. Embeddings and reranking run on CPU to leave VRAM for the language model. NLLB translation is disabled in this mode to reduce VRAM pressure.
3. **CPU LITE:** optional `llama-cpp-python` support loads a local instruction-tuned GGUF file using `GGUF_MODEL_PATH`. Translation, embedding and reranking are disabled; BM25 remains available.
4. **OFF mode:** transformer model loaders are skipped. SQL answers, taught answers and BM25 knowledge search remain available.
5. **RAG:** an optional FAISS `IndexFlatIP` index can accelerate dense-vector search. The NumPy dense-search path remains as a fallback.
6. **Teach Copilot:** the default question counter goal is 220 and can be configured with `COPILOT_TAUGHT_GOAL`.
7. **Container diagnostics:** local/container deployment can use local persistent storage without requiring a Google Drive connection.
8. **Docker support:** includes a Dockerfile, CPU/GPU Compose files, an entrypoint, an example environment file and pinned direct requirements.

The separate CPU benchmark notebook is stored at `../notebooks/CPU_Optimization_Reference.ipynb`.

## 2. Folder contents

```text
Milestone4/
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .env.example
├── .dockerignore
├── .gitignore
├── requirements.txt
├── requirements-cpu.txt
├── taught_questions.csv
├── question_bank_topic_counts.csv
├── models/                 # add a compatible licensed GGUF model if needed
├── screenshots/            # add genuine screenshots from your own run
└── app/                    # FastAPI modules and static resources
```

## 3. System requirements and setup

### Requirements

- Docker Desktop or Docker Engine with Docker Compose v2.
- Python 3.11 is the baseline for the included pinned requirements.
- FULL mode: NVIDIA GPU with at least 12 GB VRAM and working NVIDIA container support.
- LITE-GPU mode: NVIDIA GPU with at least 4 GB VRAM.
- LITE-CPU mode: at least 16 GB RAM, a compatible `.gguf` model and the optional `llama-cpp-python` package.
- OFF mode: no model-specific hardware requirement.

### Create the environment file

From this folder, copy the example file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env`. Set a strong `ADMIN_PASSWORD`, a long random `JWT_SECRET_KEY`, and the required runtime settings. Set `DEMO_MODE=0` for a non-demo local run. The example file contains placeholders only. Never commit the real `.env` file.

## 4. Run with Docker

### Automatic mode

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Open `http://localhost:8000`, then review **Admin → System check** and **Admin → GPU & models**.

### GPU mode

Install a compatible NVIDIA driver and NVIDIA Container Toolkit, or configure Docker Desktop WSL2 GPU support. Then run:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

### Select an explicit mode

Set `AI_MODE` in `.env`, then rebuild/restart:

```dotenv
AI_MODE=full
# or AI_MODE=lite
# or AI_MODE=off
```

- **FULL:** at least 12 GB GPU VRAM; Qwen, NLLB, embedder and reranker use the GPU.
- **LITE-GPU:** 4–8 GB GPU VRAM; Qwen uses 4-bit NF4, embedder/reranker use CPU and translation is disabled.
- **LITE-CPU:** at least 16 GB RAM and a local GGUF model. Place the model in `models/`, set `GGUF_MODEL_PATH=/models/<your-file>.gguf` and set `INSTALL_CPU_GGUF=1` before rebuilding.
- **OFF:** no transformer models load. SQL, BM25 knowledge search and taught answers remain available.

Example CPU-LITE settings:

```dotenv
AI_MODE=lite
INSTALL_CPU_GGUF=1
GGUF_MODEL_PATH=/models/<your-file>.gguf
```

Rebuild after changing CPU-LITE build settings:

```bash
docker compose build --no-cache
docker compose up -d
```

A compatible instruction-tuned GGUF model must be supplied separately. Confirm its licence and chat template before using it. The included CPU benchmark uses Gemma 2B, while the app's default GPU language model is Qwen2.5; a benchmark result does not guarantee that a different GGUF model will work with the app.

### Useful operations

```bash
docker compose ps
docker compose logs -f app
docker stats
docker compose down
```

`docker compose down` preserves named volumes. `docker compose down -v` deletes app data and the downloaded Hugging Face cache.

## 5. Teach Copilot — 220-question CSV

`taught_questions.csv` contains **220 unique question rows** in these columns: `question`, `answer`, `keywords` and `topic`. The current CSV importer uses the first three required fields and ignores `topic`.

| Topic | Question rows |
|---|---:|
| Franchise agreements and fees | 25 |
| Staffing and labour rules | 25 |
| Food safety (FSSAI, HACCP) | 25 |
| Customer service | 20 |
| Inventory and supply chain | 25 |
| Marketing and ROI | 20 |
| Outlet audits | 20 |
| Finance and GST | 20 |
| App and KPI definitions | 20 |
| Why, what-if and compare (live data) | 20 |
| **Total** | **220** |

**Review before importing:** check every answer. Some entries are general operational guidance. Legal, labour, FSSAI and GST details must be checked against current official rules and the organisation's approved procedures. Do not treat the CSV as legal or tax advice.

Import the CSV:

1. Sign in as Admin.
2. Open **Admin → Teach Copilot**.
3. Select **Import CSV** and upload `taught_questions.csv`.
4. Confirm that the running app shows the expected taught-question count.
5. Test the questions again, including rephrased versions, and correct weak or misleading answers.
6. Export the taught-question list from the app and retain the export as evidence of the data actually stored in the database.

The 220 CSV rows are a starter question bank. They do not establish a measured answer rate or prove that all answers work correctly.

## 6. Copilot tuning and evaluation

**Project evaluation target:** aim for at least 90% answer rate on the selected 200+ question test set, 20 successful manual spot checks and stable operation in FULL, LITE and OFF modes. Record real test results; do not estimate or invent scores.

| Test | Before | Change made | After | Evidence |
|---|---:|---|---:|---|
| 220-question test-set answer rate | NOT MEASURED | Validate taught answers; improve intents, synonyms and retrieval sources | NOT MEASURED | Admin → Copilot insights screenshot |
| Weak-match count | NOT MEASURED | Correct unrelated matches and improve retrieval | NOT MEASURED | Test results export |
| 20 manual spot checks | NOT RUN | Check answer format, citations and follow-ups | NOT RUN | Test checklist |
| FULL load time / peak memory / answer latency | NOT MEASURED | Test on an actual supported GPU | NOT MEASURED | `docker stats` and System check |
| LITE-GPU load time / peak memory / answer latency | NOT MEASURED | Test NF4 and CPU retrieval models | NOT MEASURED | `docker stats` and System check |
| LITE-CPU load time / peak memory / answer latency | NOT MEASURED | Test the selected GGUF model | NOT MEASURED | `docker stats` and answer trace |
| OFF response latency | NOT MEASURED | Verify SQL, BM25 and taught answers | NOT MEASURED | Answer trace |

The Teach Copilot goal is configurable through `COPILOT_TAUGHT_GOAL` and defaults to 220. The displayed count confirms stored taught entries; it is not an answer-quality score.

## 7. Changes and known limitations

| Area | Update / limitation |
|---|---|
| Hardware detection | Added automatic FULL, LITE-GPU, LITE-CPU and OFF selection |
| Transformer startup | OFF mode skips transformer loading while keeping SQL, BM25 and taught answers active |
| CPU inference | Added optional `llama-cpp-python` loader for a local GGUF model |
| GPU memory | Added 4-bit NF4 loading for the LITE-GPU language model |
| Question counter | Default goal increased to 220 and made configurable |
| Dense retrieval | Added optional FAISS exact inner-product index with NumPy fallback |
| Local persistence | Supports local/container data storage when Drive is not configured |
| GPU-LITE translation | NLLB is disabled to preserve VRAM |
| CPU-LITE retrieval | Dense embeddings and reranking are disabled; BM25 remains active |

The package includes direct dependency pins. After the first successful installation, capture the actual environment with `pip freeze`, remove unused packages and maintain a reproducible lock file.

Docker image build, GPU pass-through, CPU GGUF inference and real Copilot answer-rate benchmarks have not been verified in this artifact environment. Test them on the target computer before reporting them as complete.

## 8. Screenshots to capture

Save genuine screenshots in `screenshots/`. The companion `screenshots/README.md` contains suggested filenames. Capture at least:

- Login, registration, profile and one refused (403) action.
- Home dashboard and the Outlets, Inventory, Staff, Marketing, Audit, Feedback, Live Map and Data Feeder pages.
- One run and Simulator tab for each of the eight agents.
- Proposed action, approval chain, four-eyes sign-off and audit log.
- Admin dashboard, System check, roles/access and GPU & models status.
- Teach Copilot count and Copilot insights.
- Copilot SQL answer, sourced RAG answer, taught answer, “I do not know” answer and a translated query where translation is enabled.
- Knowledge-base documents and chunks.
- Docker `compose ps`, image list, stats and System check for each runtime mode actually tested.

Do not use mock or fabricated screenshots. Add only evidence from your own running application.

## 9. Security and repository hygiene

- Never commit `.env`, tokens, passwords, database files, model caches or local GGUF weights.
- Use `DEMO_MODE=0` and a strong admin password outside local classroom demonstrations.
- Change any demo credentials before sharing or deploying the app.
- Do not describe simulated outlet data as live business data.
- Do not claim the question bank has achieved a 90% answer rate until the test has been run and recorded.
