# Setting up Ubuntu on your ARM-based Mac

You will need a VM to run a Linux. There are different VMs that support ARM-based Macs to run Ubuntu. Namely, I tried Parallels Desktop, but it requires a subscription with a free 30-day trial. Thus, I switched over to UTM (with a $10 one-time purchase) which can be downloaded on the Apple App Store for Mac. 
<img width="689" alt="image" src="https://github.com/WangWNico/ceph/assets/79276898/a6e6f771-1442-4f9b-87f9-e9de377fbbe6">
* You will also need to download an Ubuntu iso image here:
** https://ubuntu.com/download/desktop

* When you run UTM, you can virtualize and select the downloaded Ubuntu iso image, and select the desired memory and storage to create the Ubuntu VM. 
* Then run Ubuntu and setup, if the Ubuntu terminal appears after the initial setup, you can download the Ubuntu GUI using: sudo apt install ubuntu-desktop. 
* Then restart the VM in UTM using the left arrow in the top left corner.
<img width="280" alt="image" src="https://github.com/WangWNico/ceph/assets/79276898/222ccaa8-ce33-41d0-bd9b-1d42abd52e4a">


# Checking out the Source

Clone the ceph/ceph repository from github by running the following command on a system that has git installed:

git clone git@github.com:ceph/ceph
Alternatively, if you are not a github user, you should run the following command on a system that has git installed:

git clone https://github.com/ceph/ceph.git
When the ceph/ceph repository has been cloned to your system, run the following commands to move into the cloned ceph/ceph repository and to check out the git submodules associated with it:

`cd ceph
git submodule update --init --recursive`
