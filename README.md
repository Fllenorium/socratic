# Socratic

**An AI debate partner that challenges your beliefs using the Socratic method.**

Socratic is a single-user web app for examining your own thinking. You submit a belief, principle, or thesis, and an AI interlocutor — powered by Anthropic's Claude — questions your assumptions one probe at a time until the idea either holds up under scrutiny or reveals the unexamined assumptions underneath it.

It is built on a simple premise: *a beautiful sentence is not a sound argument.* The AI never lectures and never moralizes. It asks the single sharpest question it can, holds you to your answer, and refuses to be seduced by eloquence.

![Socratic passcode screen](docs/screenshots/login.jpg)

![Socratic debate interface](docs/screenshots/debate.png)

---

## What it does

- **Debate your ideas.** Type a claim and get back one probing Socratic question. The conversation continues, streamed in real time, until the idea has been thoroughly examined.
- **One question at a time.** The AI is deliberately constrained to a single, well-placed probe per turn — more thinking comes from one sharp question than five scattered ones.
- **Structured session summaries.** End a session and the AI produces a closing summary: the belief examined, what held up, what was exposed, and the one live question worth sitting with.
- **Persistent history.** Every debate is saved. Titles are auto-generated from your opening claim, and you can revisit or delete past conversations from the sidebar.
- **Insights dashboard.** Across all your debates, the app uses Claude to surface patterns — beliefs that were challenged hardest, recurring themes, and moments where your position visibly shifted.
- **Passcode-gated.** A single server-side passcode protects the whole app. The passcode itself never reaches the client.

## How it works

1. Start a new debate by entering a belief.
2. The AI responds with a single probing Socratic question.
3. You defend, refine, or reconsider — the conversation continues.
4. Type `/end` to get a structured summary of what survived examination and what didn't.
5. Review past debates and cross-cutting insights from the sidebar.

## The interlocutor

The heart of Socratic is its system prompt, which defines an interlocutor that:

- Asks exactly **one question per response** — always.
- Is **firm but fair** — acknowledges what holds up in a sentence, then moves to the next weak point.
- **Never moralizes** — it examines your reasoning, not your choices, and has no agenda about the conclusions you reach.
- **Holds the question** when you get defensive rather than rescuing you.
- Draws on thinkers like Munger, Taleb, Popper, Nietzsche, and the Stoics to probe business, philosophy, and personal-belief claims.

The prompt shipped in this repo is written for a specific person. **To make it yours, edit [`lib/anthropic.ts`](lib/anthropic.ts)** — replace the `SYSTEM_PROMPT` with your own persona, thinking traps to watch for, and domains to probe.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| AI | Anthropic Claude API (streaming via Server-Sent Events) |
| Database | PostgreSQL via Prisma ORM |
| Styling | Tailwind CSS 4 + shadcn/ui |
| Package manager | pnpm |
| Deployment | Railway (Docker) |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20+
- [pnpm](https://pnpm.io/)
- A PostgreSQL database (local, or hosted e.g. on Railway/Neon/Supabase)
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
# 1. Install dependencies
pnpm install

# 2. Create your env file and fill in the values
cp .env.example .env.local

# 3. Apply the database schema
pnpm prisma migrate deploy

# 4. Start the dev server
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000) and enter your passcode.

### Environment variables

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Your Anthropic API key |
| `DATABASE_URL` | PostgreSQL connection string |
| `PASSCODE` | The passcode required to access the app |

## Project structure

```
app/
  layout.tsx              Root layout, wrapped in the passcode gate
  debate/                 New debate + individual conversation views
  insights/               Insights dashboard
  api/
    chat/                 Streams the Claude response, saves messages, auto-titles
    conversations/        List / create / fetch / delete debates
    insights/             Computes and returns insights
    verify-passcode/      Server-side passcode check
components/
  examined/               App-specific UI (ChatWindow, Sidebar, InputBar, ...)
  ui/                     shadcn/ui primitives
hooks/                    Streaming chat + conversation CRUD hooks
lib/
  anthropic.ts            Claude client, model, and the SYSTEM_PROMPT (customize here)
  insights.ts             Insight computation
  prisma.ts               Prisma client singleton
prisma/                   Database schema and migrations
```

## Data model

Three tables (see [`prisma/schema.prisma`](prisma/schema.prisma)):

- **Conversation** — a single debate, with an auto-generated title, optional summary, and topic tags.
- **Message** — user and assistant turns, ordered, cascade-deleted with their conversation.
- **InsightsCache** — computed insights, cached so the dashboard stays fast.

## Deployment

The included [`Dockerfile`](Dockerfile) builds a production image and is set up for Railway, but works on any container host. Set the three environment variables in your platform, point `DATABASE_URL` at your Postgres instance, and the build runs `prisma generate && next build`.

## Design philosophy

Socratic aims for a warm, minimal, journal-like feel — typography is the product. Generous font sizes, comfortable line height, a warm cream palette, sidebar on the left and chat on the right. The intent is a space that feels calm enough to think honestly in.

## License

MIT
