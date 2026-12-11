# Meetwise: Project Run Guide and Research Paper Draft

This document has two purposes: it explains how to run the existing Meetwise project locally, and provides an implementation-grounded research paper draft that can be revised for a report, dissertation, or submission. Replace the explicitly marked study items with results from reproducible experiments before presenting the paper as an empirical study.

## 1. Project overview

Meetwise turns meeting transcripts or locally transcribed audio into searchable meeting records, extractive summaries, decisions, and action items. The system uses a React/Vite web client, an authenticated Node.js/Express API backed by MongoDB, and a Python/FastAPI NLP engine. Audio transcription is performed locally with Whisper.cpp and FFmpeg. The NLP engine uses spaCy, a scikit-learn sentence classifier, rule-based linguistic extraction, dateparser, and TF-IDF summarization. The application does not depend on LLM APIs or cloud generative AI.

### Main folders

| Folder | Responsibility |
| --- | --- |
| `client/` | React/Vite frontend, authentication UI, dashboard, meeting list, meeting creation, meeting details, and task references. |
| `server/` | Express API, JWT authentication, MongoDB models, meeting and task APIs, local audio upload/transcription orchestration, and Python-service client. |
| `ai-engine/` | FastAPI preprocessing and analysis API; spaCy processing, TF-IDF/Logistic Regression classification, extraction, summarization, and deadline normalization. |

The system call flow is:

```text
Browser (React)
  └─ Bearer-token HTTP requests ─> Express API ─> MongoDB Atlas
                                      ├─ transcript ─> FastAPI NLP engine
                                      └─ uploaded audio ─> local Whisper.cpp + FFmpeg
                                                           └─ transcript ─> FastAPI NLP engine
```

Meeting and task records are stored in separate MongoDB collections. Tasks reference their meeting and authenticated owner. Uploaded audio is stored on the Node server's local disk; MongoDB stores audio metadata rather than audio bytes.

## 2. Prerequisites

- Windows PowerShell (commands below use PowerShell syntax).
- Node.js 20 or newer and npm.
- Python 3.11 and pip.
- A MongoDB Atlas database and a connection string. Atlas must allow connections from the machine's current public IP address.
- For audio transcription: a compiled Whisper.cpp CLI, a downloaded Whisper model, and FFmpeg. Text-transcript analysis does not require Whisper.cpp or FFmpeg.

The Python service, Node API, and browser client run as three separate processes. Keep each terminal open while using the app.

## 3. Configure and run the Python NLP engine

Open PowerShell in the repository root and run:

```powershell
cd .\ai-meeting-assistant\ai-engine
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

The repository includes `models/sentence_classifier.joblib`. To retrain it from the included labeled examples and print the holdout metrics:

```powershell
python .\train_classifier.py
```

Run the API:

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Check `http://127.0.0.1:8000/health` or open the interactive API documentation at `http://127.0.0.1:8000/docs`. The API exposes `POST /preprocess` and `POST /analyze`.

If PowerShell prevents environment activation, call the virtual environment interpreter directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

## 4. Configure and run the Node.js API

Open a second PowerShell terminal:

```powershell
cd .\ai-meeting-assistant\server
Copy-Item .env.example .env
```

Edit `server/.env`. At minimum, set a valid Atlas URI and a long random JWT secret:

```ini
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb+srv://<database-user>:<url-encoded-password>@<cluster-host>/<database-name>?retryWrites=true&w=majority
JWT_SECRET=<long-random-secret>
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
PYTHON_AI_URL=http://127.0.0.1:8000
PYTHON_AI_TIMEOUT_MS=120000
```

Do not commit `.env` or put real credentials in this document. URL-encode special characters in the database password. In MongoDB Atlas, configure both a database user and a network access rule for the current client IP. A MongoDB authentication error usually means the database user/password or authentication configuration is wrong; a connection timeout commonly means network access is not allowed.

Install dependencies and start the API:

```powershell
npm.cmd install
npm.cmd run dev
```

The API waits for MongoDB before it listens on port 5000. Check `http://localhost:5000/api/health` after startup.

### Optional local audio transcription configuration

