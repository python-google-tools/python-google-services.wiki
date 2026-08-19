# python-google-services

Reusable, framework-agnostic **Google API service utilities for Python** —
authentication and authorized service clients (Sheets, Drive), with nothing
app-specific mixed in.

This library is designed to be consumed as a **git submodule** by higher-level
tools (for example, [`gspreadctl`](https://github.com/ThanuMahee12)). It stays
**stateless and app-agnostic**: no caching, no persistence, no CLI — it knows
only about Google.

---

## ✨ What it provides

- **Auth** — build authorized credentials from either a **service account key**
  or an **OAuth user-consent** flow.
- **Scopes** — centralized scope configuration via env var or `config/env.toml`.
- **Service clients** — factory helpers returning authorized Google API clients.

## 🚀 Quick start

Add it to your project as a submodule:

```bash
git submodule add git@github.com:ThanuMahee12/python-google-services.git lib/googlepy
git submodule update --init --recursive
```

Configure scopes (env var):

```bash
GOOGLE_SCOPES=https://www.googleapis.com/auth/spreadsheets,https://www.googleapis.com/auth/drive
```

Use it:

```python
from googlepy.auth.auth import get_scopes

scopes = get_scopes()
```

## 📚 Documentation

| Page | Contents |
|------|----------|
| **[Home](Home)** | Overview and index (this page) |
| **[Authentication](Authentication)** | Service account vs OAuth, obtaining credentials |
| **[Configuration](Configuration)** | Scopes (env var / `env.toml`), secret file |
| **[API Reference](API-Reference)** | Public modules & functions with examples |

> These pages are still being filled in. The wiki is kept **in lockstep with the
> code** — see the repo's `CLAUDE.md` for the contribution rule that enforces it.

## 🧭 Design principles

- **Stateless** — no SQLite, no local caches, no CLI.
- **Both auth modes** — service-account keys *and* OAuth user-consent.
- **Config-driven scopes** — never hardcoded at call sites.
- **Return, don't decide** — functions return authorized clients; callers choose
  how to use them.

## 📄 License

MIT
