<p align="center">
  <img src="docs/brand.svg" alt="call-ai — mobile-first AI chat project" width="100%">
</p>

<p align="center">
  <strong>A mobile-first place to build and explore AI conversations.</strong><br>
  Anthropic Claude · streaming replies · Markdown and code rendering
</p>

<p align="center">
  <code>React 19</code> &nbsp;·&nbsp; <code>TanStack Start</code> &nbsp;·&nbsp; <code>TypeScript</code> &nbsp;·&nbsp; <code>MIT</code>
</p>

> **Before production:** Convex conversation reads are currently not scoped to an owner. Do not enable Convex persistence for real or sensitive users until authentication and per-user authorization are implemented and tested. This is not an account-isolated multi-user chat.

`call-ai` is an evolving chat project, not a claim of a finished hosted product. The repository includes a responsive conversation interface, Claude integration, streaming responses, customizable system prompts, Markdown/code rendering, request validation, and dependency-free request-boundary tests.

## Start here

**Requirements:** Node.js 20.9+ and Anthropic API access. Convex and the Netlify CLI are optional.

```bash
git clone https://github.com/Augak/call-ai.git
cd call-ai
npm install
cp .env.example .env
npm run dev
```

Add `ANTHROPIC_API_KEY` to `.env`; the key must remain server-side (never use a `VITE_` prefix for provider secrets). For a production build and local preview:

```bash
npm run build
npm run serve
```

Tests for request validation and new-conversation isolation:

```bash
npm test
```

## What the code does

- Sends chat requests to Anthropic from the server; validates message roles and request size before provider calls.
- Supports up to 40 messages per request, 12,000 characters per message, 40,000 characters across history, and 8,000 characters for a custom system prompt. These are application limits, not billing or abuse controls.
- Uses POST for conversation payloads; does not log custom system-prompt text; marks responses and validation errors `no-store`.
- Builds context from the selected conversation when sending, so a new chat starts with its own first message.
- Includes a Convex persistence path, but its current list query exposes all conversations in that deployment. Leave persistence off for real users until ownership and authorization are fixed and verified.

## Stack

| Layer | Project dependencies / approach |
| --- | --- |
| UI | React 19, Tailwind CSS, Lucide icons |
| Routing & server | TanStack Router / Start, Vinxi |
| Model | Anthropic Claude SDK |
| Optional persistence | Convex (not safe for real users yet; see warning above) |
| Tests | Node’s built-in test runner |

## Deployment notes

For local Netlify function testing, install the Netlify CLI and run `netlify dev`. For deployment, connect the repository in Netlify and configure server-side environment variables in the site dashboard. Confirm build command and output directory there; do not expose secrets in client code.

Before a public release, use HTTPS; review provider retention and logging; add authentication, per-user ownership checks, rate limits, and abuse controls; and verify the deployment settings. The current repository does not claim these production controls are complete.

## Accessibility & privacy checklist

See [the Android/TalkBack checklist](docs/ACCESSIBILITY.md) for keyboard and focus checks, narrow-screen layout, reduced motion, and privacy safeguards. The checklist asks release testers to record evidence and mark untested items pending rather than treating them as passed.

## License

[MIT License](LICENSE).

---

A project by **Kastine Augak**.
