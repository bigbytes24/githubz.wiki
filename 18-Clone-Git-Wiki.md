# How to clone and update github wiki



This is a simple note.

A classic way to clone locally, update and push github wiki.


Make a folder somewhere (not raccomended the main project folder)



Open terminal an write:


cd YOUR_PROJECT_FOLDER


It's not raccomended the main repository project folder. Clone in a wrap folder all



After inside YOUR_PROJECT_FOLDER, in terminal


git clone https://github.com/YOUR_ACCOUNT_OR_ORGANIZATION/YOUR_REPOSITORY_NAME.wiki.git



Mod your cloned wiki file for a test



update (push) on original github:


git add .

git commit -m "a summary message or motivation of update"

git push


or more compact (onlylinux)...

git add . && git commit -m" " && git push



==========================================
SAMPLE (MAKE SURE YOU ARE IN YOUR PROJECT DIRECTORY)
======
genki@Genki_Des MINGW64 ~

$ git clone https://github.com/bigbytes24/githubz.wiki.git

Cloning into 'githubz.wiki'...

remote: Enumerating objects: 98, done.

remote: Counting objects: 100% (98/98), done.

remote: Compressing objects: 100% (96/96), done.

remote: Total 98 (delta 36), reused 0 (delta 0), pack-reused 0 (from 0)

Receiving objects: 100% (98/98), 15.64 KiB | 1.12 MiB/s, done.

Resolving deltas: 100% (36/36), done.


genki@Genki_Des MINGW64 ~

$


