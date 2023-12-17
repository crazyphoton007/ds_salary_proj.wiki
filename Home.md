curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash


git lfs track "*.csv"

git add .
git commit -m "Add large files using Git LFS"


ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$ git rm --cached velocity_product_performance_detail.csv
rm 'velocity_product_performance_detail.csv'
ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$ git commit -m "removed"
[main 59f1ade] removed
 1 file changed, 3 deletions(-)
 delete mode 100644 velocity_product_performance_detail.csv
ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$ git push origin main
TTY detected. Printing informational message about logging configuration. Logging configuration loaded from '/etc/rstudio/logging.conf'. Logging to '/home/ubuntu/.local/share/rstudio/log/rpostback.log'.
TTY detected. Printing informational message about logging configuration. Logging configuration loaded from '/etc/rstudio/logging.conf'. Logging to '/home/ubuntu/.local/share/rstudio/log/rpostback.log'.
Uploading LFS objects: 100% (5/5), 211 MB | 0 B/s, done.                                                                                                                          
Enumerating objects: 41, done.
Counting objects: 100% (41/41), done.
Delta compression using up to 8 threads
Compressing objects: 100% (31/31), done.
Writing objects: 100% (39/39), 6.38 MiB | 2.76 MiB/s, done.
Total 39 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), done.
remote: error: Trace: ca9b15c4948515d65a2818b96ef51b14a3cc1c461b9b1c156600f7de20be46b7
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 200.68 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/CTP_Green_Nexus.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/CTP_Green_Nexus.git'
ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$