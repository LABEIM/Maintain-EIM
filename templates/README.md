# Starter Templates for New Projects

This directory provides standardized starter files and templates for new repositories created in the EIM Research Laboratory.

---

## Files Included

| File | Purpose | When to Use |
| :--- | :--- | :--- |
| [`README.template.md`](README.template.md) | Standardized Project README | Base README template for every new project / repository. |
| [`AGENTS.template.md`](AGENTS.template.md) | AI Agent Guidelines & Workflow | Standardized rules, architecture, and operational guidelines for AI coding agents. |
| [`CLAUDE.template.md`](CLAUDE.template.md) | Claude Code Guidelines & Overrides | Claude Code operational rules, worktrees, scratch directories, and task path overrides. |
| [`GEMINI.template.md`](GEMINI.template.md) | Gemini & Antigravity Instructions Pointer | Pointer instructing Gemini CLI / Antigravity to adhere to `AGENTS.md`. |
| [`CODE_OF_CONDUCT.template.md`](CODE_OF_CONDUCT.template.md) | Contributor Code of Conduct | Standardized community pledge and enforcement rules for contributors. |
| [`CONTRIBUTING.template.md`](CONTRIBUTING.template.md) | Contributing Guidelines | Standardized contribution workflows, git branching, commit standards, and PR lifecycle. |
| [`SECURITY.template.md`](SECURITY.template.md) | Security Policy | Standardized vulnerability reporting, disclosure SLOs, and CVD practices. |
| [`robots.template.txt`](robots.template.txt) | Search & AI Crawler Rules | Crawler guidance for Google, Bing, GPTBot, ClaudeBot, and sitemap reference. |
| [`sitemap.template.xml`](sitemap.template.xml) | XML Sitemap | Standardized bilingual XML sitemap for SEO discovery and canonical URLs. |
| [`llms.template.txt`](llms.template.txt) | LLM / AI Summary | Standard markdown document providing AI coding assistants structured project context. |
| [`llms-full.template.txt`](llms-full.template.txt) | Comprehensive LLM Context | Extended technical specifications, architecture diagrams, and full context for AI agents. |
| [`security.template.txt`](security.template.txt) | RFC 9116 Security Disclosure | Canonical `.well-known/security.txt` file for vulnerability contact declarations. |
| [`manifest.template.webmanifest`](manifest.template.webmanifest) | Web App Manifest | PWA manifest defining project branding, theme colors, and icons. |
| [`.editorconfig.template`](.editorconfig.template) | EditorConfig Code Style Rules | Standardized cross-editor formatting rules (indentation, line endings, trim trailing whitespace). |
| [`LICENSE.MIT`](LICENSE.MIT) | Open Source MIT License | For open-source tools, public templates, and reusable libraries. |
| [`LICENSE.ALL-RIGHTS-RESERVED`](LICENSE.ALL-RIGHTS-RESERVED) | Proprietary / Internal License | For proprietary lab web apps, internal services, and confidential research portals. |

---

## Placeholder Convention

Every fill-in value in these templates is written as `[UPPER_SNAKE_CASE]` — an all-caps token containing at least one underscore. Use `[REPOSITORY_NAME]`, never `[Repository Name]`, `[REPOSITORY-NAME]`, or `[REPOSITORY_NAME / example]`.

- **No example text inside the brackets.** Examples live beside the token, so one search-and-replace finishes the file. `[MAIN_BRANCH]` is replaceable everywhere it appears; `[MAIN_BRANCH / main]` is not, because a search for `[MAIN_BRANCH]` would skip it.
- **One token per concept.** The project title is always `[PROJECT_NAME]` and the governance contact is always `[CONTACT_EMAIL]`, in every file.
- **`[e.g. ...]` blocks are guidance, not placeholders.** Rewrite or delete them; they describe what to put there.
- **Placeholders inside links** sit in the `href`, while the visible label keeps the laboratory default. Update the label too if you change the default.
- **Leave the `> [!NOTE] Instructions for New Projects` blocks in place until the end**, then delete them in step 10.

The convention is grep-able, so leftovers are easy to detect. The pattern below matches the tokens and nothing else — ordinary markdown link text such as `[LICENSE](LICENSE)` or `[Security Policy](SECURITY.md)` never matches, because it contains no all-caps underscore token:

```bash
grep -rnE '\[[A-Z][A-Z0-9]*(_[A-Z0-9]+)+\]' .
```

