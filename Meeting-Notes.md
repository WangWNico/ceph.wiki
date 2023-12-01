# Meeting Notes - 2023-09-26

Explain project details
Help set up dev environments
Agree on a timeline
Discuss deliverables

https://github.com/ceph/ceph/blob/main/src/pybind/mgr/balancer/module.py -- code you want to check out

Important ceph commands:
Check the status of your cluster: ./bin/ceph -s
Check balancer status: ./bin/ceph balancer status
Stop your cluster: ../src/stop.sh (good practice after you're done playing with the cluster)
Restart the mgr daemon: ./bin/init-ceph restart mgr (do if you want to test out a code change you made in the balancer)
Run 'nproc" to see how many processers you have to compile your project, and then specify a slightly lower amount:
ninja vstart -j(ncproc - a bit)
Working on a shared branch (don't worry about this for now; Laura will guide you through it)


# Meeting Notes - 2023-10-03
Recording: https://drive.google.com/file/d/1BcrUELCXJc0V42xvs0VEhXPSKW4pZpAM/view

Follow these steps for VPN access: https://wiki.sepia.ceph.com/doku.php?id=vpnaccess
Relevant tracker ticket: https://tracker.ceph.com/issues/63084

Student action items:
Watch "Intro to Ceph" video: https://youtu.be/PmLPbrf-x9g?si=Zhrv9Nb6DR7rQKbd
Read this page on Balancer design: https://docs.ceph.com/en/reef/dev/balancer-design/
The goal is to get a better understanding of what Ceph is and how balancing works at a high level, which will help with your poster project.



Student action items:
Experiment with a vstart cluster
Experiment with the balancer commands
Try committing something and pushing it to your local repository (so you can get comfortable sharing a link to your work)
Get familiar with the balancer code (linked above)

Laura action items:
Set up students with sepia lab computers to help with compile time

# Meeting Notes - 2023-10-10
Recording: https://drive.google.com/file/d/1PGp841k0BW61DVbeXDhQ6h5lfmFgaVSb/view?usp=sharing

https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account

When collaborating in git:
git checkout <your local branch>
Always pull changes from the remote repo first!
git pull <remote repo> <remote branch> --rebase
If conflicts, make sure to resolve:
Open the file (i.e. with vim)
Search for "HEAD"
Change the line so no conflicts; remove "HEAD" and surrounding lines
Save and exit file
Add file (git add <file name>)
git rebase --continue
Finally, push your changes: `git push <remote repo> <remote branch>`
If no conflicts,
Make commit as usual
git push <remote repo> <remote branch>

