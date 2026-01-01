# HealthGraph Detailed Design Report

## 1. Purpose and Scope
![Purpose and Scope – pet owner reviewing veterinary lab results on a tablet](https://images.unsplash.com/photo-1517849845537-4d257902454a?auto=format&fit=crop&w=1400&q=80)
HealthGraph (a.k.a. PetWell) turns raw veterinary lab PDFs into actionable insights for pet owners. The goal is to let owners upload reports once and then view normalized histories, trends, and warnings on mobile. This document covers the current FastAPI + React Native implementation that exists in this repository and should guide future contributors through architecture, data contracts, and quality expectations.

## 2. Product Goals and Success Metrics
![Product Goals – dashboard of charts and KPIs](https://images.unsplash.com/photo-1556761175-129418cb2dfe?auto=format&fit=crop&w=1400&q=80)
- **Hands-free lab ingestion** – upload completes and produces structured visits without manual data entry in >95% of cases.
- **Actionable visualization** – users can view at least three metrics across two visits with <3 taps.
- **Responsiveness** – PDF extraction finishes in <5 minutes, `/process-pdf` returns within 10 seconds for stored results, and mobile navigations maintain <200 ms UI response.
- **Data durability** – every parsed JSON is saved to disk and upserted into the relational store with deduplication to avoid duplicate visits.

## 3. User Personas and Flows
![User Personas – product team mapping customer journeys](https://images.unsplash.com/photo-1521737604893-d14cc237f11d?auto=format&fit=crop&w=1400&q=80)
- **Pet Owner (primary app user)** logs in, manages pets, uploads lab PDFs, sees trends, and downloads JSON/CSV trail. Mobile-first workflow.
- **Veterinary Staff (future)** could upload bulk labs and review aggregated readings (not yet implemented).
- **System Admin** deploys backend, manages API keys, monitors extraction pipeline.

Primary flows:
1. Register/Login → issue tokens → land on dashboard.
2. Add pet profile (name, demographics, optional photo).
3. Upload PDF tied to a pet; monitor extraction state; view tabular and charted results.
4. Browse historical files; filter/search; open results view.

## 4. System Architecture
![System Architecture – developers diagramming services on a whiteboard](https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=1400&q=80)
- **Mobile client (Expo React Native)**: `mobile/App.js` composes auth context, navigation stacks, and feature screens (`dashboard`, `fileUpload`, `graph`, etc.). Communicates with backend via `mobile/src/api.js`, stores refresh token in `SecureStore`, and renders Plotly charts.
- **FastAPI backend**: `backend/main.py` exposes REST endpoints for auth, pets (CRUD), PDF processing, and lab retrieval. Uses SQLAlchemy ORM (`backend/models.py`) over SQLite (`sql_app.db`) via `backend/database.py`.
- **LLM parsing service**: `backend/llm_parser.py` converts PDFs to Markdown (PyMuPDF4LLM) with OCR fallback (PyMuPDF + pytesseract), invokes Google Gemini 2.5 Flash, repairs JSON, persists to disk (`backend/Files/Converted_JSONs/<petId>`), and writes normalized visits/tests into DB.
- **Storage**: SQLite for relational entities; flat files for JSON archives; uploaded pet images saved under `uploads/pets`.
- **Deployment wrapper**: Dockerfile + docker-compose for backend, Expo for mobile. `.env` carries `GOOGLE_API_KEY` and JWT secrets.

Data flow (PDF upload):
1. Mobile selects PDF (`DocumentPicker`) and POSTs multipart form with `file` + `petId` to `/process-pdf`.
2. FastAPI validates size/type, saves temp file, calls `extract_data_from_pdf`.
3. Parser builds Markdown, prompts Gemini, repairs JSON, persists to disk, inserts visits/tests with dedupe hash, cleans temps, and returns JSON to client.
4. Mobile displays success, routes to `LabResultsScreen`, and graphs data in `Graph` screen by calling `/api/labs?petId=…`.

## 5. Backend Design
![Backend Design – engineer reviewing API code on a monitor](https://images.unsplash.com/photo-1517433456452-f9633a875f6f?auto=format&fit=crop&w=1400&q=80)
### 5.1 Modules
- `backend/main.py`: app setup, middleware, router registration, `/process-pdf`, `/api/labs`.
- `backend/routers/auth.py`: registration, OAuth password grant login, refresh, logout, `/auth/me`, profile update, file listing for a user (iterates JSON directories).
- `backend/routers/pets.py`: secure CRUD with file upload for images. Each handler depends on `get_current_user`.
- `backend/security.py`: Argon2 password hashing, JWT creation/parsing, OAuth2 dependency.
- `backend/llm_parser.py`: PDF → Markdown/OCR → Gemini invocation, JSON persistence, DB insertion.
- `backend/database.py`: engine/session creation and safe schema inspection for backward compatibility (e.g., ensures `img` column exists).

### 5.2 API Surface
| Endpoint | Method | Description | Auth |
| --- | --- | --- | --- |
| `/auth/register` | POST | Create user (`name`, `email`, `password`). | No |
| `/auth/login` | POST | OAuth2 password grant form; returns `TokenPair`. | No |
| `/auth/refresh` | POST | Exchange refresh token for new pair. | No |
| `/auth/logout` | POST | Invalidate refresh token via `token_version`. | No |
| `/auth/me` | GET | Current user profile with pets. | Bearer |
| `/auth/me` | PUT | Update name/email/password/phone (bumps token version when needed). | Bearer |
| `/auth/files/user` | GET | List JSON artifacts for all owned pets. | Bearer |
| `/pets` | POST | Create pet via multipart form (optional `image`). | Bearer |
| `/pets` | GET | List pets owned by requester. | Bearer |
| `/pets/{id}` | GET/PUT/DELETE | Fetch/update/delete pet if owner matches. | Bearer |
| `/process-pdf` | POST | Upload PDF for a pet, trigger extraction, return JSON. | Bearer (via `FileUploadScreen` using stored access token) |
| `/api/labs` | GET | Retrieve structured visits/tests for a pet. | Bearer (currently open—consider enforcing auth) |

All responses follow Pydantic schemas in `backend/schemas.py`.

### 5.3 Error Handling
- File validations: extension + size (<10 MB) with descriptive HTTP 400 errors.
- LLM call: wrapped in try/finally to guarantee temp cleanup and JSON persistence; JSON repaired using `json_repair`.
- Database insert: duplicate visits avoided via `(pet_id, visit_date)` uniqueness and `lab_hash`.
- Auth: invalid credentials produce HTTP 401, refresh token scope verified before issuing new tokens.

## 6. Data Model
![Data Model – database entity diagrams on a desk](https://images.unsplash.com/photo-1517430816045-df4b7de11d1d?auto=format&fit=crop&w=1400&q=80)
| Table | Key Fields | Relationships |
| --- | --- | --- |
| `users` | `id`, `name`, `email`, `phone`, `hashed_password`, `token_version`, `is_active` | `users` 1–N `pets` |
| `pets` | `id`, `name`, `dob`, `breed`, `sex`, `weight`, `img`, `owner_id` | `owner_id` FK to `users`; `pets` 1–N `labs` |
| `labs` | `id`, `pet_id`, `visit_date`, `created_at`, `lab_hash`, `pdf_path` | `pet_id` FK to `pets`; `labs` 1–N `lab_tests`; unique constraint `(pet_id, visit_date)` |
| `lab_tests` | `id`, `lab_id`, `test_name`, `value`, `unit`, `reference_range` | `lab_id` FK to `labs` |

Indexes exist implicitly via PKs and unique constraints; consider adding composite index on `(pet_id, created_at)` once dataset grows.

## 7. LLM Parsing Pipeline
![LLM Parsing Pipeline – engineer pairing AI tooling with code](https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=1400&q=80)
1. **Pre-processing**: convert PDF to Markdown with PyMuPDF4LLM; fallback to page-by-page OCR with pytesseract at 300 dpi if Markdown is blank.
2. **Prompting**: instruct Gemini 2.5 Flash Lite to emit strict JSON schema with visits grouped by date, plus short notes.
3. **Response validation**: strip code fences, parse JSON, auto-repair if malformed.
4. **Persistence**: store JSON under `backend/Files/Converted_JSONs/{petId}/{filename}.json` for auditing; compute deterministic hash of sorted records to prevent duplicates; insert labs/tests.
5. **Performance logging**: console logs extraction duration per file; future improvement is to store metrics for monitoring.

## 8. Mobile Application Design
![Mobile Application Design – designer prototyping mobile UI screens](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1400&q=80)
- **State management**: `AuthContext` keeps `user`, access token, and refresh token; handles login/register/logout; refresh token stored in Expo SecureStore.
- **Networking**: Axios instance adds Authorization header when tokens present and refreshes automatically via `/auth/refresh`.
- **Navigation**: React Navigation stack + bottom tabs. The Home tab nests `Dashboard`, `PetProfile`, `Graph`, `FileUpload`, etc.; AllFiles tab surfaces JSON archive; Logout tab triggers context logout.
- **Screens**:
  - `dashboard`: fetches pets, displays card carousel with QuickChart spark-lines built from `/api/labs`.
  - `addPet`/`EditPetProfile`: multi-field forms with image picker + DateTime picker.
  - `fileUpload`: DocumentPicker + Axios multipart upload to `/process-pdf`.
  - `LabResultsScreen`: renders extracted visits in tabular layout.
  - `graph`: uses `react-native-plotly` to draw time-series for each metric.
  - `LabRecords`: fetches `/auth/files/user`, filters/searches results list.
- **UX considerations**: uses loading indicators, error toasts (alerts), curved headers, and brand colors (#0B4F6C, #B9BF1D).

## 9. Security and Privacy
![Security and Privacy – digital lock over abstract data](https://images.unsplash.com/photo-1506377247377-2a5b3b417ebb?auto=format&fit=crop&w=1400&q=80)
- Credentials hashed with Argon2; JWT secrets loaded from `.env`.
- Access tokens short-lived (`ACCESS_TTL_MIN` default 15); refresh tokens last `REFRESH_TTL_DAYS` (14) and are invalidated via `token_version`.
- Refresh tokens stored only in SecureStore on device; backend never stores plaintext tokens.
- File uploads restricted to PDFs and sanitized (unique filenames, dedicated directories). Consider antivirus or MIME sniffing before production.
- `/auth/files/user` enumerates JSON paths on disk; ensure filesystem permissions restrict access and avoid leaking host paths when deploying (map to download endpoint later).
- Current `/api/labs` lacks auth enforcement—recommended to wrap with `get_current_user` and check pet ownership.

## 10. Performance and Scalability
![Performance and Scalability – engineers monitoring servers and throughput](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1400&q=80)
- **Extraction time** dominated by LLM call; to keep <5 min target, ensure Gemini quota and optionally move CPU-heavy OCR to worker queue.
- **API throughput**: FastAPI app runs under Uvicorn; for scale, run via Gunicorn + multiple workers behind reverse proxy.
- **Storage growth**: JSON archive grows linearly; implement lifecycle policies (e.g., S3 or object store) for production.
- **Caching**: results stored in DB enabling quick `/api/labs` reads without reprocessing PDFs.
- **Mobile optimizations**: QuickChart thumbnails keep dashboard lightweight; consider caching lab responses per pet.

## 11. Deployment and Environment
![Deployment and Environment – DevOps engineer working with containers](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1400&q=80)
- **Backend**: Dockerfile installs FastAPI + dependencies, exposes 8000, executed via docker-compose. Needs `backend/.env` for `GOOGLE_API_KEY`, JWT secrets, and optional DB URL override.
- **Mobile**: Expo-managed workflow; `.env` or `app.json` exposes `EXPO_PUBLIC_API_BASE_URL` to point at backend host (default `http://10.196.92.153:8000`). Requires `expo-document-picker`, `react-native-plotly`, `react-native-paper`.
- **CI/CD** (future): linting via `ruff`/`flake8`, type checking with `mypy`, unit tests via `pytest`, mobile E2E via Detox or Maestro.

## 12. Testing Strategy
![Testing Strategy – QA engineer checking application workflows](https://images.unsplash.com/photo-1487528278747-ba99ed528ebc?auto=format&fit=crop&w=1400&q=80)
- **Backend**:
  - Unit tests for auth/token utilities, database CRUD, and `insert_extracted_labs_to_db`.
  - Integration tests hitting `/process-pdf` with small fixture PDFs (mock Gemini responses).
  - Contract tests ensuring `/api/labs` output matches schema consumed by mobile.
- **Mobile**:
  - Component tests with Jest/React Native Testing Library (form validation, list rendering).
  - Navigation smoke tests verifying stack transitions.
  - Manual scenario testing: login, add pet, upload PDF, view graphs, list files.
- **Performance**: record extraction durations and API latencies; add alerts when > thresholds.

## 13. Risks and Mitigations
![Risks and Mitigations – strategist evaluating uncertainty on a whiteboard](https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=1400&q=80)
- **Gemini API quota or schema drift** → Mitigate with monitoring, fallback prompts, and optional cached inference.
- **OCR accuracy** for scanned PDFs → allow manual corrections or highlight confidence levels.
- **Unsecured `/api/labs`** → enforce auth + authorization checks before release.
- **Device storage/permissions for images** → handle permission prompts and cleanup unused uploads.
- **Scaling beyond SQLite** → plan migration path to Postgres (SQLAlchemy models already portable).

## 14. Future Enhancements
![Future Enhancements – futuristic interface concept for pet health](https://images.unsplash.com/photo-1472289065668-ce650ac443d2?auto=format&fit=crop&w=1400&q=80)
1. Add push notifications when new lab results are available.
2. Introduce anomaly detection and highlight out-of-range values in-app.
3. Build clinician portal with bulk upload + approval workflows.
4. Replace filesystem JSON listing with signed-download endpoint and metadata table.
5. Automate PDF extraction via background tasks (Celery, Dramatiq) to keep request latency low.

---
This design report should evolve with the codebase—update it when APIs change, new screens land, or architectural decisions shift.
