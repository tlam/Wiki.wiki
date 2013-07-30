1. Restarting apache

        sudo /usr/sbin/apachectl restart
1. Apache default `DocumentRoot` is at `/Library/WebServer/Documents`
1. Install [mtr](http://sdkit.com/tutorial/how-to-install-mtr-on-mac-os-x-lion/)
1. Starting memcached as a daemon

        memcached -d -p 8000

### Creating a new user

    sudo dscl . -create /Users/postgres
    sudo dscl . -create /Users/postgres UserShell /bin/bash
    sudo dscl . -passwd /Users/postgres postgres
    sudo dscl . -create /Users/postgres UniqueID 502
    sudo dscl . -create /Users/postgres PrimaryGroupID 1000
    sudo dscl . -create /Users/postgres NFSHomeDirectory /Users/postgres

View user ids:

    dscl . -list /Users uid