---
noindex: true
---

# Documentation project instructions

## About this project

- This is the documentation site of MoleSignal, written in English and Simplified Chinese and machine-translated into seven more languages, built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter. English pages live in `en-US/` and Simplified Chinese pages in `zh-Hans/`; both are written by hand.
- Seven more languages are machine-translated: `zh-Hant/` from `zh-Hans/`, and `ja/`, `ko/`, `de/`, `es/`, `fr/`, `pt-BR/` from `en-US/`. Do not edit their pages, their navigation in `docs.json`, or `scripts/i18n/state/`: change the source page. When it lands on `main`, the Translate workflow (`.github/workflows/translate.yml`) runs `node scripts/i18n/translate.mjs` and commits the result; run it locally with `OPENAI_API_KEY` and `TRANSLATE_MODEL` set to see the result first. It translates only what is missing or changed since the last run (`--dry-run` counts it), deletes pages whose source is gone, rewrites anchors to the translated headings, and rebuilds the translated languages' navigation from the source's. The languages and the register each one is written in are in `scripts/i18n/languages.mjs`.
- Mintlify pairs pages across languages only when the folder is named after a language code it knows, and `en-US` is not one. A page without a link to its counterpart leaves the other language greyed out in the language switcher. Every page therefore carries a frontmatter link to its page in each other language, keyed by the language's code in `docs.json`: `"en_link": "/en-US/<path>"`, `"zh-Hans_link": "/zh-Hans/<path>"`, `"ja_link": "/ja/<path>"` and so on. Drop the `.mdx` extension and a trailing `/index`. Add the `en_link` / `zh-Hans_link` pair when adding a page pair; the translate script adds the rest to every page, and `node scripts/i18n/translate.mjs --links-only` rewrites them without calling a model.
- Navigation, branding, and the 404 page live in `docs.json`.
- `changelog.js` renders the Changelog page from GitHub releases. `style.css` and `sidebar-toggle.js` hold the site customizations.
- Diagrams are drawn with Excalidraw. `scripts/diagrams/build.mjs` holds one layout per diagram with its English and Simplified Chinese text, `scripts/diagrams/text/<lang>.json` holds the text of the other languages keyed by the English, and `node scripts/diagrams/build.mjs [key ...]` renders it to SVG files in `images/architecture/` with light and dark variants for each language, and to editable scenes in `diagrams/`. A string added to a diagram needs an entry in every `text/<lang>.json`, or the build stops. Every language shares one layout: look at each language's rendering and shorten a text that overflows its box, rather than moving boxes for one language. Do not use Mermaid, ASCII art, or hand-written SVG for a diagram. Give each image an `alt` in the language of its page that says what the diagram shows. The translate script points translated pages at their own language's images.
- For Mintlify product knowledge (components, configuration, writing standards), use the Mintlify skill (`npx skills add https://mintlify.com/docs`) or the Mintlify docs MCP server at `https://www.mintlify.com/docs/mcp`.

## Keep the facts verified

Documented behavior must match the product source. The source repository is a sibling checkout named `molesignal`.

- Configuration: `conf/config.toml` and `crates/core/settings/src/config/`. Defaults in the docs come from the sample file, and the description notes any built-in default that differs.
- Environment variables: the `MS_` prefix, then each level of the setting path in upper case, joined by single underscores. `[node].roles` is `MS_NODE_ROLES`, and `[meta_database].dsn` is `MS_META_DATABASE_DSN`.
- HTTP routes and error shapes: `bin/molesignal/src/api/http/routes/` and `crates/core/kernel/src/error.rs`.
- UI labels, menu paths, and Chinese UI terms: `web/src/i18n/en-us/` and `web/src/i18n/zh-cn/`, and the navigation in `web/src/product/ia.ts`.
- When the source is unclear, run the product and call the endpoint. Do not document a setting or an endpoint that has no effect, and mark a reserved setting as reserved.
- Never put real credentials, hostnames of private systems, or session identifiers in the docs. Use placeholders such as `<token>`.

## Terminology

Use one term per concept, in both languages. UI labels follow the product.

| English | Chinese | Notes |
|---|---|---|
| organization | 组织 | Boundary name in the API and in IAM. |
| workspace | 工作区 | The UI name of the selected organization. Use it in UI instructions. |
| stream | 数据流 | Always pair it with a stream type when naming one. |
| pipeline | 流水线 | |
| trace | 链路 | Use `trace` for identifiers such as `trace_id`. |
| span | Span | Keep the English term. |
| incident | 事件 | The alert and status page object. |
| on-call schedule | 值班排班 | UI label. |
| escalation policy | 升级策略 | UI label. |
| silence | 静默 | |
| service account | 服务账号 | |
| API Token, intake token | API Token, 接入 Token | Capital T in both languages; a UI label stays as the product writes it, such as **API tokens** in a menu path. Keep `Token`. 令牌桶 is the only place for 令牌. |
| provider (SSO, notification, model) | 服务商 | Identity provider (IdP) is 身份提供方. |
| intake (verb and noun) | 接入 | 采集器 for a collector. |
| datasource | 数据源 | The **Datasource** page. |
| data plane | 数据面 | |
| compactor, compaction | Compactor, 合并 | |
| synthetic monitoring | 拨测 | |
| Mole Agent | Mole Agent | Use the name for the product area and the assistant. |

Describe access with exact permission keys such as `streams.query`.

## Style preferences

- Use active voice and direct imperative sentences without first-, second-, or third-person personal pronouns.
- Keep sentences concise. One idea per sentence.
- Use sentence case for headings, page titles, and navigation groups.
- Bold UI elements: Click **Settings**. Write menu paths with an arrow: **Identity & Access → API tokens**.
- Use code formatting for file names, commands, paths, configuration keys, environment variables, and code references.
- Prefer a table for a list of settings, endpoints, or limits that have several attributes.
- Put shell commands in their own fenced block with the language `bash`. One command per block when a reader is expected to run it.
- Keep English and Simplified Chinese pages in parity. A page, a section, and a navigation entry exist in both languages in the same change. The Translate workflow brings the translated languages along once the change lands on `main`.

## Content boundaries

- Document the open source edition: Apache License 2.0, PostgreSQL as the only metadata database, the embedded JavaScript and VRL runtimes, RustFS as the sandbox object store, and the standalone deployment as the supported topology.
- Describe the role-split deployment with the router as the entry point of the full API, and state its limits next to it.
- The **Enterprise & Cloud** tab lists one page per capability under **Capabilities**. Show which editions offer a capability with topic tags in the sidebar, like GitHub repository topics. Set `tag: "enterprise cloud"` in the frontmatter when both editions offer the capability, and `tag: "enterprise"` or `tag: "cloud"` when only one does. Keep the order `enterprise cloud` and the same value in both languages. `style.css` draws each word as a separate chip. Write a capability page as available in the editions its tags name, whether or not it has shipped: no `<Warning>` about its status, and no "planned", "in design", "not available yet", or "at release" wording in either language.
- Do not document internal source layout, internal module names, or development-only switches.

## Validation

Run these checks before publishing:

```bash
mint validate
mint broken-links --check-anchors
mint a11y
```
