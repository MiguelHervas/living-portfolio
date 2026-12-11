# ![Living Portfolio](docs/header.webp)

An n8n automation that keeps the automation pages of a static website up to date by itself.

You tag a workflow with `Portfolio`. A few hours later there is a bilingual page about it in your site repository, with diagrams, written in your voice. Publish a new version of the workflow and the page is rewritten. Saved drafts are ignored. Remove the tag and the page goes back to draft.

There is no human step in the normal flow.

## Why

Pages about automations go stale the moment the automation changes. This keeps them in step with the published versions, the ones that are actually running, so the portfolio describes what exists and not what existed last month.

## How it works

1. **Sync** runs every 6 hours, or by hand. It lists every workflow tagged `Portfolio` and compares its published version with a table of what is already on the site. Every project is new, unchanged, changed or removed. Only published versions are read, here and in Process Project.
2. A project can call sub-workflows, up to three levels deep. Tag those `Portfolio Part` and they are read as part of the project. The page then shows the whole machine as one diagram.
   Some projects have several workflows that start on their own and never call each other. Give each of them the same tag `Project: <name>`, next to `Portfolio` or `Portfolio Part`, and they become one page called `<name>`. At least one needs `Portfolio`.
3. **Process Project** reads the workflows, keeps only a short list of safe facts (the fact sheet), and sends them through the safety check.
4. **Safety Check** has two layers. Fixed patterns remove keys, tokens, passwords and email addresses. Then the free text is cut into numbered pieces, a reviewing model with no tools returns the numbers of the pieces with personal or confidential content, and code removes them.
5. A writing model describes the project in your voice, using samples of your own writing. Its answer is checked against length limits and real node names. A second model translates it to Spanish.
6. Process Project returns three files per project: an English page, a Spanish page and a diagram. Both pages are marked `authorship: ai-drafted`.
7. Sync puts the files of the whole run in **one commit** to the target branch of your site repository. Only after the commit succeeds does it save the results in the table.
8. **Unpublish** sets `draft: true` in the pages of a project that lost its tag.
9. **Read Repository Files** reads existing pages from the repository, so Unpublish can edit them.
10. **Notify Error** sends you an email and a Telegram message when a workflow fails.

| Workflow | Role | Tag |
|----------|------|-----|
| `workflows/living-portfolio-sync.json` | Finds changes, commits, saves results | `Portfolio` |
| `workflows/living-portfolio-process-project.json` | Fact sheet, writing, translation, diagrams, files | `Portfolio Part` |
| `workflows/living-portfolio-unpublish.json` | Turns pages into drafts | `Portfolio Part` |
| `workflows/utility-safety-check.json` | Removes secrets and personal data | `Portfolio Part` (and `Portfolio`) |
| `workflows/utility-read-repository-files.json` | Reads files through the GitHub API | `Portfolio Part` |
| `workflows/utility-notify-error.json` | Reports failures by email and Telegram | none |

## Security rules

- The fact sheet is built from an allowlist. Everything not named is dropped: credentials, pinned data, static data, webhook identifiers, expressions and identifiers.
- Sticky notes and prompts are untrusted free text. They always go through the safety check.
- Nothing reaches the writing model or the website without passing the safety check. Callers use the cleaned copy, never the original.
- Fail closed. If the safety check or the writer fails, the project is not published, its status is `blocked`, and it is tried again when the workflow changes.
- Diagrams are built only from the cleaned fact sheet, never from the real workflow.
- The safety check is a best effort, not a guarantee. Do not tag a workflow that holds secrets you cannot afford to lose.

## What you need

- A self-hosted n8n version 2 or later, with Data Tables.
- A static website repository with a content folder for automations. The workflows write, for each project, `src/content/automations/en/<slug>.md`, `es/<slug>.md` and `diagrams/<slug>.json`. The page front matter has `title`, `summary`, `publishedAt`, `updatedAt`, `draft`, `featured`, `tags`, `platform`, `stats` (`workflows`, `nodes`), `authorship` and, in Spanish, `translation`.
- Credentials in n8n: an n8n API credential (to read your workflows), a GitHub credential that can write to the repository, an OpenAI credential and a Gmail credential.
- Some samples of your own writing, so the model can learn your voice.

## Setup

