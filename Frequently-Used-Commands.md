1. Grepping multiple keywords(CRITICAL, ERROR or WARNING) from a file:

        grep -E "CRITICAL|ERROR|WARNING" log.txt
1. Remove all files of a specific extension:

        find . -name "*.pyc" | xargs rm
1. Testing a new domain name
In @/etc/hosts@, set the server's IP to the new domain name:

        xx.xxx.xx.xx  my-new-domain-name.com
1. Delete files older than 5 days

        find . -name "*.css" -mtime +5 -delete
1. Find for a specific pattern(`Country`) in a file(`*.py`) and excluding searching in a specific folder(`migrations`)

        find . -name "*migrations*" -prune -o -name "*.py" -print | xargs grep "Country"
1. Tar and gzip a folder

        tar -cvf my_folder.tar my_folder/
        gzip my_folder.tar
1. Changing default subversion user
 * Remove the file containing the current user from @.subversion/auth/svn.simple@
 * Run an svn up and specify the new username
1. Search for a keyword in specific files

        find . -name "*.py" -print | xargs grep "print" -n
1. Determine public IP

        curl http://api.externalip.net/ip
1. Top - The three load-average values in the first line of top output are the 1-minute, 5-minute and 15-minute average.
1. Unzip a bz2

        tar -xvjpf somepackage.tar.bz2
1. Running memcached on Mac

        memcached -d -p 11211
1. Find all symlinks from the current directory:

        find . -type l -exec ls -l {} \;
1. Trace and ping together:

        mtr stackoverflow.com
1. Show which processes are using a file, sometimes it only works with sudo

        fuser logfile.log
1. Testing slow response from website

        time curl -v https:/example.com

### vi

1. .vimrc

        set tabstop=4
        set shiftwidth=4
        set expandtab
        set autoindent
1. Delete all lines with keywords:

        :g/somekeywords/d
1. Search and replace

        :%s/search_string/replacement_string/g
1. Remove `^M` characters:

        :%s/[ctrlkey+v and ctrl-key+M]//g


### git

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

### Apache

Could not reliably determine the server's fully qualified domain name, using 127.0.0.1 for ServerName


Assuming your server has hostname `lnx-something` and IP `a.b.c.d`, add the following line in `/etc/hosts`:

        a.b.c.d lnx-something

### Understanding Apache, SSL, VirtualHost

1. [NameBasedSSLVHosts](http://wiki.apache.org/httpd/NameBasedSSLVHosts)
1. [CommonMisconfigurations](http://wiki.apache.org/httpd/CommonMisconfigurations)
1. [SSL vhosts](http://httpd.apache.org/docs/2.2/ssl/ssl_faq.html#vhosts2)
1. [NameBasedSSLVHostsWithSNI](http://wiki.apache.org/httpd/NameBasedSSLVHostsWithSNI)

### VMWare

1. A VM can made accessible to a network by:

        Virtual Machine > Settings > Network
Change the network adapter is configured to: `Connect directly to the physical network (Bridged) Using: Autodetect`