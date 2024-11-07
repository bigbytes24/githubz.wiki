
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

DELETE BRANCH

git branch -d BRANCH_NAME

git branch -d FixTemp

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@




@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

BRANCH AUTO SWICTH AND CREATE AT THE SAME TIME

git switch -c UpdateText         #> the -c will create the new branch.


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git switch -c NewBranch

Switched to a new branch 'NewBranch'


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (NewBranch)

$ git branch

  FixTemp

* NewBranch

  master




@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@




@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

MERGE FAILED - DUE TO MAIN and other branch to merge has been MODIFIED


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git merge NewBranch -m "Merge NewBranch and Master"

Auto-merging index.php

CONFLICT (content): Merge conflict in index.php

Automatic merge failed; fix conflicts and then commit the result.


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master|MERGING)

$


NOTE NOTE NOTE!!

MASTER MERGING WILL RESULT:




The file itself will have ahh notification, that will ask to which will be accepted.


JUST DELETE, Unwanted Branch text..  SAVE the File then Commit


OR USING VSCODE - Just click Accept bla bla bla.... then commit


END NOTE!

