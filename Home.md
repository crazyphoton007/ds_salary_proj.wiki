ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git fetch origin
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (1/1), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/bayer-int/cfp_green_nexus
   1245cda..f56aedf  main       -> origin/main
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git log HEAD..origin/main
commit f56aedfae28ec2be9d67e88813bbe4f504d809af (origin/main, origin/HEAD)
Author: Vikas Shukla <vikasdeep.shukla.ext@bayer.com>
Date:   Sun Dec 17 08:33:01 2023 +0000

    track
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git merge origin/main
Merge made by the 'recursive' strategy.
 .gitattributes | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 .gitattributes
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$