---

## Placeholder Reference

| Placeholder | Meaning | Example | Used In |
| :--- | :--- | :--- | :--- |
| `[PROJECT_NAME]` | Project, service, or portal title | `Smart Campus IoT` | All templates |
| `[PROJECT_DESCRIPTION]` | One or two sentence summary | `Campus-wide IoT monitoring portal` | `README`, `llms`, `llms-full`, `manifest` |
| `[PROJECT_OVERVIEW]` | Multi-paragraph project overview | — | `README`, `llms-full` |
| `[REPOSITORY_NAME]` | GitHub repository slug | `smart-campus-web` | `README`, `CONTRIBUTING`, `SECURITY`, `llms`, `llms-full`, `security.txt` |
| `[YOUR_DOMAIN]` | Public hostname, no scheme | `smart-campus.eimlab.org` | `README`, `robots`, `sitemap`, `llms`, `llms-full`, `security.txt` |
| `[ORGANIZATION_NAME]` | Owning organization display name | `Enterprise Infrastructure Management (EIM) Research Laboratory` | `CODE_OF_CONDUCT`, `CONTRIBUTING`, `SECURITY` |
| `[ORGANIZATION_WEBSITE]` | Organization site, no scheme | `eimlab.org` | `CODE_OF_CONDUCT`, `SECURITY` |
| `[CONTACT_EMAIL]` | Governance and security contact address | `lab@eimlab.org` | `README`, `CONTRIBUTING`, `SECURITY`, `security.txt` |
| `[COPYRIGHT_YEAR]` | Copyright year | `2026` | `LICENSE.MIT`, `LICENSE.ALL-RIGHTS-RESERVED`, `README` |
| `[MAIN_BRANCH]` | Default branch name | `main` | `CONTRIBUTING`, `SECURITY` |
| `[INSTALL_COMMAND]` | Dependency install command | `npm install` | `CONTRIBUTING` |
| `[DEV_SERVER_COMMAND]` | Local dev server command | `npm run dev` | `CONTRIBUTING` |
| `[BUILD_COMMAND]` | Production build command | `npm run build` | `AGENTS`, `CONTRIBUTING` |
| `[LINT_COMMAND]` | Lint and type-check command | `npm run lint` | `AGENTS`, `CONTRIBUTING` |
| `[TEST_COMMAND]` | Test suite command | `npm test` | `AGENTS`, `CONTRIBUTING` |
| `[DEV_SERVER_PORT]` | Local dev server port | `3000` | `AGENTS` |
| `[FRAMEWORK_CONFIG]` | Framework configuration file | `next.config.ts` | `AGENTS` |
| `[CONFIG_FILE]` | Main application configuration file | `config.js` | `AGENTS` |
| `[CORE_ENTRY_POINT]` | Core entry point or routing root | `src/app/` | `AGENTS` |
| `[DATA_MODELS_SCHEMA]` | Schema, validation, or content model location | `prisma/schema.prisma` | `AGENTS` |
| `[TYPES_FILE]` | Shared type and interface file | `src/types/index.ts` | `AGENTS` |
| `[PROJECT_PATH]` | Absolute workspace path used for `_artifacts/` | `/home/you/projects/repo` | `CLAUDE` |
| `[SHORT_NAME]` | PWA short name | `EIM Hub` | `manifest` |
| `[TARGET_LAUNCH_DATE]` | Target launch date or quarter | `Q3 2026` | `README` |
| `[STABLE_RELEASE_TAG]` | Actively supported release line | `v1.x` | `SECURITY` |
| `[PREVIOUS_MAJOR_VERSION]` | Version boundary that is end-of-life | `v1.0.0` | `SECURITY` |
| `[LASTMOD_DATE]` | Sitemap `lastmod` in ISO 8601 date form | `2026-08-20` | `sitemap` |
| `[EXPIRES_ISO8601]` | RFC 9116 expiry, ISO 8601 with timezone | `2027-12-31T23:59:59.000Z` | `security.txt` |

---

## How to Setup for a New Project Repository

When creating a new repository using **Use this template**:

### 1. Remove Central Hub Files & Initialize Web Framework
> [!NOTE]
> In EIM's centralized edge gateway architecture, the **Coming Soon** landing page is handled centrally by the Cloudflare Edge Worker (`eim-edge-router`) from `maintenance-eim.pages.dev`. New project repositories contain only their actual application code and governance files.

