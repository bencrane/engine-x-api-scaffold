# FastAPI Backend Skill

Scaffold a new FastAPI backend API with Doppler secrets, Docker, and Railway deployment.

---

## When to Use

Invoke this skill when the user wants to create a new backend API service that will:
- Run on Railway
- Use Doppler for secrets management
- Use FastAPI + Supabase
- Follow the `-engine-x` or `-api` naming pattern

---

## Questions to Ask

Before scaffolding, gather these inputs from the user:

### Required

1. **Service name** (e.g., `data-engine-x`, `creative-engine-x`, `outbound-api`)
   - This becomes the project folder name, pyproject.toml name, and Doppler project name

2. **Service description** (one line)
   - Used in pyproject.toml and README

3. **Port** (default: `8080`)
   - Standard is 8080 for Railway

### Optional — Additional Dependencies

Ask: "Do you need any of these?"

| Dependency | Package | Use Case |
|------------|---------|----------|
| Anthropic | `anthropic>=0.40,<1` | Claude API calls |
| OpenAI | `openai>=1.50,<2` | GPT API calls |
| ClickHouse | `clickhouse-connect>=0.8,<1` | Analytics DB |
| Redis | `redis>=5.0,<6` | Caching / queues |
| Jinja2 | `jinja2>=3.1,<4` | Templating |
| Resend | `resend>=2.0,<3` | Email sending |
| Twilio | `twilio>=9.0,<10` | SMS / Voice |
| AWS S3 | `boto3>=1.35,<2` | File storage |

### Optional — Additional Secrets

Ask: "What additional secrets will this service need beyond the Supabase defaults?"

Common additions:
- `ANTHROPIC_API_KEY`
- `OPENAI_API_KEY`
- `CLICKHOUSE_HOST`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`
- `REDIS_URL`
- `RESEND_API_KEY`
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET`

### Optional — Existing Doppler Project

Ask: "Do you already have a Doppler project for this, or should I include setup instructions for creating one?"

### Optional — Existing Railway Service

Ask: "Do you already have a Railway service, or should I include setup instructions?"

---

## Scaffolding Instructions

After gathering inputs, generate the project structure:

```
{{SERVICE_NAME}}/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── dependencies.py
│   ├── db/
│   │   ├── __init__.py
│   │   └── supabase.py
│   └── shared/
│       ├── __init__.py
│       ├── errors.py
│       ├── error_handlers.py
│       ├── logging_config.py
│       └── request_id.py
├── tests/
│   ├── conftest.py
│   └── test_health.py
├── .github/
│   └── workflows/
│       └── ci.yml
├── Dockerfile
├── railway.toml
├── pyproject.toml
├── .gitignore
├── CHANGELOG.md
├── VERSION
└── README.md
```

Use the templates in `./templates/` and replace:
- `{{SERVICE_NAME}}` — the service name (e.g., `data-engine-x`)
- `{{SERVICE_DESCRIPTION}}` — the one-line description
- `{{PORT}}` — the port number (default 8080)
- `{{DATE}}` — today's date in YYYY-MM-DD format

For additional dependencies, find the comment `# {{ADDITIONAL_DEPS}}` in `pyproject.toml` and replace it with the actual dependency lines (or remove it if none).

For additional secrets, find the comment `# {{ADDITIONAL_SECRETS}}` in `config.py` and replace it with the actual Pydantic fields (or remove it if none).

Example — if user wants Anthropic + Redis:

In `pyproject.toml`:
```toml
    "httpx>=0.28,<1",
    "anthropic>=0.40,<1",
    "redis>=5.0,<6",
]
```

In `config.py`:
```python
    # External APIs
    ANTHROPIC_API_KEY: str
    REDIS_URL: str
```

---

## Doppler Setup (Include if user doesn't have it)

### Create Doppler Project

1. Go to [dashboard.doppler.com](https://dashboard.doppler.com)
2. Create project: `{{SERVICE_NAME}}`
3. Doppler auto-creates: `dev`, `stg`, `prd`

### Required Secrets (add to `prd`)

```
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx
SUPABASE_JWT_SECRET=xxx
APP_ENV=production
APP_URL=https://{{SERVICE_NAME}}.up.railway.app
FRONTEND_URL=https://app.example.com
CORS_ORIGINS=["https://app.example.com"]
{{ADDITIONAL_SECRETS}}
```

### Generate Service Token

1. Project → `prd` config → Access → Generate Service Token
2. Name: `railway-prd`
3. Copy token for Railway

---

## Railway Setup (Include if user doesn't have it)

1. Create project at [railway.app](https://railway.app)
2. Connect GitHub repo
3. Add variable: `DOPPLER_TOKEN=dp.st.prd.xxxxxxxxxxxx`
4. Deploy

---

## Local Development

```bash
# Install Doppler CLI (first time)
brew install dopplerhq/cli/doppler

# Login and setup
doppler login
doppler setup  # Select project + dev config

# Run locally
doppler run -- uvicorn app.main:app --reload --port {{PORT}}

# Run tests
doppler run -- pytest tests/ -v
```

---

## Post-Scaffold Checklist

After generating the project, remind the user:

- [ ] Create Doppler project (if needed)
- [ ] Add secrets to Doppler `prd` config
- [ ] Generate Doppler service token
- [ ] Create Railway service (if needed)
- [ ] Add `DOPPLER_TOKEN` to Railway
- [ ] Push to GitHub → auto-deploys
- [ ] Verify health check: `GET /health/live`
