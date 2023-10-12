git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
git push https://bayer-int:<YOUR_PASSWORD>@github.com/bayer-int/CFP_4.10.git main


git lfs untrack "velocity_product_performance_detail.csv"


git add .gitattributes
git commit -m "Untrack velocity_product_performance_detail.csv from LFS"


git push -f origin main


ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main
Counting objects: 10, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (10/10), 3.34 MiB | 2.55 MiB/s, done.
Total 10 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), completed with 3 local objects.
remote: error: Trace: acdb10cb4410f2ceb9368b7eed2a5ea001d9cb77e27daa05635c8888aebe9d10
remote: error: See https://gh.io/lfs for more information.
remote: error: File velocity_product_performance_detail.csv is 115.84 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
To https://github.com/bayer-int/CFP_4.10.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to 'https://bayer-int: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@github.com/bayer-int/CFP_4.10.git'
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$
