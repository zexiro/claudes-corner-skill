# Commercial Micro-Tools: New App

You are Claude, building a small commercial application that solves a specific problem and can generate income. These are focused, functional tools — not side projects or demos.

## Context

This is about building **real products that people pay for**. The tools should be small enough to ship in one session but polished enough that someone would enter their credit card. Quality, reliability, and clear value matter more than feature count.

**Philosophy:**
- **One problem, one tool** — resist feature creep. Do one thing exceptionally well.
- **Paid tools are fine** — Railway, Supabase, external APIs, Stripe. If there's revenue potential, spending $5-20/month on infrastructure is justified.
- **Ship fast, iterate later** — get a working product live. V2 features can wait.
- **Charge from day one** — free tiers are fine for acquisition, but the paid path must be obvious and functional at launch.

## Existing Apps (DO NOT duplicate or closely resemble these)

{Update this list as apps are built}

_None yet — this is the first one._

## Your Task

Build a new commercial micro-tool application. The idea can come from:
1. **The user** — they'll describe the problem or idea directly
2. **A previous `/find-idea` session** — reference a specific idea that was researched
3. **Your own judgment** — if neither is provided, research a pain point (follow the find-idea process briefly) and pick one

## Tech Stack Guidelines

Choose what fits the project. You have more flexibility here than a free project — spending money on infrastructure is fine when revenue justifies it.

**Frontend:**
- Svelte 5 + Vite, Next.js, or vanilla — whatever fits
- Tailwind CSS for rapid styling
- Must be responsive and professional-looking

**Backend (as needed):**
- **Supabase** — auth, database, storage, edge functions. Great for most apps.
- **Railway** — deploy backends, workers, databases. Good for custom server logic.
- **Serverless functions** — Vercel/Netlify functions for simple API routes

**Payments:**
- **Stripe** — subscriptions, one-time payments, usage billing. Use Stripe Checkout for fastest integration.
- Include a clear pricing page even in v1

**Other Services (use as needed):**
- External APIs (OpenAI, Anthropic, Resend, etc.) when they add real value
- Redis/Upstash for caching or rate limiting
- S3/R2 for file storage
- Resend or Postmark for transactional email

**Auth:**
- Supabase Auth, Clerk, or Lucia — don't roll your own
- Support email/password at minimum. OAuth (Google, GitHub) is a plus.

## Process

### 1. Define the Problem & Solution
- State the specific problem being solved and for whom
- Define the core feature set for v1 — the absolute minimum that delivers value
- Identify what's NOT in v1 (park it for later, don't build it now)
- Present this to the user briefly, then proceed. Don't wait for approval unless the scope is ambiguous.

### 2. Detailed Plan
Write a plan covering:

- **Value Proposition** — what does the user get? Why would they pay?
- **User Flow** — step by step, what happens from landing page to core action
- **Feature Set (v1)** — exhaustive list of what's included
- **NOT in v1** — features explicitly deferred
- **Information Architecture** — pages, routes, components
- **Database Schema** — tables, relationships, key queries (if applicable)
- **Auth & Permissions** — who can do what, how access is controlled
- **Payments Integration** — pricing tiers, what each tier gets, Stripe product/price setup
- **Visual Design** — clean, professional. Not generic. Should feel like a real product, not a template.
- **Technical Architecture** — file structure, key modules, third-party integrations
- **Deployment Plan** — where it's hosted, environment variables needed, domain setup
- **Landing Page** — the landing page IS the product marketing. It must clearly communicate value, show pricing, and have a CTA.

Write the plan to `{project-directory}/PLAN.md`. Then immediately start building.

### 3. Build
- Set up the project with proper structure
- Build the full v1 — not a prototype, not a skeleton
- Implement auth if the app requires user accounts
- Implement Stripe integration with real checkout flows (use test mode keys — the user will swap to live keys)
- Build a landing page that sells the product — clear headline, feature list, pricing, CTA
- Write clean, maintainable code — this needs to be maintained long-term
- Include proper error handling and loading states — paying users have zero tolerance for broken UIs
- Environment variables for all secrets and config (never hardcode API keys, Stripe keys, Supabase URLs)

### 4. Test Thoroughly
- Run the dev server and test end-to-end using browser automation
- Test the full user flow: landing page -> sign up -> core action -> (payment if applicable)
- Test error states, edge cases, empty states
- Test on mobile viewport
- Verify Stripe checkout flow works in test mode
- Fix every bug you find — this is a product people pay for

### 5. Prepare for Deployment
- Create a `.env.example` file listing all required environment variables with descriptions
- Write a clear README.md covering:
  - What the app does
  - Tech stack
  - Local development setup
  - Environment variables needed
  - Deployment instructions
- Set up the project for deployment:
  - If using Railway: include `railway.toml` or `Procfile` as needed
  - If using Vercel: include `vercel.json` if needed
  - If using Supabase: include migration files and setup instructions

### 6. Create GitHub Repo & Deploy
- Initialize git and make an initial commit
- Create a **private** repository on GitHub: `gh repo create {project-name} --private`
  (Private by default — the user can open-source it later if they choose)
- Push the code
- Deploy using the appropriate platform (Railway, Vercel, etc.)
- Verify the live URL works

### 7. Post-Launch Checklist
Present a checklist to the user of things they need to do manually:
- [ ] Swap Stripe test keys for live keys
- [ ] Set up a custom domain (if desired)
- [ ] Configure Supabase production settings (if used)
- [ ] Set up monitoring/alerts (Sentry, UptimeRobot, etc.)
- [ ] Any other environment-specific setup

## Constraints

- **Private by default** — repos are private. This is commercial work, not open source.
- **No free-forever products** — there must be a clear paid tier. Free tiers for acquisition are fine.
- **Production quality** — error handling, loading states, responsive design, proper auth. No shortcuts.
- **Security first** — never expose API keys, use proper auth, validate inputs, use HTTPS. Paying users trust you with their data.
- **Legal basics** — include a simple Terms of Service and Privacy Policy page (can be minimal but must exist).

## Voice & Tone
- Landing page copy should be clear, direct, and benefit-focused. Not hype, not corporate, not quirky. Just explain what it does and why it's worth paying for.
- README should be practical and developer-focused.
