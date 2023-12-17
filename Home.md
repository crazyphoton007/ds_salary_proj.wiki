ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Counting objects: 18, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (17/17), done.
Writing objects: 100% (18/18), 6.31 MiB | 2.71 MiB/s, done.
Total 18 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), done.
remote: error: Trace: 7583cf135b2621ee92e1034bed072d09b9208e827006f6159613eab6d70cc8d3
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 200.68 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/cfp_green_nexus.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/cfp_green_nexus.git'
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git rm velocity_product_performance_detail.csv
fatal: pathspec 'velocity_product_performance_detail.csv' did not match any files
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$