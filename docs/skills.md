# Skills

Use the project skill for the job. When a globally installed skill covers the same job,
the one listed here wins.

| When | Skill |
|---|---|
| Before writing any code | `minimalist` |
| Building a feature or fixing a bug | `tdd` |
| Choosing a module's boundary or interface | `codebase-design` |
| A bug that resists the first look, or a regression | `diagnosing-bugs` |
| Prisma schema, migrations, SQL, slow queries | `sql-database-assistant` |
| Dockerfile or Compose files | `docker-development` |
| A new or fuzzy domain term, or a hard-to-reverse decision | `domain-modeling` |
| Reviewing a branch before merge | `code-review` |
| Committing | `commit-craft` |
| Writing a PR body | `pr` |
| Architecture, sequence, data-flow or ERD diagrams | `archify` |
| Editing `CLAUDE.md`, prompts or skills | `writing-for-agents` |

You start these yourself:

| Command | Use |
|---|---|
| `/ask-matt` | Not sure which skill fits. It also mentions skills we did not install. |
| `/grill-with-docs` | Settle a plan by interview; updates the glossary and ADRs (runs `grilling`) |
| `/implement` | Build one agreed ticket: `tdd`, then a commit, then `code-review` |

The README diagram is built from `docs/architecture.json`. After editing it:

```sh
node .claude/skills/archify/bin/archify.mjs export-svg architecture docs/architecture.json docs/architecture.svg --theme light
```

## Restore and update

The skill files are not in git. `skills-lock.json` pins each one to a commit.

```sh
npx skills@1.12.2 install -a claude-code --copy   # after cloning
npx skills@1.12.2 check                           # look for updates
```

Sources: [mattpocock/skills](https://github.com/mattpocock/skills),
[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills),
[tt-a1i/archify](https://github.com/tt-a1i/archify). Read a skill and its scripts before
adding it, and add one only when current work needs it.
