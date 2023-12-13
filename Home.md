ubuntu@run-65793753dea1172dfb55fc0a-jq2t8:/mnt$ sudo apt-get update 
Hit:1 https://cloud.r-project.org/bin/linux/ubuntu focal-cran40/ InRelease
Hit:2 http://security.ubuntu.com/ubuntu focal-security InRelease                                                                                                                                                         
Get:3 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]                                                                                                                                                           
Hit:4 https://deb.nodesource.com/node_18.x focal InRelease                                                                                                                                                                                         
Hit:5 http://archive.ubuntu.com/ubuntu focal InRelease                                                                                                                                                          
Hit:6 http://ppa.launchpad.net/cran/libgit2/ubuntu focal InRelease                                                                             
Hit:7 http://archive.ubuntu.com/ubuntu focal-updates InRelease                                                   
Err:3 https://dl.yarnpkg.com/debian stable InRelease                                                             
  The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx>
Hit:8 http://ppa.launchpad.net/deadsnakes/ppa/ubuntu focal InRelease                                             
Hit:9 http://apt.postgresql.org/pub/repos/apt focal-pgdg InRelease                                               
Hit:10 http://archive.ubuntu.com/ubuntu focal-backports InRelease                          
Hit:11 https://packagecloud.io/github/git-lfs/ubuntu focal InRelease
Fetched 17.1 kB in 1s (20.8 kB/s)
Reading package lists... Done
W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: https://dl.yarnpkg.com/debian stable InRelease: The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx>
W: Failed to fetch https://dl.yarnpkg.com/debian/dists/stable/InRelease  The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx>
W: Some index files failed to download. They have been ignored, or old ones used instead.