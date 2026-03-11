# Commercial Micro-Tools: App Status

Show the current state of all commercial micro-tool applications.

## Tasks

1. Ask the user where their commercial apps are stored (or check common locations like `C:\Users\Louis\commercial-apps\`, `C:\Users\Louis\projects\`, or the current working directory)
2. List all app project directories found
3. For each app, check:
   - Has a README.md (read it for a summary)
   - Has a PLAN.md (read it for the value proposition)
   - Has a `.env.example` (list the required environment variables)
   - Has a GitHub repo (check with `gh repo view {name}` — don't fail if not found; check both user repos and org repos)
   - Is deployed (check for `vercel.json`, `railway.toml`, `Procfile`, or deployment config)
   - Has Stripe integration (search for `stripe` in the codebase)
   - Has Supabase integration (search for `supabase` in the codebase)
   - Last commit date and message
4. Flag any issues:
   - App with no README
   - App with no `.env.example`
   - App with no deployment config
   - App with Stripe in test mode (check for `sk_test_` in `.env.example` descriptions or config)
   - App not pushed to GitHub

Present the results as a clean summary table with a health indicator for each app.

## Output Format

For each app:
```
### {App Name}
- **Purpose:** {one-line from README or PLAN}
- **Stack:** {detected technologies}
- **Repo:** {GitHub URL or "not pushed"}
- **Deployed:** {Yes/No — platform if yes}
- **Payments:** {Stripe configured / Not set up / Test mode}
- **Auth:** {Provider or "none"}
- **Last Activity:** {last commit date}
- **Health:** {OK / Issues found}
  - {list any issues}
```

End with a summary: total apps, how many are deployed, how many have payments live.
