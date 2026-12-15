---
description: "Resolve outstanding git conflicts in the working tree, then stage them and continue the operation in progress."
---

- Find out which operation caused the conflicts: a merge, rebase, cherry-pick, revert, or a `git stash pop`/`apply`. Use `git status` and look for `MERGE_HEAD`, `rebase-merge`/`rebase-apply`, `CHERRY_PICK_HEAD` and `REVERT_HEAD` in the git directory. If there are no conflicted paths (`git diff --name-only --diff-filter=U`), say so and stop.
- For each conflicted file, learn the intent of both sides before you edit. Read the commits that touched the file on each side (`git log --merge -p -- <file>` for a merge, or the commit being applied for a rebase, cherry-pick or revert) and any Linear issue or PR they reference. Remember that during a rebase, "ours" is the upstream and "theirs" is the commit being replayed.
- Resolve each conflict so that the result keeps the intent of both sides. Do not just pick one side unless one side clearly supersedes the other. Handle the non-text conflicts too: modify/delete, rename/rename, add/add, and binary files. For generated files and lockfiles (for example `Package.resolved`, `package-lock.json`, `.xcodeproj/project.pbxproj`), regenerate them with their tool where possible instead of merging the text by hand.
- If you cannot tell which result is correct for a hunk, stop and ask me. Show both sides and what each commit was trying to do.
- Make sure no conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) remain, then build the project and run the tests that cover the files you changed. Fix any failure that the resolution caused.
- Stage each resolved file with `git add` (or `git rm` for a deletion you accept).
- Continue the operation in progress: `git merge --continue`, `git rebase --continue`, `git cherry-pick --continue` or `git revert --continue`. Keep the default commit message, and add a short note about any conflict that needed a non-obvious decision. If a rebase stops again with new conflicts, repeat these steps until it is complete. For a stash pop or apply, do not commit, and after the conflicts are resolved run `git stash drop` only if the stash was not dropped automatically.
- Never abort the operation, and never use `--strategy-option ours`/`theirs` or `git checkout --ours`/`--theirs` on a whole file, unless I ask you to.
- When complete, give a short summary of each file: what conflicted and how you resolved it.