To enable audio uploads, install/build Whisper.cpp and FFmpeg, then set the paths in `server/.env`. The project has previously been configured with an MSVC Whisper executable and Base model at the paths below; update them if those files are elsewhere on your computer.

```ini
MAX_AUDIO_UPLOAD_BYTES=104857600
WHISPER_CPP_PATH=C:/AI-Tools/whisper.cpp/build-msvc/bin/Release/whisper-cli.exe
WHISPER_MODEL_PATH=C:/AI-Tools/whisper.cpp/ggml-base.bin
FFMPEG_PATH=C:/path/to/ffmpeg.exe
WHISPER_TIMEOUT_MS=1800000
WHISPER_CONCURRENCY=1
WHISPER_THREADS=4
```

The backend converts supported audio to 16 kHz, mono, PCM WAV for inference. WAV, MP3, and M4A are accepted by the upload route. The source audio remains on disk while its meeting record exists and is removed when that meeting is deleted. Restart the Node process after editing `.env`.

## 5. Configure and run the React client

Open a third PowerShell terminal:

```powershell
cd .\ai-meeting-assistant\client
Copy-Item .env.example .env
npm.cmd install
npm.cmd run dev
```

Open the Vite URL, normally `http://localhost:5173`. The client `.env` should contain:

```ini
VITE_API_URL=http://localhost:5000/api
VITE_MAX_AUDIO_UPLOAD_BYTES=104857600
```

If `MAX_AUDIO_UPLOAD_BYTES` is changed in the server configuration, set `VITE_MAX_AUDIO_UPLOAD_BYTES` to the same number. The frontend configuration is a client-side validation limit; the server remains authoritative.

## 6. First-use workflow

1. Start the Python engine, then the Node API, then the client in separate terminals.
2. Register at `/register` and sign in. The client stores the bearer token and requests the existing `/api/auth/me` profile route on page load.
3. Use **Create meeting** to submit a title, date, and transcript. The client creates the meeting and then invokes the analysis route.
4. Or use **Upload meeting** to send a supported audio file. The Node API invokes local Whisper.cpp, persists the recognized transcript, and calls the Python analyzer.
5. View the meeting for its extractive summary, key points, decisions, transcript, and separately stored tasks. Use `/meetings` to search/filter meetings and `/tasks` for the task area.

Audio processing is synchronous from the browser's perspective and can take several minutes. The client uses an extended timeout. A completed upload response includes the meeting and recognized transcription; the backend does not fabricate a transcript when transcription fails.

## 7. API route reference

All routes below are mounted below `http://localhost:5000/api`. Protected routes require `Authorization: Bearer <JWT>`.

| Method and route | Purpose |
| --- | --- |
| `GET /health` | Node API health check. |
| `POST /auth/register`, `POST /auth/login`, `GET /auth/me` | Register, authenticate, and read the authenticated profile. |
| `GET /ai/health` | Check availability of the Python analysis service. |
| `POST /meetings` | Create a text meeting in pending analysis state. |
| `POST /meetings/upload-audio` | Upload, transcribe locally, analyze, and save an audio meeting. Multipart keys: `title`, `meetingDate`, and `audio`. |
| `GET /meetings?page=1&limit=10` | List the authenticated user's meetings with pagination. |
| `GET /meetings/:id` | Read one owned meeting and its associated tasks. |
| `POST /meetings/:id/analyze` | Analyze or re-analyze a transcript. Re-analysis uses `{"reanalyze":true}`. |
| `DELETE /meetings/:id` | Delete the owned meeting and associated tasks/audio. |
| `GET /tasks`, `GET /tasks/stats`, `GET /tasks/:id` | List tasks, read task statistics, and fetch one task. |
| `PATCH /tasks/:id`, `DELETE /tasks/:id` | Update allowed task fields or delete a task. |
| `GET /health`, `POST /preprocess`, `POST /analyze` | Python engine routes, served on port 8000 (not under `/api`). |

For request schemas and detailed behavior, see `server/README.md` and `ai-engine/README.md`.

## 8. Tests and build commands

Run each command from its component directory.

```powershell
# Python NLP unit tests
cd .\ai-meeting-assistant\ai-engine
python -m unittest discover -s tests -v

# Node API tests
cd ..\server
npm.cmd test

# Browser client tests and production build
cd ..\client
npm.cmd test
npm.cmd run build
```

