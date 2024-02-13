git branch -m master prod
git fetch origin
git branch -u origin/prod prod
git remote set-head origin -a
