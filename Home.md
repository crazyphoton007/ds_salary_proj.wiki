ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        GPP_PRODUCT_TRAIT.csv_last_modified_.txt
        NOT_SURE_WHERE_IS_APP_DIR/
        V_GLOBAL_GPP_ALLOWED_USER.csv_last_modified_.txt
        V_GPP_USER_LOG.csv_last_modified_.txt
        velocity_product_performance_detail.csv
        velocity_product_performance_detail.csv_last_modified_.txt

nothing added to commit but untracked files present (use "git add" to track)
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git add .
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git commit -m "large file"
[main 4581352] large file
 13 files changed, 1263348 insertions(+)
 create mode 100644 GPP_PRODUCT_TRAIT.csv_last_modified_.txt
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/GPP_PRODUCT_TRAIT.csv
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/GPP_PRODUCT_TRAIT.csv_last_modified_.txt
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/V_GLOBAL_GPP_ALLOWED_USER.csv
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/V_GLOBAL_GPP_ALLOWED_USER.csv_last_modified_.txt
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/V_GPP_USER_LOG.csv
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/V_GPP_USER_LOG.csv_last_modified_.txt
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/velocity_product_performance_detail.csv
 create mode 100644 NOT_SURE_WHERE_IS_APP_DIR/velocity_product_performance_detail.csv_last_modified_.txt
 create mode 100644 V_GLOBAL_GPP_ALLOWED_USER.csv_last_modified_.txt
 create mode 100644 V_GPP_USER_LOG.csv_last_modified_.txt
 create mode 100644 velocity_product_performance_detail.csv
 create mode 100644 velocity_product_performance_detail.csv_last_modified_.txt
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
To https://github.com/bayer-int/cfp_green_nexus.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/bayer-int/cfp_green_nexus.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$ git push origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
To https://github.com/bayer-int/cfp_green_nexus.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/bayer-int/cfp_green_nexus.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
ubuntu@run-657d44d7de9fd03353e03a77-9dt8r:/mnt/cfp_green_nexus$