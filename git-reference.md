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

