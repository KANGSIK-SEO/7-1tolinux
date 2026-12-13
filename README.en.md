# 7-1tolinux

A derivative project that rewrites the [AITOOLLEARN-7-1](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1) term-project
chatbot ("Finding public-domain masterpieces with no copyright worries") using **Linux kernel/driver philosophy**.
The original term project is left untouched; here, each "museum source" is turned into a **module (driver)** that
plugs into the kernel.

## Why Build It Like Linux
Just as the Linux kernel is separated from distributions and desktop environments so that anyone can add a device
driver, this project is **released for free** and **separates the kernel (core pipeline) from modules (museum
connectors)**. Anyone can write and contribute a module for any museum without touching a single line of kernel
code — the bet is that a lower barrier to entry means more people contribute upgrades without a burden, which leads
to **sustainability** instead of maintenance falling on one person. (A sister project applying the same philosophy
to art-forgery verification: [art_linux](https://github.com/KANGSIK-SEO/art_linux) — the `VerificationModule` kernel.)

## Kernel vs Module
| | Kernel (`app/`, `app/kernel/`) | Module (`app/modules/`) |
|---|---|---|
| Knows | Only that a museum source follows the `SourceModule` contract | The actual shape of that museum's API (field names, pagination, rate limits, image access method) |
| Doesn't know | What MET is, what AIC is | What other modules do |
| Frequency of change | Rare | Per museum, often |

```python
# app/kernel/base.py — everything the kernel requires
class SourceModule(ABC):
    source: str                                      # artworks.source slug
    def fetch_all(self, limit=0) -> Iterator[ArtworkRecord]: ...   # collection
    def proxy_url(self, work, width) -> str | None: ...            # path if an image proxy is needed, else None
    def fetch_image_bytes(self, image_id, width) -> tuple[bytes, str]: ...  # the actual fetch when the proxy is called
```

Anyone who wants to add a new museum only needs to implement `SourceModule` and register one line under
`[project.entry-points."sevenonelinux.modules"]` in `pyproject.toml` — just as installing a driver with `apt` lets
the kernel see it via `lsmod`, `app/kernel/registry.py` scans Python entry-points and discovers it automatically.

```bash
7-1tolinux modules              # list installed modules, like lsmod
# aic        app.modules.aic.AicModule
# met        app.modules.met.MetModule

7-1tolinux collect met --limit 50   # run only the met module and reflect it into art.db
7-1tolinux collect                  # collect all installed modules
```

**2 built-in modules**
- `app/modules/met.py` — MET Open Access. Images are public URLs so no proxy is needed (`proxy_url` is `None`).
- `app/modules/aic.py` — Art Institute of Chicago. The image server returns 403 without a dedicated header
  (`AIC-User-Agent`), so the server must fetch and relay it instead — an example of how even within the same
  `SourceModule` contract, each module can have different "hardware quirks."

The DB schema (`db/schema.sql`) does not pre-fix the values of the `source` column (constraints like
`CHECK (source IN (...))` are deliberately avoided) — because the kernel knowing in advance which modules will be
plugged in would itself be a barrier to entry.

## The Chatbot Service on Top (identical to the original term project)
A FastAPI web chatbot that, when asked in Korean about "masterpieces that can be used commercially," finds grounding
evidence in the **CC0 (public-domain) artwork DB** collected by the kernel and answers, showing the original image
and source link as a card. The chatbot functionality itself is unchanged; only how museum sources are handled
internally has been modularized.

- **Core scenario**: Log in → "3 landscape paintings with a spring feel, ones I can use commercially" → artwork
  cards (thumbnail, artist, year, CC0, original/source link) + a Korean-language description
- **Invite code (premium)**: If the `private_code` entered at signup matches `PREMIUM_CODE` (a server environment
  variable), that account gets a higher hourly question limit (`CHAT_LIMIT_PER_HOUR_PREMIUM`, default 300 vs. 30 for
  regular users), is exempt from the lifetime limit of 100 free questions (`CHAT_LIFETIME_LIMIT_FREE`), gets more
  recommended artworks (`ART_RESULTS_LIMIT_PREMIUM`, default 100 vs. 6 for regular users), and the UI switches to a
  white theme. The code input UI appears only on the **signup** screen, not login.

### Components
| File | Role |
|---|---|
| `app/main.py` | Routing, input validation, logging, error responses. The image proxy is generalized as `/api/img/<source>/<id>` and delegated to the relevant module |
| `app/auth.py` | Password hashing (scrypt) + HMAC-signed cookies. No session is stored on the server |
| `app/chat.py` | The "question → extract search conditions → search → generate answer" pipeline |
| `app/art.py` | Searches `data/art.db` with SQLite FTS5. Whether an image proxy is needed is delegated to the registry so the kernel doesn't know the source |
| `app/llm.py` | Calls Upstage `solar-pro4` (server-only, with a timeout configured) |
| `app/db.py` | User/conversation log DB (automatically chooses Turso or local SQLite) |
| `app/config.py` | Policy such as allowed models, expiration date, rate limits |
| `app/kernel/base.py` | `SourceModule`/`ArtworkRecord`/`ImageUnavailable` — the kernel contract |
| `app/kernel/registry.py` | Automatic entry-point discovery (`lsmod`) |
| `app/collect.py` | Upserts `ArtworkRecord`s yielded by modules into `art.db` (separates collection logic from storage logic) |
| `app/cli.py` | `7-1tolinux modules` / `7-1tolinux collect` |

```
Browser ─ /static (HTML/JS) ─┐
                              ├─ FastAPI (app/main.py)
  POST /api/chat ─────────────┘    ├─ Auth: scrypt hash + HMAC-signed cookie (app/auth.py)
                                   ├─ chat.extract_intent → solar-pro4 (search condition JSON)
                                   ├─ art.search → data/art.db (read-only SQLite + FTS5)
                                   │     └─ whether an image proxy is needed → kernel.registry → SourceModule
                                   ├─ chat.compose_answer → solar-pro4 (evidence-grounded Korean answer)
                                   └─ db.execute → Turso (SQLite-compatible): users, chats

7-1tolinux collect [source] ─ kernel.registry finds the installed SourceModule
                             └─ module.fetch_all() → app/collect.py upserts into art.db
```

## API Specification
Errors are always `{"error": {"code": "...", "message": "..."}}`.

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/signup` | `{email, password(8+ chars), private_code?}` → 201, issues a session cookie |
| POST | `/api/auth/login` | Login → 200, session cookie |
| POST | `/api/auth/logout` | Deletes the cookie |
| GET | `/api/me` | Current user |
| POST | `/api/chat` | **Requires login**. Question → answer + artwork cards |
| GET | `/api/me/chats?limit=20&offset=0` | Retrieves my conversation log |
| GET | `/api/img/{source}/{image_id}?w=` | Image proxy delegated to the source module. 404 `PROXY_NOT_SUPPORTED` if the module doesn't support it |
| GET | `/api/health` | Health check |

Error codes: `UNAUTHENTICATED`(401) `EMPTY_MESSAGE`/`MESSAGE_TOO_LONG`(400) `RATE_LIMITED`(429)
`FREE_LIMIT_REACHED`(403) `AI_TIMEOUT`(504) `AI_ERROR`(502) `AI_EXPIRED`/`AI_MODEL_NOT_ALLOWED`/`AI_KEY_MISSING`(503)
`DB_ERROR`/`ART_DB_ERROR`(503) `UNKNOWN_SOURCE`/`PROXY_NOT_SUPPORTED`/`IMAGE_UNAVAILABLE`(404/502/400)

## DB Structure
- `data/art.db` (read-only, included in the repo): `artworks`(source, source_id, title, artist, date_display, medium,
  subjects, image_url, source_url, license, is_public_domain …) + `artworks_fts`(FTS5). Schema: `db/schema.sql`.
  The `source` column is not fixed to specific values (so the schema doesn't need to change as modules are added).
- Turso/SQLite (writes):
  - `users(id, email UNIQUE, password_hash, is_premium, created_at)`
  - `chats(id, user_id → users.id, question, answer, status[ok|error], error_code, latency_ms, artwork_ids(JSON), created_at)`

**Guide to Inspecting the DB**
1. Log-retrieval API: `curl -b cookies.txt https://<service>/api/me/chats`
2. SQL for inspection: `scripts/check_logs.sql`
3. Server logs: `request_received`, `ai_call_start`, `ai_call_success|ai_call_failure`, `db_save_success|db_save_failure`

## Running / Development
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
.venv/bin/pip install -e .        # an editable install is required for the registry to find module entry-points
cp .env.example .env              # fill in the values
.venv/bin/uvicorn app.main:app --reload    # http://localhost:8000
.venv/bin/python -m pytest -q tests
.venv/bin/7-1tolinux modules      # check installed modules
.venv/bin/7-1tolinux collect met --limit 50   # collect 50 MET artworks into art.db
```

The Docker/Vercel deployment procedure is identical to the original AITOOLLEARN-7-1 (`Dockerfile`, `deploy/Dockerfile`,
`vercel.json`). This repo is for architecture experimentation, not standalone deployment, so by default it has no
separate hosting — forking it to spin up your own instance is one way to use it "like Linux."

**Environment Variables** (see `.env.example`; never commit actual values)

| Name | Description |
|---|---|
| `UPSTAGE_API_KEY` | Upstage solar-pro4 key |
| `SECRET_KEY` | Session signing key (32+ random characters) |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | Turso DB. Uses local `data/app.db` if not set |
| `LLM_TIMEOUT_SECONDS` | AI call timeout (default 20) |
| `PREMIUM_CODE` | Invite code entered at signup (optional) |
| `CHAT_LIMIT_PER_HOUR_PREMIUM` | Hourly question limit for invite-code users (default 300) |
| `CHAT_LIFETIME_LIMIT_FREE` | Lifetime free question count for users without an invite code (default 100) |
| `ART_RESULTS_LIMIT_PREMIUM` | Number of recommended artworks shown to invite-code users (default 100) |

## Building a New Museum Module
1. Subclass `app/kernel/base.SourceModule` and implement `fetch_all()` (also `proxy_url`/`fetch_image_bytes` if needed).
2. Register one line as `name = "package.module:Class"` under `[project.entry-points."sevenonelinux.modules"]` in `pyproject.toml`.
3. After `pip install -e .`, confirm it shows up with `7-1tolinux modules`, and collect with `7-1tolinux collect <name>`.
4. No need to touch kernel-side code (`app/main.py`, `app/art.py`, `app/collect.py`, `db/schema.sql`) — if you had to,
   that's a sign the kernel contract (`SourceModule`) is lacking.

## Handling Sensitive Information
- All keys are used only as environment variables, and `.env` is excluded via `.gitignore`. See `.env.example`.
- AI calls are performed only on the server, and keys are never exposed in responses or logs.
- **Model policy**: calling any model other than `solar-pro4` is blocked in code, and after 2027-04 all model calls
  are blocked (`app/config.py`).

## License
MIT — a choice prioritizing the speed of ecosystem spread over copyleft. See the [art_linux](https://github.com/KANGSIK-SEO/art_linux)
README for more background.
