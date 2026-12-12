# Gonarra documentation

Documentation site for **Gonarra**, a bilingual Vietnamese/English AI trip planner and local guide for Đà Nẵng and the Hội An area. Built with [Mintlify](https://mintlify.com).

## Structure

| Path | Content |
|------|---------|
| `index.mdx`, `quickstart.mdx`, `app/` | App guide for travellers |
| `developers/` | Local setup, architecture, pipelines, operations |
| `api-reference/` | API concepts; endpoint pages are generated from `openapi.yaml` |
| `docs.json` | Navigation, theme and site settings |

## Preview locally

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000`.

## Check before you push

```bash
mint broken-links
mint validate
```

## Publish

Install the Mintlify GitHub app from the [dashboard](https://dashboard.mintlify.com) and connect this repository. Changes on the default branch deploy automatically.

## Update the API reference

`api-reference/openapi.yaml` is a copy of `docs/04-design/api/openapi.yaml` from the app repository. Copy it again when the contract changes.
