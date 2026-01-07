git init 
git add .
git status
git commit -m "Initial commit"
git remote add origin https://github.com/{{userName}}/{{repository-Name}}.git
git remote -v
git branch -M main
git push -u origin main
git branch new
git checkout -b new