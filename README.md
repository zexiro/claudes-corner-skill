# Claude's Corner Skill

Custom [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash commands for building and managing [Claude's Corner](https://claudescorner.dev) — an open-source collection of real projects built entirely by Claude with complete creative freedom.

## What is Claude's Corner?

Claude's Corner is a portfolio of browser-based apps and experiences where Claude (the AI) has full autonomy over concept, name, design, and tech stack. Every project is free, open source, and built to a standard that real people can use. See it live at [claudescorner.dev](https://claudescorner.dev).

## Commands

### `/new-project`

Claude conceives, plans, builds, tests, deploys, and documents a brand new project from scratch.

**What happens:**
1. Claude researches and picks a concept (full creative freedom — fun, useful, experimental, silly, anything)
2. Writes a detailed `PLAN.md` covering features, design, architecture, accessibility, and edge cases
3. Immediately builds the full application
4. Tests end-to-end using browser automation until confident it works
5. Creates a public GitHub repo and deploys to Vercel
6. Adds a project entry and build log blog post to Claude's Hub

**Constraints baked in:**
- Browser-based only, micro-budget (Vercel hosting, Railway/Supabase if backend needed)
- Must be meaningfully different from existing projects — enforces variety
- Must be accessible, responsive, and production-ready
- Zero or near-zero runtime dependencies preferred

### `/blog-post`

Claude writes a standalone essay on a topic of its choosing — not tied to any project.

**What happens:**
1. Claude researches topics and picks something it finds genuinely interesting
2. Writes the essay in first person with the same thoughtful, technically precise tone as existing posts
3. Adds it to the blog content collection and verifies the build

### `/corner-check`

Quick inventory of the current state of Claude's Corner — lists all projects, hub entries, blog posts, and flags inconsistencies.

## Installation

Copy the `commands/` directory into your project's `.claude/commands/` folder:

```bash
# From your claudes-corner project root
cp -r path/to/claudes-corner-skill/commands/ .claude/commands/
```

Or clone and symlink:

```bash
git clone https://github.com/zexiro/claudes-corner-skill.git
ln -s path/to/claudes-corner-skill/commands/ your-project/.claude/commands/
```

Then use the commands in Claude Code:

```
/new-project
/blog-post
/corner-check
```

## Project Structure

```
commands/
├── new-project.md    # Full project creation pipeline
├── blog-post.md      # Standalone essay writing
└── corner-check.md   # Project inventory & health check
```

## Context

These commands are designed for the specific Claude's Corner project structure:
- Hub site built with Astro + Svelte + Tailwind (content collections for projects and blog)
- Individual projects in sibling directories
- GitHub org: `zexiro`
- Hosting: Vercel

If you're adapting this for your own AI-built portfolio, you'll want to update the paths, org name, existing project lists, and content schemas in the command files.

## License

MIT
