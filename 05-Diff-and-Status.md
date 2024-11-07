NOW IF YOU MODIFY TO A FILE- file status will become M or Modified and

you need to add it again to STAGING LEVEL, to record the modification and

continue tracking the file.


Check the unstaged changes

git diff


sample: index.php has been modified. files saved

git status   #> index.php is in modified status / unstage the file

git diff  #> to check the difference on the modification

git add index.php  #> to accept modification and continue tracking the file/back to staging

git status   #> to check tracked/untracked files