1. Import the six files from `workflows/`.
2. Create the three Data Tables described in `data-tables/` (each file holds the table name and its columns). Add a few rows of your own writing to the writing samples table. In `TelegramIds`, add one row with `name` = `telegram_Id` and `value` = your Telegram chat id. Never put real records in anything you publish.
3. Create the credentials listed above. The workflows ask for them by these names: `n8n account`, `GitHub API`, `OpenAI account`, `Gmail account`.
4. Imports cannot carry over links between workflows or tables. Choose them again:
   - Sync: `Create Project Page` and `Update Project Page` call Process Project. `Unpublish Project Page` calls Unpublish. `Get Table Rows` and `Save Rows` use `Living Portfolio Publicated Workflows`.
   - Process Project: `Check Safety` calls Safety Check. `Get Writing Samples` uses the writing samples table.
   - Unpublish: `Read Existing Files` calls Read Repository Files.
   - In the settings of Sync, Process Project, Unpublish, Read Repository Files and Safety Check, set `Utility - Notify Error` as the error workflow.
5. Replace the personal values:
   - Notify Error, `Send Failure Email`: change `YOUR_EMAIL_ADDRESS` to your address. `Send Failure Telegram Message` needs a Telegram bot credential, and `Get Telegram Id` uses `TelegramIds`.
   - Sync, `Set Target Repository`: `YOUR_GITHUB_OWNER`, `YOUR_SITE_REPOSITORY` and the branch.
   - Read Repository Files, `Build Read Query`: the constants `OWNER` (`YOUR_GITHUB_OWNER`), `REPOSITORY` (`YOUR_SITE_REPOSITORY`) and `BRANCH`.
   - Process Project, `Prepare Writer Input`: `ALLOWED_GITHUB_ACCOUNTS` (`YOUR_GITHUB_OWNER`).
   - Process Project, `Write Project Page`: the author name in the prompt. Safety Check has the same name in the reviewer prompt.
   - The content folder `src/content/automations/` is written in Sync (`Collect Files`), Process Project (`Build Page Files`) and Unpublish (`Build File Paths`). Change all three together if your site differs.
6. Create the tags `Portfolio` and `Portfolio Part`. Tag Process Project, Unpublish, Safety Check and Read Repository Files with `Portfolio Part`. Safety Check also carries `Portfolio`, because it is a project of its own. To group several workflows into one project, add a `Project: <name>` tag to each.
7. Publish the workflows.
8. Set the branch in `Set Target Repository` to a test branch. Tag one workflow `Portfolio` and run Sync by hand. Pages are written with `draft: false`, so check the commit before you point it at your real branch.

## Good to know

- Grouping workflows that already have pages creates a new page under the group's name and turns the old ones into drafts. Add your own redirects.
- Adding, removing or moving a workflow rewrites the pages of the projects it touches. Removing the last `Portfolio` member of a group turns its page into a draft. Sync stores each project's workflow identifiers in the `members` column to see this.
- Removing the only `Portfolio` workflow of the whole instance unpublishes nothing: Sync stops when it finds no project.
- A rewritten page keeps its `publishedAt`. `updatedAt` is the day of the rewrite.
- A change counts only when you publish it. Saving a draft does nothing. Publishing an older version again counts as a change.
- A project with a workflow that is tagged but not published is frozen: no new page, no rewrite, no removal. Its existing page stays. To retire a page, remove the tag.
- n8n does not version names and tags (nor settings), so changes to those apply at once.
- The tone is set in the writer prompt in Process Project. Change it to taste.
- `Prepare Writer Input` still reads a `GitHub: https://github.com/name/repository` line from sticky notes, but `Build Page Files` no longer uses it, so pages have no code link yet.
- The input schemas in Sync still list a removed `wordpressId` field. It is a leftover of the WordPress version and does nothing.

## About the files in this repository

`workflows/` and `data-tables/` are exported from the running n8n instance, which is the source of truth. Identifiers, credential values, pinned data and personal values are removed (owner, repository and email address become placeholders), and data tables hold only their column definitions. Settings are the ones the workflow has now. Change the workflows in n8n, not in these files.

## About

Built by [Miguel Hervás](https://github.com/MiguelHervas). The longer story, with a diagram, is [on my website](https://miguelhervas.es/automations/living-portfolio-sync/).

## Licence

MIT. See `LICENSE`.
