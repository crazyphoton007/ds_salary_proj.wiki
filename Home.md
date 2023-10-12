git rebase -i 00b0d65^
git rm velocity_product_performance_detail.csv
git commit --amend

git rebase --continue

git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main --force

git stash
git rebase -i 00b0d65^
git rm velocity_product_performance_detail.csv
git commit --amend
git rebase --continue
git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main --force
git stash pop
