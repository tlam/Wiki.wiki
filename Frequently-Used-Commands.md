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
1. Trace and ping together or online http://www.websitepulse.com/help/testtools.mtr-test.html:

        mtr stackoverflow.com
1. Show which processes are using a file, sometimes it only works with sudo

        fuser logfile.log
1. Testing slow response from website

        time curl -v https:/example.com
1. Get public IP from server:

        dig TXT +short o-o.myaddr.l.google.com @ns1.google.com
1. Check network connection to a rabbitmq server

        nc -v somequeue 5672
1. Check deleted opened files

        lsof | grep deleted
1. Check inodes usage

        df -i

### vi

1. .vimrc

        set tabstop=4
        set shiftwidth=4
        set expandtab
        set autoindent
        set re=0
        set mouse=r
        filetype plugin indent on
        syntax on
1. Delete all lines with keywords:

        :g/somekeywords/d
1. Search and replace

        :%s/search_string/replacement_string/g
1. Remove `^M` characters:

        :%s/[ctrlkey+v and ctrl-key+M]//g
1. Copy entire file to clipboard(Mac):

        :%w !pbcopy
1. If the colour scheme is too bright on a white background, try the following colour scheme under `.vimrc`:

        colorscheme delek

### Vim Pathogen

1. Create the folder `.vim/bundle` if it does not exist
1. From `.vim/bundle`, install `vim-pathogen`:

        git clone https://github.com/tpope/vim-pathogen.git
1. In your `.vimrc` file, add the following to the top:

         " enable vim-pathogen
         runtime bundle/vim-pathogen/autoload/pathogen.vim
         execute pathogen#infect()
1. You can then install custom themes such as [onedark](https://github.com/joshdick/onedark.vim) under `.vim/bundle` with:

        git clone https://github.com/joshdick/onedark.vim
1. Activate the theme by adding the following in your `.vimrc`:

        colorscheme onedark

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
1. Speed improvement on Mac.  If your mac runs VMWare Fusion and the laptop is slow, shut down printer sharing.

    1. Select VMWare Fusion
    1. Virtual Machines > Settings > Printer
    1. Toggle `Share Mac printers with Linux` to `OFF`

### Regular expression tester

[Regex 101](http://regex101.com/)

### RabbitMQ

Check for any pending messages:

    sudo rabbitmqctl list_queues name messages messages_unacknowledged messages_ready consumers

### SASS

In case of the following error `Error: File to import not found or unreadable: compass`, set the `SASS_PATH`:

    export SASS_PATH=$BASE/static:$BASE/other_locations

### Virtual Box

Use `Bridged Adapter` to allow ssh into the guest vm.
Another way: http://stackoverflow.com/questions/5906441/how-to-ssh-to-a-virtualbox-guest-externally-through-a-host

### Vagrant - Run specific tags

In the `Vagrantfile`, set the tags

    ansible.tags = "some-task"

Running `vagrant provision` will only run `some-task`

Alternatively:

    ANSIBLE_TAGS="some-tasks"; vagrant provision

### Ansible

Private keys can have their new line characters preserved by storing them between single quotes in the vault file, for example:

    private_key: '----PRIVATE KEY---- abc\n123\ndef\n---'

### ZSH

- https://medium.com/@satriajanaka09/setup-zsh-oh-my-zsh-powerlevel10k-on-ubuntu-20-04-c4a4052508fd
- https://medium.com/@shivam1/make-your-terminal-beautiful-and-fast-with-zsh-shell-and-powerlevel10k-6484461c6efb