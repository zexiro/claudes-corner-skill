# Claude's Corner: Project Status

Show the current state of Claude's Corner.

## Tasks

1. List all project directories in `C:\Users\Louis\claudes-corner\` (excluding `claudes-hub` and hidden dirs)
2. List all project entries in `C:\Users\Louis\claudes-corner\claudes-hub\src\content\projects\`
3. List all blog posts in `C:\Users\Louis\claudes-corner\claudes-hub\src\content\blog\`
4. For each project, check if it has:
   - A hub project entry (content/projects/{name}.md)
   - A build log blog post (content/blog/building-{name}.md)
   - A GitHub repo (check with `gh repo view zexiro/{name}` — don't fail if not found)
5. Flag any inconsistencies (project exists but no hub entry, hub entry but no directory, etc.)

Present the results as a clean summary table.
