1. Find and kill a zombie process

        ~$ ps l | grep Z
        ~$ kill -9 <PPID>
1. Upgrade the current linux distribution from the CLI:

        apt-get dist-upgrade

1. Restart GUI from the CLI:

        sudo /etc/init.d/gdm restart
1. Install a `.deb` file

        sudo dpkg -i rabbitmq-server_2.1.0-1_all.deb
1. VM not on the network
[[http://www.howtogeek.com/wiki/Fixing_%22Failed_to_bring_up_eth0%22_in_Ubuntu_Virtual_Machine]]
Check the available eth# in with @ifconfig -a@ and use that eth# in the networking file.
1. X session error log:

        /home/tlam/.xsession-errors
1. Private and public key generation
[[https://help.ubuntu.com/community/SSH/OpenSSH/Keys]]
1. List installed packages

        dpkg --get-selections</pre>
1. Codecs not part of the official release
[[https://help.ubuntu.com/community/Medibuntu]]
1. Reading CBR with Comix if your freshly installed `Comix` cannot read `CBR` files.

        sudo apt-get remove unrar
        sudo apt-get remove unrar-free
        sudo apt-get install unrar
1. Completely remove a package and its configuration files

        sudo apt-get purge postgresql
1. ssh with port and alias
    1. In `.bash_profile`, add alias ubuntu='ssh -p 3022 user@localhost'
    1. Reload `.bash_profile` with source `.bash_profile`
    1. `ubuntu`
1. scp with port number

        scp -P 3022  file.zip tlam@localhost:/home/user
1. List opened deleted files

        lsof | grep deleted
1. Check amount of free inodes

        df --inodes .

### VPN

1. Install openconnect:

        sudo apt-get install network-manager-openconnect
1. In the top taskbar, click on the network icon(arrow up, arrow down): VPN Connection > Configure VPN ...
    1. Select Add 
    1. Select VPN, Cisco
    1. Gateway: `vpn.yournetwork.com`
    1. Label it `Your Network`
1. Click on the network icon again, VPN > Your Network
1. Enter your regular auth

For open vpn, use:

        sudo openvpn --config client2.ovpn

### Guest VM

1. Check if VMware tools is running:

        /etc/init.d/vmware-tools status
1. Run VMware tools:

        /etc/init.d/vmware-tools start
1. Run VMware tools as a service:

        sudo service vmware-tools start

### Generating CSR

Generate an insecure key with a 2048-bit key length:

    openssl genrsa -out server.key 2048

Create a CSR:

    openssl req -new -key server.key -out server.csr
References: [[http://www.geotrust.com/resources/csr/apache2.htm]]

### Setup

1. Install SSH

        sudo apt-get install openssh-server
1. Upgrade current OS

        sudo apt-get update && sudo apt-get upgrade

### Email with Exim

1. Install exim: `sudo apt-get install exim4`
1. Configure anytime: `sudo dpkg-reconfigure exim4-config`

### sendmail

1. Create an email file called `test.email`:

        Subject: Testing sendmail
        I am testing sendmail locally.

1. From the terminal:

        sendmail someone@somewhere.com < test.email