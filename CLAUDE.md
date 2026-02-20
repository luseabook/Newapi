# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

AI API gateway/proxy built with Go. Aggregates 40+ upstream AI providers (OpenAI, Claude, Gemini, Azure, AWS Bedrock, etc.) behind a unified API, with user management, billing, rate limiting, and a React admin dashboard.

## Build & Development Commands

### Backend (Go)

```bash
# Run backend (uses SQLite by default, listens on :3000)
go run main.go

# Build binary (version injected from VERSION file)
go build -ldflags "-s -w -X 'github.com/QuantumNous/new-api/common.Version=$(cat VERSION)'" -o new-api

# Run tests
go test ./...

# Run a single test file/package
go test ./relay/channel/claude/...
go test ./common/... -run TestUrlValidator

# Vet
go vet ./...
```

The frontend is embedded into the Go binary via `//go:embed web/dist`. You must build the frontend before building the backend binary.

### Frontend (React, in `web/` directory)

```bash
cd web
bun install
bun run dev          # Dev server (proxies API to localhost:3000)
bun run build        # Production build → web/dist/
bun run lint         # Prettier check
bun run lint:fix     # Prettier fix
bun run eslint       # ESLint check
bun run eslint:fix   # ESLint fix
bun run i18n:extract # Extract translation keys
bun run i18n:sync    # Sync translation files
bun run i18n:lint    # Lint translation files
```

### Docker

```bash
docker build -t new-api .
# Or with compose:
docker-compose up -d
```

## Architecture

Layered: Router → Middleware → Controller → Service → Model

### Request Flow (AI Relay)

1. Request hits relay router (`router/relay-router.go`) at `/v1/*` endpoints
2. Middleware chain: CORS → Decompression → BodyStorage → Stats → TokenAuth → ModelRateLimit → Distribute
3. `controller.Relay()` (`controller/relay.go`) orchestrates the relay:
   - Validates request, counts tokens, pre-consumes billing quota
   - Enters retry loop with channel selection
   - Selects adapter via `GetAdaptor()` (`relay/relay_adaptor.go`)
   - Adapter converts request format, calls upstream, streams response back
   - Post-consume billing and logging

### Router Organization

- `router/api-router.go` — Admin/management APIs (`/api/*`): users, channels, tokens, logs, settings, OAuth, payments
- `router/relay-router.go` — AI relay endpoints (`/v1/*`): chat completions, embeddings, images, audio, realtime (WebSocket), Claude messages, Gemini
- `router/dashboard-router.go` — Dashboard data APIs
- `router/web-router.go` — Serves the embedded React frontend

### Key Directories

```
relay/channel/       — Provider adapters (one subdir per provider)
relay/common/        — Shared relay types (RelayInfo, billing helpers)
relay/relay_adaptor.go — Maps API type → adapter implementation
setting/ratio_setting/ — Model pricing/ratios for 200+ models
setting/model_setting/ — Provider-specific model configs
setting/operation_setting/ — Operational settings (retry, monitoring, quotas)
constant/channel.go  — 57 channel type constants (ChannelTypeOpenAI=1, etc.)
constant/api_type.go — 38 API type constants (used for adapter selection)
model/main.go        — DB initialization, migrations, cross-DB column helpers
```

## Adding a New Channel/Provider

1. Add `ChannelTypeXxx` constant in `constant/channel.go`
2. Add `APITypeXxx` constant in `constant/api_type.go` (if not reusing an existing adapter)
3. Create `relay/channel/xxx/adaptor.go` implementing the `channel.Adaptor` interface:
   - `Init`, `GetRequestURL`, `SetupRequestHeader`
   - `ConvertOpenAIRequest`, `ConvertClaudeRequest`, `ConvertGeminiRequest`
   - `ConvertEmbeddingRequest`, `ConvertImageRequest`, `ConvertAudioRequest`, `ConvertRerankRequest`, `ConvertOpenAIResponsesRequest`
   - `DoRequest`, `DoResponse`
   - `GetModelList`, `GetChannelName`
4. Create `relay/channel/xxx/constants.go` with model list
5. Register in `GetAdaptor()` switch in `relay/relay_adaptor.go`
6. Add default model pricing in `setting/ratio_setting/model_ratio.go`
7. If provider supports `StreamOptions`, add to `streamSupportedChannels` in `relay/common/relay_info.go`

## Internationalization (i18n)

### Backend (`i18n/`)
- Library: `nicksnyder/go-i18n/v2` — Languages: en, zh

### Frontend (`web/src/i18n/`)
- Library: `i18next` + `react-i18next` + `i18next-browser-languagedetector`
- Languages: zh (fallback), en, fr, ru, ja, vi
- Translation files: `web/src/i18n/locales/{lang}.json` — flat JSON, keys are Chinese source strings
- Usage: `useTranslation()` hook, call `t('中文key')` in components

## Rules

### JSON Package — Use `common/json.go`

All JSON marshal/unmarshal MUST use wrapper functions in `common/json.go`:
- `common.Marshal`, `common.Unmarshal`, `common.UnmarshalJsonStr`, `common.DecodeJson`, `common.GetJsonType`

Do NOT directly call `encoding/json` marshal/unmarshal in business code. Type references like `json.RawMessage` are fine.

### Database Compatibility — SQLite, MySQL >= 5.7.8, PostgreSQL >= 9.6

All database code MUST work on all three databases simultaneously.

- Prefer GORM methods over raw SQL. Let GORM handle primary key generation.
- Column quoting differs: PostgreSQL `"column"` vs MySQL/SQLite `` `column` ``. Use `commonGroupCol`, `commonKeyCol` from `model/main.go` for reserved words.
- Boolean values differ: use `commonTrueVal`/`commonFalseVal`.
- Use `common.UsingPostgreSQL`, `common.UsingSQLite`, `common.UsingMySQL` flags for DB-specific branches.
- Forbidden without cross-DB fallback: `GROUP_CONCAT` without `STRING_AGG`, PostgreSQL-only operators (`@>`, `?`, `JSONB`), `ALTER COLUMN` in SQLite, DB-specific column types (use `TEXT` for JSON storage).
- Migrations must work on all three. For SQLite, use `ALTER TABLE ... ADD COLUMN` (see `model/main.go`).

### Frontend — Prefer Bun

Use `bun` as the package manager and script runner for `web/`.

### Protected Project Information — DO NOT Modify or Delete

All references, branding, metadata, and attributions related to the project name (new-api) and organization (QuantumNous) are strictly protected. Do not modify, delete, replace, or remove them under any circumstances — including README files, license headers, Go module paths, Docker image names, HTML meta tags, and comments.
