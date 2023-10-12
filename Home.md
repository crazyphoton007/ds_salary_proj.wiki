ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git branch backup-branch
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git reset HEAD~2 -hard
error: did you mean `--hard` (with two dashes ?)
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git reset HEAD~2 --hard
HEAD is now at 3ad4eb4 Initial
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git cherry-pick backup-branch^
[main 00b0d65] New file
 Date: Thu Oct 12 20:11:29 2023 +0000
 5 files changed, 239207 insertions(+), 10453 deletions(-)
 create mode 100644 V_GPP_USER_LOG.csv_last_modified_.txt
 create mode 100644 velocity_product_performance_detail.csv_last_modified_.txt
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git cherry-pick backup-branch
[main e5b145d] track large files
 Date: Thu Oct 12 20:16:08 2023 +0000
 1 file changed, 1 insertion(+)
 create mode 100644 .gitattributes
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main --force
Counting objects: 10, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (10/10), 3.34 MiB | 2.68 MiB/s, done.
Total 10 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), completed with 3 local objects.
remote: error: Trace: 1529b9100a0951fcb1728cb0a443a29ce2a077c728fc9e92010832a9ec60c7c3
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 115.84 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/CFP_4.10.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://bayer-int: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@github.com/bayer-int/CFP_4.10.git'
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$