Remove the centralized hub files and initialize your application framework:
```bash
# 1. Remove Central Hub static files & configuration
rm -rf index.html config.js css tailwind.config.js SETUP.md robots.txt sitemap.xml manifest.webmanifest llms.txt llms-full.txt .well-known

# 2. Scaffold your web framework (or copy your application code)
# Example A (Vite): npm create vite@latest . -- --template react-ts
# Example B (Next.js): npx create-next-app@latest .
# Example C (Astro): npm create astro@latest .
```

---

### 2. Apply Project README
Copy [`README.template.md`](README.template.md) to replace the root `README.md`:
```bash
cp templates/README.template.md README.md
```
Open `README.md` and fill in:
- `[PROJECT_NAME]`, `[PROJECT_DESCRIPTION]`, `[PROJECT_OVERVIEW]`, `[TARGET_LAUNCH_DATE]`
- `[REPOSITORY_NAME]`, `[YOUR_DOMAIN]`, `[CONTACT_EMAIL]`, `[COPYRIGHT_YEAR]`
- Select either **Option A (MIT)** or **Option B (All Rights Reserved)** for badges and license info, and comment out the option you did not choose.

---

### 3. Apply Agent Workflow Guidelines (AGENTS, CLAUDE & GEMINI)
Copy [`AGENTS.template.md`](AGENTS.template.md), [`CLAUDE.template.md`](CLAUDE.template.md), and [`GEMINI.template.md`](GEMINI.template.md) to the root directory:
```bash
cp templates/AGENTS.template.md AGENTS.md
cp templates/CLAUDE.template.md CLAUDE.md
cp templates/GEMINI.template.md GEMINI.md
```
Open `AGENTS.md` and configure:
- `[PROJECT_NAME]`
- `[BUILD_COMMAND]`, `[LINT_COMMAND]`, `[TEST_COMMAND]`, `[DEV_SERVER_PORT]`
- `[FRAMEWORK_CONFIG]`, `[CONFIG_FILE]`, `[CORE_ENTRY_POINT]`, `[DATA_MODELS_SCHEMA]`, `[TYPES_FILE]`
- Framework & Tech Stack in Section 2 (e.g. Next.js, Astro, Vite, Fastify, etc.)
- Directory layout and component roles

Open `CLAUDE.md` and configure:
- `[PROJECT_PATH]` (e.g. your workspace absolute path for `_artifacts/`)

---

### 4. Choose and Apply Project License

#### Option A: MIT License (Open Source Projects)
```bash
cp templates/LICENSE.MIT LICENSE
```
Replace `[COPYRIGHT_YEAR]` with the current year (e.g. `2026`).

#### Option B: All Rights Reserved (Proprietary / Internal Lab Systems)
```bash
cp templates/LICENSE.ALL-RIGHTS-RESERVED LICENSE
```
Replace `[COPYRIGHT_YEAR]` with the current year (e.g. `2026`).

---

### 5. Apply Contributor Code of Conduct
Copy [`CODE_OF_CONDUCT.template.md`](CODE_OF_CONDUCT.template.md) to the root directory:
```bash
cp templates/CODE_OF_CONDUCT.template.md CODE_OF_CONDUCT.md
```
Open `CODE_OF_CONDUCT.md` and configure:
- `[PROJECT_NAME]` (e.g. `Smart Campus IoT`)
- `[ORGANIZATION_NAME]` (default: `Enterprise Infrastructure Management (EIM) Research Laboratory`)
- `[CONTACT_EMAIL]` (default: `lab@eimlab.org`)
- `[ORGANIZATION_WEBSITE]` (default: `eimlab.org`)

---

### 6. Apply Contributing Guidelines
Copy [`CONTRIBUTING.template.md`](CONTRIBUTING.template.md) to the root directory:
```bash
cp templates/CONTRIBUTING.template.md CONTRIBUTING.md
```
Open `CONTRIBUTING.md` and configure:
- `[PROJECT_NAME]`, `[ORGANIZATION_NAME]`
- `[REPOSITORY_NAME]` (e.g. `smart-campus-web`), `[MAIN_BRANCH]` (default: `main`)
- `[INSTALL_COMMAND]`, `[DEV_SERVER_COMMAND]`, `[BUILD_COMMAND]`, `[LINT_COMMAND]`, `[TEST_COMMAND]`
- `[CONTACT_EMAIL]` (default: `lab@eimlab.org`)
- Under **Intellectual Property & Licensing**, uncomment **Option A** (for MIT projects) or **Option B** (for All Rights Reserved projects) matching your chosen `LICENSE`.

