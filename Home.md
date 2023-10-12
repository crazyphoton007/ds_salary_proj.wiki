git config lfs.https://github.com/bayer-int/CFP_4.10.git/info/lfs.locksverify false
git push https://bayer-int:<YOUR_PASSWORD>@github.com/bayer-int/CFP_4.10.git main


git lfs untrack "velocity_product_performance_detail.csv"


git add .gitattributes
git commit -m "Untrack velocity_product_performance_detail.csv from LFS"


git push -f origin main


git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main --force

