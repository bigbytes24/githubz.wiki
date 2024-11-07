@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

Download the content from a remote repository

git pull origin BRANCH_NAME



sample:

git pull origin main



genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ ls

NewLogo.jpg  index.php  index2.php  list.txt  logo.jpeg  toBeIgnored/  toBeIgnored3/


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ git status

On branch main

Your branch is up to date with 'origin/main'.


nothing to commit, working tree clean


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ git pull origin main

remote: Enumerating objects: 8, done.

remote: Counting objects: 100% (8/8), done.

remote: Compressing objects: 100% (7/7), done.

remote: Total 7 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)

Unpacking objects: 100% (7/7), 3.49 KiB | 187.00 KiB/s, done.

From https://github.com/bigbytes24/githubz

 * branch            main       -> FETCH_HEAD

   10eb0d0..81a0c6e  main       -> origin/main

Updating 10eb0d0..81a0c6e

Fast-forward

 NewLogo.jpg => DICT_Logo.jpg | Bin

 1 file changed, 0 insertions(+), 0 deletions(-)

 rename NewLogo.jpg => DICT_Logo.jpg (100%)


genki@Genki_Des MINGW64 /c/xampp/htdocs/githubz (main)

$ ls

DICT_Logo.jpg  index.php  index2.php  list.txt  logo.jpeg  toBeIgnored/  toBeIgnored3/



@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@


