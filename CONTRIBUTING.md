# Working routine

## One-time setup

Install Git (or GitHub Desktop), then set the name and email that will appear on your commits. GitHub offers a private `noreply` address under Settings > Emails.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-noreply-address"
git clone PASTE-REPOSITORY-ADDRESS-HERE   # green "Code" button on the GitHub page
cd Data_Analytics
```

## For project 1: the basics

```bash
git pull                                   # get the latest version
git status                                 # see what changed
git add 01-revenue-reconciliation          # choose what to save
git commit -m "Add revenue bridge"         # save it with a message
git push                                   # upload it
```

## From project 2: branches and reviews

```bash
git switch main
git pull
git switch -c 02-marketplace-sql           # start a branch
# work, add and commit as above
git push -u origin 02-marketplace-sql      # upload the branch
```

Then open a pull request on GitHub. Fix the review comments with new commits on the same branch, and merge once it is approved.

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
