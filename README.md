# IdeaGen Pro: AI Business Idea Generator

IdeaGen Pro is a subscription SaaS app that generates fresh business ideas for the AI agent economy. Signed-in subscribers pick an industry, click a button, and watch a structured, Markdown-formatted business idea stream in from an OpenAI model. Every idea is saved to their account so they can browse it again later.

## Features

- **AI-generated business ideas.** Each request asks OpenAI's `gpt-5-nano` for a new business idea for AI agents, formatted with headings, sub-headings and bullet points.
- **Live streaming.** The idea is streamed to the browser over Server-Sent Events and rendered as it arrives with `react-markdown` (GitHub-flavored Markdown and line breaks supported).
- **Industry categories.** A dropdown lets users tailor the idea to one of 21 industries (LinkedIn's top-level industry groups plus Travel and Tourism), or leave it on "Any category" for a broader idea. Categories live in Supabase and are looked up server-side by id, so only known categories can reach the prompt.
- **Saved idea history.** Finished ideas are stored in Supabase with the user, model and category. A "Your ideas" sidebar lists the user's own ideas, newest first, 10 per page, and clicking one opens it in full.
- **Authentication.** Sign-in and user management are handled by Clerk. Every API call must carry a valid Clerk session JWT, and users can only ever see their own ideas.
- **Subscription billing.** The generator is gated behind a `premium_subscription` plan in Clerk Billing ($12/month on the landing page). Non-subscribers see a pricing table instead, and the API independently checks the plan claim in the JWT and returns 403 without it.
- **Landing page.** A marketing page with a hero section, pricing preview and sign-in / "Go to App" calls to action.
- **Light and dark mode** styling with Tailwind CSS.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (Pages Router), React 19, TypeScript, Tailwind CSS v4 |
| Backend | FastAPI (Python) running as a Vercel serverless function |
| AI | OpenAI Chat Completions API (`gpt-5-nano`, streaming) |
| Auth and billing | Clerk (`@clerk/nextjs`, `fastapi-clerk-auth`, Clerk Billing) |
| Database | Supabase (Postgres via the REST API) |
| Hosting | Vercel |

## Project structure

```
pages/
  index.tsx        Landing page (hero, pricing preview, sign in)
  product.tsx      The generator: category picker, streamed idea, "Your ideas" sidebar, pricing table fallback
  _app.tsx         ClerkProvider and global styles
api/
  index.py         FastAPI app: /api, /api/ideas, /api/categories
supabase/
  categories.sql   Creates and seeds the categories table, adds ideas.category
styles/globals.css Tailwind setup and Markdown styling
vercel.json        Routes /api/ideas and /api/categories to the Python function
next.config.ts     Dev-only proxy of /api/* to a local uvicorn server
```

## API

All endpoints require `Authorization: Bearer <Clerk session JWT>`.

| Endpoint | Description |
| --- | --- |
| `GET /api?category_id=N` | Streams a new idea as SSE (each chunk is a JSON-encoded string). Requires the `premium_subscription` plan. `category_id` is optional. The finished idea is saved to Supabase. |
| `GET /api/ideas?page=N` | Returns one page of the signed-in user's saved ideas: `{ ideas, total, page, page_size }`. |
| `GET /api/categories` | Returns the category list: `[{ category_id, name }, ...]`. |

## Setup

### Environment variables

Create `.env.local` in the project root (it is git-ignored). On Vercel, set the same variables in the project settings.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Frontend | Clerk publishable key |
| `CLERK_SECRET_KEY` | Frontend | Clerk secret key |
| `CLERK_JWKS_URL` | API | Clerk JWKS URL used to verify session tokens |
| `OPENAI_API_KEY` | API | OpenAI API key |
| `SUPABASE_URL` | API | Supabase project URL |
| `SUPABASE_SECRET_KEY` | API | Supabase secret key (`sb_secret_...`) or legacy `service_role` key |

### Clerk

Enable Clerk Billing and create a plan with the key `premium_subscription`. This key must match `REQUIRED_PLAN` in `api/index.py` and the plan checked in `pages/product.tsx`.

### Supabase

The API expects an `ideas` table with these columns: `id`, `content` (text), `model` (text), `user_id` (text, the Clerk user id), `category` (text, nullable) and `created_at` (timestamp, default `now()`). Then run `supabase/categories.sql` once in the Supabase SQL editor to create and seed the `categories` table and add the `category` column.

### Run locally

`vercel dev` can't load the Python API on macOS (a `pydantic_core` native module error), so run the two servers separately. In development, `next.config.ts` proxies `/api/*` to the FastAPI server on port 8000.

```bash
# Frontend dependencies
npm install

# Python dependencies (python-dotenv loads .env.local for the API)
pip install -r requirements.txt -r requirements-dev.txt

# Terminal 1: the API
uvicorn api.index:app --port 8000

# Terminal 2: the frontend
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy

The project deploys to Vercel. Next.js serves the frontend and `api/index.py` runs as a Python serverless function, with `vercel.json` routing `/api/ideas` and `/api/categories` to it. Set the environment variables above in the Vercel project, then deploy with `vercel --prod` or by pushing to the connected Git repository.
