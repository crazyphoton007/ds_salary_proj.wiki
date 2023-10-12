git rebase -i 00b0d65^
git rm velocity_product_performance_detail.csv
git commit --amend

git rebase --continue

git push "https://bayer-int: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@github.com/bayer-int/CFP_4.10.git" main --force

ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git rebase -i 00b0d65^
Cannot rebase: You have unstaged changes.
Please commit or stash them.
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$ git rm velocity_product_performance_detail.csv
error: the following file has local modifications:
    velocity_product_performance_detail.csv
(use --cached to keep the file, or -f to force removal)
ubuntu@run-6528513007a93600abc26fa0-dflmj:/mnt/CFP_4.10$