ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git commit -m " added"
[main 24a04ae]  added
 10 files changed, 639442 insertions(+)
 create mode 100644 GPP_PRODUCT_TRAIT.csv
 create mode 100644 V_GLOBAL_GPP_ALLOWED_USER.csv
 create mode 100644 V_GPP_USER_LOG.csv
 create mode 100644 app.R
 create mode 100644 create_manifest.R
 create mode 100644 helpFile.html
 create mode 100644 manifest.json
 create mode 100644 report1.Rmd
 create mode 100644 velocity_product_performance_detail.csv
 create mode 100644 www/bayer.png
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Counting objects: 13, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (12/12), done.
Writing objects: 100% (13/13), 6.31 MiB | 2.52 MiB/s, done.
Total 13 (delta 0), reused 0 (delta 0)
remote: error: Trace: 766e9b500a3b49115894e5fb31531c536be93df1ea6ec0ec72860f96ee4c3cc9
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 200.68 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/cfp_green_nexus.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/cfp_green_nexus.git'
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Counting objects: 13, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (12/12), done.
Writing objects: 100% (13/13), 6.31 MiB | 2.72 MiB/s, done.
Total 13 (delta 0), reused 0 (delta 0)
remote: error: Trace: 9c59433b54c5c9008740df2f9dc93e259fadedd3fd5341242895957b56fab530
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 200.68 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/cfp_green_nexus.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/cfp_green_nexus.git'