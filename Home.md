git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
git push https://bayer-int:<YOUR_PASSWORD>@github.com/bayer-int/CFP_4.10.git main


git lfs untrack "velocity_product_performance_detail.csv"


git add .gitattributes
git commit -m "Untrack velocity_product_performance_detail.csv from LFS"


git push -f origin main



ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Remote "origin" does not support the LFS locking API. Consider disabling it with:
  $ git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
Git credentials for https://github.com/bayer-int/CFP_4.10.git not found:
exec: "rpostback-askpass": executable file not found in $PATH
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.10.git'
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git push https://bayer-int:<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@github.com/bayer-int/CFP_4.10.git main
bash: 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@github.com/bayer-int/CFP_4.10.git: No such file or directory