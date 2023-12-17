curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash


git lfs track "*.csv"

git add .
git commit -m "Add large files using Git LFS"


ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$ git push origin main
TTY detected. Printing informational message about logging configuration. Logging configuration loaded from '/etc/rstudio/logging.conf'. Logging to '/home/ubuntu/.local/share/rstudio/log/rpostback.log'.
TTY detected. Printing informational message about logging configuration. Logging configuration loaded from '/etc/rstudio/logging.conf'. Logging to '/home/ubuntu/.local/share/rstudio/log/rpostback.log'.
Uploading LFS objects: 100% (5/5), 211 MB | 79 MB/s, done.                                                                                                                        
Enumerating objects: 39, done.
Counting objects: 100% (39/39), done.
Delta compression using up to 8 threads
Compressing objects: 100% (29/29), done.
Writing objects: 100% (37/37), 6.38 MiB | 2.83 MiB/s, done.
Total 37 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), done.
remote: error: Trace: 3b6f099b9866b890dcd5b23ec8e32e17971d4040898d38dab96b7f3348ce74af
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 200.68 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/CTP_Green_Nexus.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://github.com/bayer-int/CTP_Green_Nexus.git'
ubuntu@run-657ead144744d16e9a21a719-76zbg:/mnt/CTP_Green_Nexus$ 