---

### 7. Apply Security Policy
Copy [`SECURITY.template.md`](SECURITY.template.md) to the root directory:
```bash
cp templates/SECURITY.template.md SECURITY.md
```
Open `SECURITY.md` and configure:
- `[PROJECT_NAME]`, `[ORGANIZATION_NAME]`, `[ORGANIZATION_WEBSITE]`
- `[REPOSITORY_NAME]` (e.g. `smart-campus-web`)
- `[MAIN_BRANCH]` (default: `main`)
- `[STABLE_RELEASE_TAG]` (e.g. `v1.x`), `[PREVIOUS_MAJOR_VERSION]` (e.g. `v1.0.0`)
- `[CONTACT_EMAIL]` (default: `lab@eimlab.org`)

---

### 8. Apply Web Discovery, SEO & AI Standards
For web apps and public-facing services, copy the standard discovery and metadata templates into your public/static root (or `public/` folder):

```bash
# Create public and public/.well-known Directory
mkdir -p public/.well-known

# Web search and AI bot directives
cp templates/robots.template.txt public/robots.txt

# Canonical XML sitemap
cp templates/sitemap.template.xml public/sitemap.xml

# AI coding assistants & agent context
cp templates/llms.template.txt public/llms.txt
cp templates/llms-full.template.txt public/llms-full.txt

# RFC 9116 security declaration
cp templates/security.template.txt public/.well-known/security.txt

# Progressive Web App manifest
cp templates/manifest.template.webmanifest public/manifest.webmanifest
```

Configure placeholders to match your project:

| File | Placeholders |
| :--- | :--- |
| `public/robots.txt` | `[PROJECT_NAME]`, `[YOUR_DOMAIN]` |
| `public/sitemap.xml` | `[YOUR_DOMAIN]`, `[LASTMOD_DATE]` |
| `public/llms.txt` | `[PROJECT_NAME]`, `[PROJECT_DESCRIPTION]`, `[REPOSITORY_NAME]`, `[YOUR_DOMAIN]`, `[CONTACT_EMAIL]` |
| `public/llms-full.txt` | Same as `llms.txt`, plus `[PROJECT_OVERVIEW]` |
| `public/.well-known/security.txt` | `[PROJECT_NAME]`, `[REPOSITORY_NAME]`, `[YOUR_DOMAIN]`, `[CONTACT_EMAIL]`, `[EXPIRES_ISO8601]` |
| `public/manifest.webmanifest` | `[PROJECT_NAME]`, `[SHORT_NAME]`, `[PROJECT_DESCRIPTION]` |

---

### 9. Apply EditorConfig Code Style Rules
Copy [`.editorconfig.template`](.editorconfig.template) to standardize indentation, line endings, and whitespace across team editors:

```bash
cp templates/.editorconfig.template .editorconfig
```

---

### 10. Remove Template Instructions
Once every placeholder is filled in, delete the guidance that only exists for the person bootstrapping the project:

1. The `> [!NOTE] **Instructions for New Projects:**` blocks at the top of `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, and `SECURITY.md`.
2. The `<!-- INSTRUCTIONS FOR NEW PROJECTS: ... -->` comments at the top of `AGENTS.md` and `CLAUDE.md`.
3. Any remaining `[e.g. ...]` guidance in `AGENTS.md` Section 2 and `CONTRIBUTING.md`.

---

### 11. Verify No Placeholders Remain
Run from the repository root before the first commit:

```bash
grep -rnE '\[[A-Z][A-Z0-9]*(_[A-Z0-9]+)+\]' . --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=templates
```

No output means every token from the [Placeholder Reference](#placeholder-reference) has been replaced. If a match is intentional (for example a documentation example inside a project doc), rewrite it so the token is not all-caps, since the check relies on that shape.

---

### 12. Clean Up Starter Templates Directory (Optional)
Once all starter files and guidelines have been copied to their final locations, you can remove the `templates/` folder to keep the repository root clean:
```bash
rm -rf templates
```
Keep a copy of [`Placeholder Reference`](#placeholder-reference) somewhere in your own documentation first if you plan to add templates later.
