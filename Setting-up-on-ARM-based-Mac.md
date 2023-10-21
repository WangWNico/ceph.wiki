# Setting up Ubuntu on your ARM-based Mac

You will need a VM to run a Linux distribution. 
There are different VMs that support ARM-based Macs to run Ubuntu. 
Namely, I tried Parallels Desktop, but it requires a subscription with a free 30-day trial. 
Thus, I switched over to UTM (with a $10 one-time purchase) which can be downloaded on the Apple App Store for Mac. 

<img width="689" alt="image" src="https://github.com/WangWNico/ceph/assets/79276898/a6e6f771-1442-4f9b-87f9-e9de377fbbe6">

* You will also need to download an Ubuntu iso image here:
* * https://ubuntu.com/download/desktop

* When you run UTM, you can virtualize and select the downloaded Ubuntu iso image, and select the desired memory and storage to create the Ubuntu VM. 
* Then run Ubuntu and setup, if the Ubuntu terminal appears after the initial setup, you can download the Ubuntu GUI using: sudo apt install ubuntu-desktop. 
* Then restart the VM in UTM using the left arrow in the top left corner.
<img width="280" alt="image" src="https://github.com/WangWNico/ceph/assets/79276898/222ccaa8-ce33-41d0-bd9b-1d42abd52e4a">


# Checking out the Source

Clone the ceph/ceph repository from github by running the following command on a system that has git installed:

`git clone git@github.com:ceph/ceph`
Alternatively, if you are not a github user, you should run the following command on a system that has git installed:

`git clone https://github.com/ceph/ceph.git`
When the ceph/ceph repository has been cloned to your system, run the following commands to move into the cloned ceph/ceph repository and to check out the git submodules associated with it:

`cd ceph`
`git submodule update --init --recursive`

# Setting Up a VPN and SSH Key
Follow the instructions provided:
https://wiki.sepia.ceph.com/doku.php?id=vpnaccess

Requesting Access 
* file a ticket requesting access at https://tracker.ceph.com/projects/lab/issues/new?issue[tracker_id]=3
* Select Sepia Lab Access Request for the Issue Template

In the Linux terminal follow the following commands 
1. `sudo [apt-get|yum] install openvpn`

2. `sudo mkdir -p /run/openvpn`

3. `## Fedora 28 and later`
   `cd /etc/openvpn/client`

4. `## All others`
   `cd /etc/openvpn`

5. `## filedump.ceph.com is temporarily unavailable; contact akraitma@redhat.com or dmick@redhat.com regarding this file - sepia-vpn-client.tar.gz`
   * `sudo wget https://filedump.ceph.com/sepia-vpn-client.tar.gz`
   * `sudo tar zxvf sepia-vpn-client.tar.gz`

* At this point you should get in contact with a ceph admin requesting they add your generated SSH key along with your Sepia login email

* *  To find your SSH key enter this command in Ubuntu: `ssh-keygen -t rsa -C "name@email.com"`

* *  Press Enter three times to save the key in a default location specified or you can specify your own file location.

* * There is no need for a passphrase unless you want one to secure it. 

* * *  FORGETTING THIS PASSPHRASE MAY RESULT IN INABILITY TO SUCCESSFULLY CONNECT TO THE SSH AGENT 

* * Then CAT the file where your public key is saved. cat /home/USER/ .ssh/id_rsa.pub


