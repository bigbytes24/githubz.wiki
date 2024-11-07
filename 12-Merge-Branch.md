@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

MERGE BRANCH - make sure to go back to main/master branch before merging



Merge specified branch into the current branch FORM main/master

git merge BRANCH_NAME

git merge FixTemp



genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git merge FixTemp -m "COMMIT: MERGE FixTemp to MAIN - Echo"

Updating 1ce4318..de6b12d

Fast-forward (no commit created; -m option ignored)

 index2.php | 2 +-

 1 file changed, 1 insertion(+), 1 deletion(-)





genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (master)

$ git log --oneline

de6b12d (HEAD -> master, FixTemp) COMMIT: FixTemp Branch - edit Echo

e2f1718 COMMIT: FixTemp Branch - edit Echo

1ce4318 COMMIT: rename DICT_logo

2363ead COMMIT: Edit .GitIgnore - ADD DICTLogo.jpg

f1559bc UPDATED index.php - direct commit

d2ffb8b MY FIRST COMMIT 2024




NOTE NOTE NOTE:

A merge between two local branches of your local repo should not require any "remote" (which is a reference to an upstream repo URL)

So, if you want to merge another local branch into your current checked out branch, don't just type git merge (which would trigger the fatal: No remote for the current branch. error message)

Type:

git merge anotherBranch


You will need to add a remote later if you want to push to an upstream repo.

END NOTE:

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

