curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash


git lfs track "*.csv"

git add .
git commit -m "Add large files using Git LFS"


git filter-branch --force --index-filter \
"git rm --cached --ignore-unmatch velocity_product_performance_detail.csv" \
--prune-empty --tag-name-filter cat -- --all

git push origin main --force


git reflog expire --expire=now --all
git gc --prune=now
