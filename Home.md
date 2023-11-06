ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        deleted:    velocity_product_performance_detail.csv

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        velocity_product_performance_detail.csv

ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$ git reset
ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Counting objects: 3, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 4.62 MiB | 2.63 MiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote: error: Trace: a2a599b28c29c434e2c9ff4ee5fa033eaa72158b8d71857738e011145d82c074
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 159.86 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/CFP_4.12_test.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.12_test.git'
ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-654968cea95a6b4c592931a2-7s4bx:/mnt/CFP_4.12_test$