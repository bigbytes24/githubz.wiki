@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


ADD / INCLUDE FOLDERS


> To include folder,

> just "git add" the file from a sub folder to be tracked

> just commit the file from the sub folder to the LOCAL STAGING REPO

> then "git push" the file (or all tracked file) to the REMOTE REPO

> refresh GITHUB

> it will automatically create a its SUBFOLDER for that particular file.




SAMPLE: - use of "-f" to force add

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz/toBeIgnored3 (main)

$ git add -f list23.txt


SAMPLE: COMMIT

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz/toBeIgnored3 (main)

$ git commit -m "COMMIT: list23.txt from subFolder"

[main 10eb0d0] COMMIT: list23.txt from subFolder

 1 file changed, 24 insertions(+)

 create mode 100644 toBeIgnored3/list23.txt


THEN PUSH:

genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ git push -u origin main


Enumerating objects: 5, done.

Counting objects: 100% (5/5), done.

Delta compression using up to 8 threads

Compressing objects: 100% (3/3), done.

Writing objects: 100% (4/4), 897 bytes | 897.00 KiB/s, done.

Total 4 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)

remote: Resolving deltas: 100% (1/1), completed with 1 local object.

To https://github.com/bigbytes24/githubz.git

   1a6d13d..10eb0d0  main -> main

branch 'main' set up to track 'origin/main'.


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$




> refresh GITHUB

> it will automatically create a its SUBFOLDER for that particular file.


@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@




@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


GIT PUSH INCLUDING DIFFERENT BRANCH




genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)


$ git push --all


Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)


To https://github.com/bigbytes24/githubz.git


 * [new branch]      FixTemp -> FixTemp


 * [new branch]      NewBranch -> NewBranch



genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)


$



> refresh the GITHUB from your computer, 


> You will see all branch now are available in GITHUB


@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


