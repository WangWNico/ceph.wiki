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

Replication and Erasure Coding
* Replication
* * Identical copies of each placement group
* * Fast recovery – reads surviving copies
* * Can vary replication factor at any time
* Erasure coding
* * Each placement group “shard” has different slice of data
* * Keeps addition m shards with per-object parity/redundancy
* * A lot more storage saving
* * 1.5x overhead vs 3x overhead
* * Not so good for data recovery
* * Good for large objects that rarely change

Specialized Pools
* Pools usually share devices 
* * maps  between logical pools and physical storage devices
* Elastic, scalable provisioning
* * Deploy hardware to keep up with demand
* Uniform management of devices

RADOS Virtualizes Software
* Virtual pool storage abstractions of variable size
* CRUSH does the algorithm magic
* Clusters do all the storing of data

RGW: RADOS Gateway
* S3 and Swift-compatible object storage
* * API based on REST
* * High-level object storage
* * Similar to Amazon’s history of storage
* Users, buckets, objects
* * ACL-based permissions enforced by RGW
* RGW objects are not the same thing as RADOS objects
* * S3 objects can be very big: GB to TB
* * Stripes data across RADOS objects
* * * Stores data in RADOS
* * * * Updates bucket index pool converts the data then pools the m to data pool rados objects
* * * * RADOS pool and RGW daemons are grouped together to a logical zone
* * * * Can have multiple zones deployed and federated together
* * * * * Associated by replicating user and bucket info (s3 info) 
* * * * * Have different data
* * * * * Similar to Amazon’s global S3
* * * * Geo-Replication
* * * * * Can be one-directional or bi-directional to read and write bucket and data pools
* * * * * Can be implemented in different locations, even different continents
* * Very strong S3 API compatibility 
* * Has functional test suite
* * STS : Security Token Service
* * Encryption (various flavors of API)
* * Compression 
* * CORS and static website hosting
* * Metadata search with ElasticSearch
* * Pub/sub-event stream
* * Multiple storage classes
* * Lifecycle Managment 
* * * Time based 
* * Archive Zone
* * * Keeps archive of all history even when deleted

RBD: RADOS Block Device
* Takes a virtual disk
* Client implemented in KVM and Linux
* * Would take up storage on Linux 
* Snapshots and Clones
* * Snapshots
* * * Read only
* * * Logically linked to the original image
* * Clones
* * * New first-class image
* * * Can be snapshottes, resized, renamed
* * Efficient
* * O(1) creation time
* * Leverage copy-on-write support in RADOS
* * Consume space when data is changed 


