# portfolio-v2

Source of [collinsnyagaka.com](https://collinsnyagaka.com): an evidence-first portfolio for Collins
Nyagaka, AI & Machine Learning Engineer, Nairobi.

Every metric on the site carries its dataset or split, a caveat and a link to the evidence, or it is
labelled "Private work". Content lives in MDX in this repo; there is no database, CMS or admin.

## Quick start

Requirements: Node.js 24 or later (see `.nvmrc`). For the Python demo tests, also
[`uv`](https://docs.astral.sh/uv/).

```bash
npm ci
npx playwright install chromium   # once, for end-to-end tests
npm run dev
```

`npm run dev` validates the content and builds the content index first. Locally, the demo pages show
their recorded example, because the Python functions run only on Vercel.

### Environment variables

None are needed to run the site locally. Optional features switch on when their keys are set (for
example in Vercel project settings):

- **Contact form:** `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`, `RESEND_API_KEY`,
  `CONTACT_FROM_EMAIL`.
- **Shared rate limits:** `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or the Vercel
  Marketplace pair `KV_REST_API_URL` / `KV_REST_API_TOKEN`). Without them, an in-process window is used.

The full list, including the assistant's settings, is in
[`documentation/variables.md`](documentation/variables.md). Never commit `.env*` files; only
`NEXT_PUBLIC_TURNSTILE_SITE_KEY` is meant to be public.

## What's on the site

- **Work:** case studies and an index of projects at `/work`.
- **Live demos:** sandboxed ML demos at `/demos` (ML systems search and fraud scoring), served by Python
  Vercel Functions. No paid model is called by any demo.
- **Notes:** short technical write-ups at `/notes`.
- **About, CV and contact:** `/about`, `/cv` and `/contact` (the contact form switches on only when its
  keys are configured).
- **Portfolio assistant:** answers questions about the work from a public, build-time corpus, with a
  daily spend cap and an instant kill switch.

## Stack

| Area      | Tools                                                                            |
| --------- | -------------------------------------------------------------------------------- |
| App       | Next.js 16 (App Router), React 19, TypeScript (strict), Tailwind CSS 4           |
| Content   | MDX compiled at build time, validated with Zod                                   |
| Demos     | Python 3.13 Vercel Functions (`api/`), NumPy, LightGBM text model read in Python |
| Assistant | OpenRouter (single pinned model), Upstash Redis for budget and kill switch       |
| Contact   | Cloudflare Turnstile, Resend, Upstash rate limits (all over REST)                |
| Security  | Per-request nonce CSP (`proxy.ts`), gitleaks pre-commit hook                     |
| Testing   | Vitest, Playwright + axe, pytest, Lighthouse CI                                  |
| Hosting   | Vercel, with Vercel Analytics (cookieless)                                       |

Exact versions are pinned in `package.json`, `requirements.txt`, `.nvmrc` and `.python-version`.

## Scripts

| Task                                             | Command                       |
| ------------------------------------------------ | ----------------------------- |
| Dev server                                       | `npm run dev`                 |
| Lint, typecheck, format check and unit tests     | `npm run check`               |
| Production build / start                         | `npm run build` / `npm start` |
| End-to-end and accessibility tests (after build) | `npm run e2e`                 |
| Lighthouse (after build)                         | `npm run lhci`                |
| Validate content and rebuild the index           | `npm run content`             |
| Check links and evidence URLs (network)          | `npm run links`               |
| Python demo-function tests                       | `npm run test:py`             |
| Smoke tests against the live site                | `npm run smoke`               |

Before opening a pull request, run `npm run check`, then `npm run build` and `npm run e2e`. Every
script is described in [`AGENTS.md`](AGENTS.md#commands).

## Project layout

```
app/            Next.js routes and API handlers (contact, assistant)
components/     UI components
content/        Site data, Zod schema, case studies and notes (MDX)
lib/            Shared code: CSP builder, SEO, rate limits, assistant
api/            Python Vercel Functions for the demos
scripts/        Content, corpus, link and bundle checks
tests/          unit (Vitest), e2e (Playwright), python (pytest), smoke, eval
docs/           Planning documents: PRD, TRD, app flow, UI/UX brief, schema, plan, security
documentation/  Shipping audit maps: architecture, flows, variables, SEO, tests and more
design/         Home-page scroll design brief
```

## Documentation

- Planning documents and decision log: [`docs/`](docs/00-README.md)
- Security controls: [`docs/07-SECURITY.md`](docs/07-SECURITY.md)
- Home-page scroll design: [`design/scrollcraft/builds/portfolio-home/BRIEF.md`](design/scrollcraft/builds/portfolio-home/BRIEF.md)
- Working instructions for people and coding agents: [`AGENTS.md`](AGENTS.md)

## Contributing

Work on a branch and open a pull request; `main` is not pushed to directly. Use semantic commit
messages (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`). CI runs gitleaks, content
validation, lint, typecheck, format, unit tests, link checks, build, end-to-end tests and Lighthouse.

## Contact

[collinsnyagaka.com](https://collinsnyagaka.com) ·
[LinkedIn](https://www.linkedin.com/in/collinsnyagaka001) ·
[GitHub](https://github.com/CollinsNyatundo)
