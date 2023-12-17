ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git rm velocity_product_performance_detail.csv
fatal: pathspec 'velocity_product_performance_detail.csv' did not match any files
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git status
On branch main
Your branch is ahead of 'origin/main' by 3 commits.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        NOT_SURE_WHERE_IS_APP_DIR/
        velocity_product_performance_detail.csv

nothing added to commit but untracked files present (use "git add" to track)
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ find . -name "velocity_product_performance_detail.csv"
./velocity_product_performance_detail.csv
./NOT_SURE_WHERE_IS_APP_DIR/velocity_product_performance_detail.csv
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git rm /mnt/cfp_green_nexus/velocity_product_performance_detail.csv
fatal: pathspec '/mnt/cfp_green_nexus/velocity_product_performance_detail.csv' did not match any files
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$