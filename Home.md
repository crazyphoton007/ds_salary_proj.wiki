git filter-branch --force --index-filter \
'git rm --cached --ignore-unmatch velocity_product_performance_detail.csv' \
--prune-empty --tag-name-filter cat -- --all


git push origin main --force
