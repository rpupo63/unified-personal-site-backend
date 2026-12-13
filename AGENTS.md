# unified-personal-site-backend

Go (chi) API for pupo.codes — Supabase Postgres, email/social integrations. Prod on Racknerd as `api.pupo.codes:8080`.

## Commands

```bash
go run main.go                          # API server
go build ./...
./deploy-backend                        # deploy helper
```

## Architecture

- `api/` handlers · `database/` · `models/` · `services/` · `config/` · `cmd/` utilities
- Projects page data = `projects` + `project_tags` tables (`GET /projects`); in-progress = `type = 'In Progress'`. No Linear sync exists.
- Deploy: `~/Projects/DEPLOYMENT_SOP.md` (systemd + Caddy + Cloudflare)
- Secrets: `.env` (gitignored); see `.env.example`

## Where knowledge lives

- Sibling frontends live in separate git repos under `../frontend`, `../math-website`, `../project-and-blog-builder` (umbrella notes in `../AGENTS.md`).
- Durable facts → Memory MCP tags `user:beto`, `project:unified-personal-site-backend`
