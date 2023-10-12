ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git ^C
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git stash
Saved working directory and index state WIP on main: 760f88d track large files
Encountered 1 file(s) that should have been pointers, but weren't:
        velocity_product_performance_detail.csv
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   velocity_product_performance_detail.csv

no changes added to commit (use "git add" and/or "git commit -a")
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Remote "origin" does not support the LFS locking API. Consider disabling it with:
  $ git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
Git credentials for https://github.com/bayer-int/CFP_4.10.git not found:
exec: "rpostback-askpass": executable file not found in $PATH
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.10.git'