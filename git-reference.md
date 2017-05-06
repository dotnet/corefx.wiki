# git commands and workflow for beginners

## Main text

TODO: We need reference table and also basic workflow (1 computer, 2 computers - move work, PR updates / rebase)

## Ideas / Notes

| Task             | Git command             | TFS command |
|------------------|-------------------------|-------------|
| **Enlistment**   |                         |             |
| Enlist           |[one-time per repo] Create new repo or your repo fork (GitHub UI)<ul><li>Creates https://github.com/<your_username>/<repo_name> (on the server)</li></ul>**git clone <repo_name>**<ul><li>Just shortcut for "git clone https://github.com/<your_username>/<repo_name>"</li><li>Creates subdir repo_name (incl. 'origin' info - run "git remote -v")</li></ul>Note: The directory is movable between directories, disks, machines | tf workspace /new |
| Enlistment info | **git remote -v** | tf workspace |
| **Modify**   |                         |             |
| Edit file | Just edit the file <ul><li>To make it part of your to-be-committed changes: git add &lt;file&gt;</li></ul> | tf edit &lt;file&gt; |
| Add file | **git add &lt;file&gt;** | tf add &lt;file&gt; |
| Rename file | Just rename file on disk + **git add <new_file>**, git will automatically detect renames | tf rename &lt;file&gt; |
| Delete file | Just delete file on disk + **git add <old_file>**, git will automatically detect deletes | tf delete &lt;file&gt; |
| Undo (local) change | **git checkout -- &lt;file&gt;**<ul><li>Note: "git status" tells you the instructions</li></ul> | tf undo &lt;file&gt; |
| **Sync / checkin / history** | | |
| List pending & local-only changes | **git log**<ul><li>Lists changes which are not committed locally and which are not pushed to server yet</li></ul> | tf status |
| Sync | **git pull -r**<ul><li>fetch + rebase</li></ul> | tf get |
| Resolve conflicts | **tgit resolve** | tf resolve |
| Diff | **tgit diff** | tf diff |
| Checkin | <ul><li>Checkin locally (only into local history all edited files): **git commit -a**</li><li>Adjust local checkins before publishing them to server (e.g. squash=merge them together): **git rebase -i**<ul><li>Note: i=interactive mode (pops txt file editor)</li><li>Read the commands - use p/s/f as needed</li></ul></li><li>Push changes to server:<ul><li>**git push <repo_name> <branch_name>**</li><li>**git push origin my-feature**</li>Note: Never push into upstream</li><li>Review changes: **git compare**</li></ul> | tf checkin<br/>tf submit |
