OBJECT:
* RGW (rados gate way)
  *S3 and Swift object storage

BLOCK:
* RBD (Rados block device)
  * virtual disks for VMS, virtual and local

FILE:
* CEPHFS (ceph file system)
   * distributed network posix like semantics

RADOS:
* scalable from the day of installation and continues to be scalable for the future
* Monitor: 
 -> 3-7 per cluster 
* Manager: 
 -> aggregates real-time metrics 
 -> usually implemented as Python modules
* OSD (Object Storage Daemon)
 -> Cooperatively works with other OSDs to make sure things are scrubbed, rebalanced, and secure
 -> small deployment to large deployment

Client/Cluster Architecture:
* understands not talking to single server, but a cluster of servers
* flexibly address all daemons in the system
* application API is the same simple API

Data Placement:
* uses calculated placement - when library stars up, a map is made with description of the structure of the cluster and what servers exist and data is stored with layout
 -> whenever you want to read or write data object, can do calculation 
 -> calculation shows and points to the node where the data is stored 
 -> scales really well to big files

RADOS Data Objects:
* Name 
* Attributes
* Byte data
* Key/value data ("omap")
 -> maps some member of keys to some member of values 
 -> similar to noSQL 
* Objects live in "pools"
 -> high level large grouping of objects for different information sets

* take in a file:
 -> create into objects
 -> pile up bazillion of objects into pools
 -> placement groups : has(obj_name) %pg_num into pgid (labels of placement groups)
 -> OSDs are chunks of data brought out from placement groups 

Placement Groups:
* each individual placement group can be assigned to different-sized devices 
* recovery time of failed disks is quicker since there are replicas placed on surviving devices

CRUSH Algorithm: 
* Pseudo-random placement algorithm to align the hierarchy of storage devices in a Ceph cluster to physical infrastructure
* e.g. Root->Data Center->Row->Rack->Host->OSD
* Inputs: Topology/Hierarchy of System, Pool Parameters (e.g. replication factor (how many backups), placement policy), Placement Group ID
* Output: Order list of OSDs
* Contains 
* Efficient distribution rebalancing proportional to any changes made (e.g if 1 node fails out of 100, roughly 1% of data moves and then repeats CRUSH)
* Supports varying device sizes (e.g. HDDs and SSDs of different sizes receive appropriate amount of data so as to not overfill)