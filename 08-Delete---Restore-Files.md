@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
NOW, if you want to DELETE a tracked files

git rm "index2.php"    #> or simply delete the file inside the FOLDER


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git rm "index2.php"

rm 'index2.php'


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ ls

DICTLogo.jpg  index.php  list.txt  logo.jpeg  toBeIgnored/  toBeIgnored3/


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git status

On branch master

Changes to be committed:

  (use "git restore --staged <file>..." to unstage)

        deleted:    index2.php


@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

RESTORE previously DELETED FILE

git restore "index2.php"

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


Clone a repository

git clone REPOSITORY URL




Reset staging area to the last commit

git reset



@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@



