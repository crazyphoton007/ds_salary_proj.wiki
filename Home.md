ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ sudo apt-get install git-lfs
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following NEW packages will be installed:
  git-lfs
0 upgraded, 1 newly installed, 0 to remove and 160 not upgraded.
Need to get 2,129 kB of archives.
After this operation, 7,662 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic/universe amd64 git-lfs amd64 2.3.4-1 [2,129 kB]
Fetched 2,129 kB in 1s (2,973 kB/s)
debconf: unable to initialize frontend: Dialog
debconf: (No usable dialog-like program is installed, so the dialog based frontend cannot be used. at /usr/share/perl5/Debconf/FrontEnd/Dialog.pm line 76, <> line 1.)
debconf: falling back to frontend: Readline
Selecting previously unselected package git-lfs.
(Reading database ... 73390 files and directories currently installed.)
Preparing to unpack .../git-lfs_2.3.4-1_amd64.deb ...
Unpacking git-lfs (2.3.4-1) ...
Setting up git-lfs (2.3.4-1) ...
Processing triggers for man-db (2.8.3-2ubuntu0.1) ...
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git lfs install
Updated git hooks.
Git LFS initialized.
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git lfs track "velocity_product_performance_detail.csv"
Tracking "velocity_product_performance_detail.csv"
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git add .gitattributes
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git commit -m "track large files"
[main 760f88d] track large files
 1 file changed, 1 insertion(+)
 create mode 100644 .gitattributes
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Remote "origin" does not support the LFS locking API. Consider disabling it with:
  $ git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
Git credentials for https://github.com/bayer-int/CFP_4.10.git not found:
exec: "rpostback-askpass": executable file not found in $PATH
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.10.git'
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$