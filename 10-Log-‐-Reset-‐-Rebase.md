List the commit history

git log

git log --oneline

git log -p            #> detailed log



@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

JUMP BACK TO PREVIOUS COMMIT - LIKE SYSTEM RESTORE

sample:


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git log --oneline

1ce4318 (HEAD -> master) COMMIT: rename DICT_logo

2363ead COMMIT: Edit .GitIgnore - ADD DICTLogo.jpg

f1559bc UPDATED index.php - direct commit

d2ffb8b MY FIRST COMMIT 2024




genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git reset f1559bc


@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@



@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

REBASING - REBASE  - rearrange commits

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

