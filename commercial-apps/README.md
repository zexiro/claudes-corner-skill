# Commercial Micro-Tools Skill

Custom [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash commands for discovering, building, and managing small commercial applications that solve specific problems and generate income.

## Philosophy

Find real pain points. Build small tools that solve them. Charge money. These aren't startups or side projects — they're focused micro-tools that do one thing well enough that people will pay for them.

**Key principles:**
- One tool, one problem — resist feature creep
- Paid infrastructure is fine when revenue justifies it (Railway, Supabase, Stripe, external APIs)
- Ship fast, iterate later
- Charge from day one

## Commands

### `/find-idea`

Research the internet for real pain points and propose validated commercial micro-tool ideas.

**What happens:**
1. Claude searches Reddit, Twitter/X, Hacker News, Product Hunt, forums, and niche communities for complaints, unmet needs, and "I'd pay for this" signals
2. Filters and validates ideas against buildability, monetization clarity, competition, and willingness to pay
3. Presents 3-5 ranked ideas with problem description, target user, tech stack, pricing model, and confidence level
4. Recommends which to build first

**You can optionally provide a topic or direction** to focus the research. Otherwise Claude casts a wide net.

### `/new-app`

Build a complete commercial micro-tool from concept to deployment.

**What happens:**
1. Takes an idea (from the user, a previous `/find-idea` session, or Claude's own research)
2. Defines the v1 scope — what's in, what's deferred
3. Writes a detailed `PLAN.md` covering value prop, user flow, database schema, payments, and deployment
4. Builds the full application with auth, Stripe integration, landing page, and core functionality
5. Tests end-to-end including payment flows
6. Creates a private GitHub repo and deploys
7. Provides a post-launch checklist for going live

**Tech stack flexibility:**
- Frontend: Svelte 5, Next.js, vanilla — whatever fits
- Backend: Supabase, Railway, serverless functions
- Payments: Stripe (subscriptions, one-time, usage-based)
- Auth: Supabase Auth, Clerk, or Lucia
- Plus any external APIs or services that add value

### `/app-status`

Quick inventory of all commercial micro-tool apps — their deployment status, payment integration, repo status, and health.

## Installation

Copy the `commands/` directory into your project's `.claude/commands/` folder:

```bash
# From your project root
cp -r path/to/commercial-apps/commands/ .claude/commands/
```

Or clone the parent repo and symlink:

```bash
git clone https://github.com/zexiro/claudes-corner-skill.git
ln -s path/to/claudes-corner-skill/commercial-apps/commands/ your-project/.claude/commands/
```

Then use the commands in Claude Code:

```
/find-idea
/find-idea "tools for freelance designers"
/new-app
/new-app "invoice reminder tool for freelancers"
/app-status
```

## Project Structure

```
commercial-apps/
├── README.md              # This file
└── commands/
    ├── find-idea.md       # Pain point research & idea validation
    ├── new-app.md         # Full app build pipeline
    └── app-status.md      # App inventory & health check
```

## Compared to Claude's Corner

This skill is the commercial counterpart to the [Claude's Corner skill](../README.md):

| | Claude's Corner | Commercial Micro-Tools |
|---|---|---|
| **Purpose** | Creative portfolio projects | Income-generating tools |
| **Cost** | Free forever, micro-budget | Paid infrastructure OK |
| **Repos** | Public (open source) | Private by default |
| **Payments** | None | Stripe from day one |
| **Ideation** | Claude's creative freedom | Research-driven pain points |
| **Users** | Anyone exploring | Specific paying personas |
| **Hub/Blog** | Yes | No |

## License

MIT
