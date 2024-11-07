@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


Push the committed changes to a remote directory

git push (REMOTE) (BRANCH)


Download the content from a remote repository

git pull REMOTE


@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

Create a connection to a remote repository

git remote add (NAME) (REPOSITORY URL)



SAMPLE: TO CONNECT TO GIT REPO

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$  git remote add origin https://github.com/bigbytes24/githubz.git



TO TELL WHAT BRANCH TO WHEN PUSH was executed

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git branch -M main


TO PUSH-UPLOAD FILE TO REPO- MAIN BRANCH

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ git push -u origin main

info: please complete authentication in your browser...




AT THIS POINT, AT FIRST, IT WILL ASK (on your Computer) AUTHORIZATION for GIT-ECOSYSTEM

click "AUTHORIZE GIT-ECOSYSTEM" - 


"Authorizing will redirect to

http://127.0.0.1:47244"


> Then CONFIRM your password

> "Authentication Succeeded

> You may now close this tab and return to the application."


Enumerating objects: 27, done.

Counting objects: 100% (27/27), done.

Delta compression using up to 8 threads

Compressing objects: 100% (27/27), done.

Writing objects: 100% (27/27), 166.49 KiB | 18.50 MiB/s, done.

Total 27 (delta 13), reused 0 (delta 0), pack-reused 0 (from 0)

remote: Resolving deltas: 100% (13/13), done.

To https://github.com/bigbytes24/githubz.git

 * [new branch]      main -> main

branch 'main' set up to track 'origin/main'.


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$



> When you refresh your REPO in your COMPUTER, 

> you will see NOW the Uploaded/Committed Files



@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@