The server README documents opt-in integration checks for Python, Atlas, and audio. Atlas/audio tests create isolated temporary records and require the respective local services and credentials. Do not enable them unless those prerequisites are configured. A frontend build verifies compilation; it does not by itself verify live MongoDB or audio inference.

---

# Research Paper Draft

## Title

**Meetwise: A Modular, Non-Generative System for Converting Meeting Transcripts into Traceable Actions**

## Abstract

Meetings produce commitments, decisions, and deadlines that are difficult to track when captured only in long transcripts. This paper presents Meetwise, a web-based meeting-to-action system that analyzes user-provided transcripts and locally transcribed recordings. Its architecture combines a React client, a JWT-protected Express API, MongoDB persistence, and a Python FastAPI analysis service. The analysis pipeline uses spaCy sentence processing, named-entity recognition and dependency parsing; a supervised TF-IDF and Logistic Regression classifier; rule-supported task, decision, and deadline extraction; and TF-IDF sentence ranking for extractive summaries. Audio is transcribed locally using Whisper.cpp and FFmpeg, without sending audio to a cloud transcription API. Extracted tasks preserve evidence sentences and leave owners or deadlines absent when the transcript does not express them. The included classifier corpus is synthetic and provides only a baseline evaluation (approximately 0.57 held-out accuracy and 0.58 macro F1, as recorded in the project documentation). These figures do not establish generalization to real meetings. The paper describes the system design and implementation and proposes a reproducible evaluation using independently labeled meeting transcripts. Further validation is required before the output can be treated as authoritative.

**Keywords:** meeting intelligence, action-item extraction, information extraction, spaCy, TF-IDF, Logistic Regression, extractive summarization, local speech recognition, explainable NLP

## 1. Introduction

Organizations rely on meetings to coordinate work, but important outcomes are often embedded in conversational transcripts. A participant may volunteer to complete a task, the group may confirm a decision, or a deadline may be mentioned using relative language such as “next Friday.” Manually reviewing every transcript adds overhead and creates opportunities for missed commitments.

Meetwise addresses this problem as a conventional NLP and information extraction task. It is intentionally designed without LLMs, cloud generative services, or generated transcript content. The system classifies transcript sentences, extracts candidate tasks and decisions, normalizes explicit deadlines relative to the meeting date, and selects source sentences for a concise extractive summary. Each extracted record retains evidence from the transcript so that users can inspect how it was derived.

This work makes three implementation contributions: (1) a modular local-first architecture joining audio transcription, NLP analysis, persistence, and a web client; (2) task and decision extraction that combines statistical spaCy parsing with explicit linguistic rules and does not fill missing owners or dates; and (3) a reproducible baseline classification and summarization pipeline whose limitations are documented rather than presented as production-level performance.

## 2. System Architecture

The application separates interface, API, persistence, transcription, and analysis responsibilities. The React/Vite client communicates with the Express API using JSON or multipart requests and bearer-token authentication. Express validates requests, enforces user ownership, stores meetings and tasks in separate MongoDB collections, and coordinates calls to local processing services. The FastAPI engine receives transcript text and the meeting date, validates the request, and returns typed analysis output. Audio bytes are kept on the Node server's local filesystem; MongoDB stores audio metadata.

For transcript input, the client first creates a meeting and then requests analysis. For audio input, the Node service validates the upload, converts it to the required WAV format using FFmpeg, transcribes it with Whisper.cpp, saves recognized speech, and submits the transcript to FastAPI. The resulting summary, entities, decisions, metadata, and tasks are persisted against the meeting. Re-analysis is supported, while analysis run identifiers and status fields help prevent stale runs from replacing newer results.

## 3. NLP and Machine Learning Methods

### 3.1 Preprocessing and linguistic analysis

The Python service uses spaCy with `en_core_web_sm` for sentence boundaries, tokenization, named-entity recognition, and dependency annotations. Text normalization removes control characters and collapses whitespace while retaining readable sentence content. The entity extractor returns recognized people, organizations, and dates. These are statistical model outputs and can be incorrect, especially for uncommon names, organizations, abbreviations, and noisy transcripts.

