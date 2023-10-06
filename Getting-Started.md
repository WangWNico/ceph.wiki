# Requesting for VPN Access for a remote environment using SSH (if allowed by project mentor)
## Prerequisites
* Linux-based operating system OR virtual machine (must be Fedora, Centos 8, RHEL 8, or Ubuntu 20.04+).
## Guide
* Make sure you are in the home directory in your linux terminal. To do this, just type cd and the path would just be a ~. 
* Follow https://wiki.sepia.ceph.com/doku.php?id=vpnaccess until you reach the command output to submit in the ticket. When using “wget,” you may have to add sudo before the command. 
* Find your SSH key. ssh-keygen -t rsa -C "name@email.com"
* Press Enter three times to save the key in a default location specified or you can specify your own file location. There is no need for a passphrase unless you want one to secure it.
* Then CAT the file where your public key is saved. cat /home/USER/ .ssh/id_rsa.pub
* Provide both the command output and SSH public key to your project mentor.
