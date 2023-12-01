Meeting Notes - 2023-09-26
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


Student action items:
Experiment with a vstart cluster
Experiment with the balancer commands
Try committing something and pushing it to your local repository (so you can get comfortable sharing a link to your work)
Get familiar with the balancer code (linked above)

Laura action items:
Set up students with sepia lab computers to help with compile time