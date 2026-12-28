# Working rules

New to Git? Start with the [Git and GitHub guide](00-git-guide/README.md).

## Good habits

- Commit after each small step that works, not once at the end.
- Say what changed: "Exclude cancelled invoices", not "update".
- Run `git status` before every commit and read the list.

## What stays out of this repository

- **Raw data.** Put it in the project's `data/` folder, which is ignored. Link to the source instead.
- **Passwords, API keys and cloud credentials.** Keep them in a `.env` file, which is ignored. If one is ever pushed, revoke it immediately; deleting the file is not enough, because it stays in the history.
- **Files over 100 MB.** GitHub rejects them. For a large workbook or report, commit the queries and screenshots.

## Excel and Power BI

Git cannot show what changed inside `.xlsx` or `.pbix` files. Next to each one, commit:

- screenshots of the finished pages
- the Power Query and DAX code as text files