### 3.2 Sentence classification

The classifier assigns one of four labels: `TASK`, `DECISION`, `SUGGESTION`, or `DISCUSSION`. The training script reads labeled sentences from CSV, rejects normalized duplicate sentences, and makes a stratified holdout split. A scikit-learn pipeline fits a `TfidfVectorizer` with unigram and bigram features followed by class-weighted Logistic Regression. The vectorizer is fitted only on the training partition to avoid vocabulary leakage from the test rows. A serialized model is saved with joblib.

TF-IDF gives terms greater influence when they are frequent in a sentence but less common across the corpus. Logistic Regression learns class-specific weights over these sparse features. The maximum predicted class probability is returned as a confidence-like score; it is not guaranteed to be calibrated and should not be read as a probability that the extraction is correct.

### 3.3 Task and decision extraction

Task extraction combines classifier output with spaCy dependency relationships and linguistic patterns. It identifies an action and task description, and assigns a person only when the sentence structure supports an explicit owner. Explicit deadlines and priority expressions are retained; missing, ambiguous, or unstated values remain null. Source sentences and confidence values are attached for review.

Decision extraction uses linguistic patterns and classification evidence to distinguish confirmed decisions, proposals, and rejected proposals in the analysis layer. The persisted Node meeting schema currently stores the returned decisions as description, source sentence, and confidence; it does not persist a separate decision-type field. Therefore, a client reading persisted meeting data should not claim to distinguish suggestions from confirmed decisions unless that schema is extended and validated.

### 3.4 Deadline normalization

The deadline module uses dateparser with the meeting date as the relative-date reference. When wording resolves to an unambiguous date, the result includes a normalized ISO date and the original phrase. Missing or ambiguous expressions remain null rather than being guessed. Phrases that describe a broad period, such as “next week,” are treated as ambiguous by the documented implementation.

### 3.5 Extractive summarization

The summarizer ranks transcript sentences using TF-IDF relevance and sentence-level term importance, applies a modest preference to task- and decision-related content, and suppresses near duplicates using sentence similarity. It returns selected sentences in their original transcript order. Because summary sentences are selected from the transcript, the summary does not introduce new generated wording. Selection can still omit context or preserve transcription errors, so source transcript review remains necessary.

### 3.6 Audio transcription

The audio path uses local Whisper.cpp inference and local FFmpeg conversion. Supported recordings are normalized to 16 kHz, mono, PCM WAV before inference. Whisper is configured for English transcription, and diagnostic logs are kept separate from transcript text. Temporary converted files are cleaned up after inference; original uploaded audio is preserved for the lifetime of the meeting record. This local approach avoids a cloud speech-to-text dependency but requires users to install and configure the executable, model, and FFmpeg.

## 4. Security and Data Handling

The Express API uses password hashing, JWT authentication, input validation, and owner-scoped database operations. Meeting/task identifiers supplied by a client are checked against the authenticated owner. Meeting and task documents are stored separately and task operations do not accept a client-supplied owner ID. Audio files are validated by extension, MIME type, and file signature before transcription. Secrets and database credentials belong in environment files excluded from source control.

Transcript and audio data can contain personal or confidential information. The local processing design limits transmission to services running in the configured environment, but local storage, backups, logs, access control, and retention still require deployment-specific safeguards. This implementation is not a substitute for an organization’s privacy or records-retention review.

## 5. Evaluation Status and Proposed Protocol

### 5.1 Current classifier baseline

The repository documentation reports 158 synthetic examples, approximately balanced across four labels (39–40 examples per class), with a 25% stratified holdout and a fixed random seed. The reported baseline is approximately 0.57 held-out accuracy and 0.58 macro F1. The exact per-class precision, recall, and confusion matrix should be copied from a fresh run of `python train_classifier.py` when preparing a final paper. These results are diagnostics on synthetic data, not evidence of performance on naturally occurring meetings.

### 5.2 Recommended evaluation

A credible evaluation should use a consented, representative set of real meeting transcripts with human annotations. Split data by meeting (and preferably by organization or speaker group) rather than randomly by sentence, so that sentences from one meeting cannot appear in both training and test partitions. Report:

