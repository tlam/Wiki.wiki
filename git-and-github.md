## git

[More commands](http://help.github.com/git-cheat-sheets/)

1. Remove file from index

        git rm --cached indexed_file
1. Cloning from remote ssh with a specific port 1234

        git clone ssh://username@10.123.45.67:1234/home/username/project
1. Checking out from master

        git fetch; git checkout -f origin/master
1. Restore an uncommitted deleted file, `deleted_file.py`:

        git reset -- deleted_file.py
        git checkout -- deleted_file.py
1. Stash local change while updating tree:

        git stash --patch
Press `a` to stash the change you want and `d` to skip over the change you don't want stashed.  `git pull` and `git stash pop` can be followed to get the latest tree and merge the old change back.
