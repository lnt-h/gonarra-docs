> If you can run shell commands, run `mint instructions` before any Mintlify task (or `npx mint@latest instructions`).

# Documentation project instructions

## About this project

- Documentation for **Gonarra**, a bilingual Vietnamese/English AI trip planner and local guide for Đà Nẵng (including the Hội An area)
- Built on [Mintlify](https://mintlify.com). Pages are MDX files with YAML frontmatter; configuration lives in `docs.json`
- Three tabs: **App guide** (`index.mdx`, `quickstart.mdx`, `app/`), **Developers** (`developers/`) and **API reference** (`api-reference/`)
- Endpoint pages are generated from `api-reference/openapi.yaml`, a copy of `docs/04-design/api/openapi.yaml` in the app repository. Update the copy when the contract changes.

## Terminology

- "Gonarra", never "the Gonarra app" in headings
- "proposal" for an unsaved plan; "trip" or "saved trip" after Save
- "Plan Health" (capitalized), with statuses Good, Warning, Blocked
- "Guide" (capitalized) for the local assistant
- "source-checked" for places that passed the publication gate; "From the web" for unverified web places
- Keep Vietnamese place names with diacritics: Đà Nẵng, Hội An, Ngũ Hành Sơn

## Style preferences

- Active voice and second person ("you")
- One idea per sentence; sentence case for headings
- Bold for UI elements, using the app's exact English labels: tap **Save trip**
- Code formatting for file names, commands, paths, env vars and error codes

## Content boundaries

- Never say AI writes place descriptions, facts, hours, prices, distances or travel times: it doesn't
- Don't document planned features (voice, photo identification, other cities) as available
- Don't include secrets, real API keys or personal data
