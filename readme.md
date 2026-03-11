## Process : 
1. on github.com - create the repo 
2. Deciding on the transfer protocol 
HTTPS / SSH 
HTTPS : Password token. 
SSH : connect keys : I'll share a guide 
3. Generating password token.
4. Initialize the .git folder 
git init 
5. Add the remote origin - connecting the empty .git to the repo on github 
git remote add origin URL 
git remote -v - confirm the remote origin
6. Staging 
git status - to check current status 
git add . - adds everything 
git add nameoffile  - add specific file 
7. Commit
git commit -m "first initial commit"
8. Push work to github 
git push -u origin <branch>

On HTTPS protocol 
- username 
- token : use personal access token 


#### ON UPDATES 
Staging commands 
git status 
git add .
git commit -m "message"

git push -u origin <branch>