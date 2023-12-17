curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash


git lfs track "*.csv"

git add .
git commit -m "Add large files using Git LFS"

