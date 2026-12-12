<p align="center">
  <img src="images/hero-light.svg" alt="Gonarra" width="720" />
</p>

<h1 align="center">Gonarra documentation</h1>

<p align="center">
  Docs for <strong>Gonarra</strong>, a bilingual Vietnamese/English AI trip planner and local guide for Đà Nẵng and the Hội An area.
</p>

<p align="center">
  <img alt="Built with Mintlify" src="https://img.shields.io/badge/built%20with-Mintlify-0B7A75?style=flat-square" />
  <img alt="API" src="https://img.shields.io/badge/API-v1.0.5-0B3045?style=flat-square" />
  <img alt="Languages" src="https://img.shields.io/badge/app-Ti%E1%BA%BFng%20Vi%E1%BB%87t%20%C2%B7%20English-F1BE49?style=flat-square" />
</p>

---

## What's inside

| Tab | Path | For |
|-----|------|-----|
| 📱 **App guide** | `index.mdx`, `quickstart.mdx`, `app/` | Travellers: exploring, planning, saving trips, the Guide, account |
| 🛠️ **Developers** | `developers/` | Local setup, architecture, pipelines, CLI, testing, deployment |
| 🔌 **API reference** | `api-reference/` | Concepts, plus endpoint pages generated from `openapi.yaml` |

Site settings, navigation and theme live in `docs.json`. Brand styles are in `style.css`.

## Preview locally

```bash
npm i -g mint
mint dev
```

Then open <http://localhost:3000>.

## Before you push

```bash
mint validate       # build and schema check
mint broken-links   # internal links
```

## Publish

1. Sign in to the [Mintlify dashboard](https://dashboard.mintlify.com)
2. Install the Mintlify GitHub app and connect this repository
3. Every push to `main` deploys automatically

## Keep the API reference in sync

`api-reference/openapi.yaml` is a copy of `docs/04-design/api/openapi.yaml` from the app repository. Copy it again whenever the contract changes, then run `mint validate`.

## Writing guidelines

See [`AGENTS.md`](AGENTS.md) for terminology, style and content boundaries.
