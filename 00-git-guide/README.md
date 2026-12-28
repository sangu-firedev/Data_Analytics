# Git and GitHub guide

**Git** records versions of your work on your laptop. **GitHub** stores a copy online, where your mentor assigns projects and reviews them. You need about ten commands. Learn them by using them.

| Word | Meaning |
|---|---|
| Repository (repo) | The project folder, with its full history |
| Commit | A saved version, with a message saying what changed |
| Push / pull | Send your commits to GitHub / fetch the latest from GitHub |
| Branch | A separate line of work that leaves `main` untouched |
| Pull request (PR) | A request to review a branch and merge it into `main` |
| Issue | A task or question on GitHub |

## 1. Set up once

1. Create a GitHub account and accept the invitation to this repository. It arrives by email.
2. Install [Git](https://git-scm.com/downloads) and [VS Code](https://code.visualstudio.com/). On Windows, use the "Git Bash" terminal that comes with Git.
3. Tell Git who you are. To keep your real email private, go to GitHub Settings > Emails, turn on "Keep my email addresses private" and use the `noreply` address shown there.

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-noreply-address"
   ```

4. On the repository page, click the green **Code** button, copy the HTTPS address, and download your copy:

   ```bash
   git clone PASTE-THE-ADDRESS-HERE
   cd Data_Analytics
   ```

The first push asks you to sign in. On Windows, a browser window normally opens. GitHub does not accept your account password in the terminal.

**Prefer buttons?** [GitHub Desktop](https://desktop.github.com/) does everything here except some of the fixes in section 5. Use it for project 1 if you like, then try the terminal.

## 2. Project 1: work directly on `main`

Practise with your first commit: add a file called `about-me.md` to this folder, saying what you want from the campaign.

```bash
git pull                              # 1. get the latest version
# ...create or edit your files...
git status                            # 2. see what changed
git add 00-git-guide/about-me.md      # 3. choose what to save
git commit -m "Add my campaign goals" # 4. save it
git push                              # 5. upload it
```

Refresh the GitHub page. Your file should be there, with your name beside it. Repeat this loop throughout project 1.

## 3. From project 2: use a branch and a review

**Start the project**

```bash
git switch main
git pull
git switch -c 02-marketplace-sql      # create a branch and move to it
```

**Work.** Add and commit as before, as often as you like. The first push of a new branch is longer; after that, `git push` is enough.

```bash
git push -u origin 02-marketplace-sql
```

**Ask for a review**

1. On GitHub, open **Pull requests > New pull request** and choose your branch.
2. Fill in the form. Put your recommendation first.
3. Write `Closes #4` in the description, using your issue's number, so that merging closes the issue.
4. Add your mentor under **Reviewers** and create the pull request.

**Respond.** Make the fixes on the same branch, commit and push. The pull request updates itself. Reply to each comment with what you changed, or why you did not.

**Finish.** Once it is approved, click **Merge pull request**. Then tidy up:

```bash
git switch main
git pull
git branch -d 02-marketplace-sql
```

## 4. Where things happen

| When | Do this |
|---|---|
| A project is assigned | Read the issue and reply with the decision to be made, who makes it, and what would change their mind |
| You start | Change the project's status in the main README to "In progress" |
| You are stuck for 45 minutes | Open a new issue with the "I'm stuck" form |
| You finish | Fill in the project's README, then open a pull request (for project 1, comment on the issue) |

## 5. When something goes wrong

Run `git status` first. It usually tells you what to do next.

| Problem | Fix |
|---|---|
| Added the wrong file, not committed yet | `git restore --staged FILE` |
| Want to throw away edits to a file | `git restore FILE` (**the edits are gone for good**) |
| Typo in the last commit message, not pushed yet | `git commit --amend -m "Better message"` |
| Undo the last commit but keep the work, not pushed yet | `git reset --soft HEAD~1` |
| Undo a commit that is already pushed | `git revert COMMIT-ID` (find the ID with `git log --oneline`) |
| Push rejected: "fetch first" | `git pull`, then `git push` |
| Committed to `main` instead of a branch | Do not push. Ask for a hint |
| "Merge conflict" | Open the file, keep the right lines, delete the `<<<<<<<`, `=======` and `>>>>>>>` markers, then add and commit |

Avoid `git push --force` and `git reset --hard`. Both can destroy work.

## 6. Before every commit

- Does `git status` list only files you meant to include?
- Is raw data in a `data/` folder, and are passwords in `.env`?
- Does the message say what changed? "Exclude cancelled invoices", not "update".

The full rules on what to keep out are in [CONTRIBUTING.md](../CONTRIBUTING.md).
