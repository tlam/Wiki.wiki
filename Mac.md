1. Restarting apache

        sudo /usr/sbin/apachectl restart
1. Apache default `DocumentRoot` is at `/Library/WebServer/Documents`
1. Install [mtr](http://sdkit.com/tutorial/how-to-install-mtr-on-mac-os-x-lion/)
1. Starting memcached as a daemon

        memcached -d -p 8000