- Per-class precision, recall, F1, macro F1, and confusion matrix for sentence classification.
- Exact or relaxed span/field precision, recall, and F1 for actions, owners, deadlines, priorities, and decisions.
- Date normalization accuracy on explicit, relative, ambiguous, and missing deadline expressions.
- Extractive-summary coverage and redundancy metrics, supplemented with blinded human relevance ratings.
- Audio word error rate on a documented test set, grouped by recording condition, when the audio path is evaluated.
- Latency, failure rate, and resource usage for transcript analysis and local audio transcription on named hardware.

Annotators should use a written label guide, with disagreements resolved or reported. The paper should disclose the sample composition, language/accent distribution, recording conditions, train/test procedure, model versions, random seeds, and all exclusions. Do not state that the system improves productivity or decision quality unless a separate user study measures those outcomes.

### 5.3 Results table template

Populate this table only after running the specified experiments. Do not substitute classifier results for task extraction, summarization, or end-to-end meeting accuracy.

| Task | Dataset and split | Metric | Result |
| --- | --- | --- | --- |
| Sentence classification | Replace with dataset; meeting-level split | Macro F1 | To be measured |
| Task extraction | Replace with annotated test meetings | Field-level F1 | To be measured |
| Deadline normalization | Replace with labeled deadline set | Exact-date accuracy | To be measured |
| Extractive summary | Replace with rated summaries | Human relevance / redundancy | To be measured |
| Local transcription | Replace with audio test set | Word error rate | To be measured |
| Runtime | Replace with hardware and test corpus | Median / p95 latency | To be measured |

## 6. Limitations and Threats to Validity

The classifier is trained on a small synthetic corpus, so its vocabulary and sentence patterns may differ from naturally spoken meetings. A random sentence-level holdout can overestimate performance when similar examples occur across partitions; meeting-level evaluation is needed. Logistic Regression probabilities are not calibrated by the current pipeline. spaCy parsing and entity recognition can fail on disfluencies, speaker labels, domain-specific terms, and transcription noise. Linguistic rules may miss implicit commitments, misunderstand negation or reported speech, and conflate plans with decisions. Relative-date parsing depends on accurate meeting dates and context. Extractive summaries may omit important qualifications. Whisper transcription quality depends on audio quality, accents, microphones, model size, and hardware. No controlled user study or end-to-end benchmark is included in this repository documentation.

## 7. Conclusion

Meetwise demonstrates a modular approach to meeting follow-up using conventional, inspectable NLP components and local audio processing. Its design emphasizes source evidence and avoids inventing owners or deadlines when they are absent. The current implementation is a functional engineering baseline, not a validated production measurement of extraction quality. Future work should prioritize representative human-labeled data, meeting-level evaluation, probability calibration, decision-type persistence, error analysis, and user studies before making claims about real-world accuracy or productivity impact.

## 8. References and implementation resources

These links document the software methods and tools used by the project; cite the relevant papers or project publications directly in a formal submission and follow the target venue’s citation style.

1. spaCy, “Linguistic Features: Tokenization, Part-of-Speech Tags, Dependency Parse, and Named Entities.” https://spacy.io/usage/linguistic-features
2. scikit-learn, “Feature extraction: text” and “Logistic Regression.” https://scikit-learn.org/stable/modules/feature_extraction.html and https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
3. FastAPI documentation. https://fastapi.tiangolo.com/
4. MongoDB, “Mongoose documentation.” https://mongoosejs.com/docs/
5. ggml-org, “whisper.cpp: Port of OpenAI's Whisper model in C/C++.” https://github.com/ggml-org/whisper.cpp
6. dateparser documentation. https://dateparser.readthedocs.io/

## 9. Preparing this draft for submission

1. Run the exact versions and tests used for the reported implementation; record package versions, machine details, and model files.
2. Replace the baseline description with the current output of `train_classifier.py` and retain its confusion matrix.
3. Collect and annotate a consented real-meeting corpus; document collection and privacy procedures.
4. Evaluate each component separately using the protocol above and fill the results table only with measured values.
5. Add citations to peer-reviewed work on meeting summarization, action-item extraction, speech recognition, and text classification.
6. Review claims with the dataset limitations in mind; distinguish implementation facts, measured findings, and proposed future experiments.
