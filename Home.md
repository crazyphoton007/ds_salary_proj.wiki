curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash


git lfs track "*.csv"

git add .
git commit -m "Add large files using Git LFS"


ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/test_cfp$ git reset
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/test_cfp$ git statusOn branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/test_cfp$ git reset -- hard HEAD~1
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/test_cfp$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/test_cfp$
