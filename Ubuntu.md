1. Find and kill a zombie process

        ~$ ps l | grep Z
        ~$ kill -9 <PPID>
1. Upgrade the current linux distribution from the CLI:

        apt-get dist-upgrade

1. Restart GUI from the CLI:

        sudo /etc/init.d/gdm restart
# Install a @.deb@ file
<pre>sudo dpkg -i rabbitmq-server_2.1.0-1_all.deb</pre>
# VM not on the network
[[http://www.howtogeek.com/wiki/Fixing_%22Failed_to_bring_up_eth0%22_in_Ubuntu_Virtual_Machine]]
Check the available eth# in with @ifconfig -a@ and use that eth# in the networking file.
# X session error log:
<pre>/home/tlam/.xsession-errors</pre>
# Private and public key generation
[[https://help.ubuntu.com/community/SSH/OpenSSH/Keys]]
# List installed packages
<pre>dpkg --get-selections</pre>
# Codecs not part of the official release
[[https://help.ubuntu.com/community/Medibuntu]]
# Reading CBR with Comix
If your freshly installed `Comix` cannot read `CBR` files.
<pre>
sudo apt-get remove unrar
sudo apt-get remove unrar-free
sudo apt-get install unrar
</pre>

h3. VPN

System > Preferences > Network Connections > VPN

h3. Guest VM

# Check if VMware tools is running:
<pre>/etc/init.d/vmware-tools status</pre>
# Run VMware tools:
<pre>/etc/init.d/vmware-tools start</pre>
# Run VMware tools as a service:
<pre>sudo service vmware-tools start</pre>

h3. Generating CSR

Generate an insecure key with a 2048-bit key length:
<pre>openssl genrsa -out server.key 2048</pre>

Create a CSR:
<pre>openssl req -new -key server.key -out server.csr</pre>
References: [[http://www.geotrust.com/resources/csr/apache2.htm]]

h3. Setup

# Install SSH
<pre>sudo apt-get install openssh-server</pre>
# Upgrade current OS
<pre>sudo apt-get update && sudo apt-get upgrade</pre>

h3. Email with Exim

# Install exim: @sudo apt-get install exim4@
# Configure anytime: @sudo dpkg-reconfigure exim4-config@