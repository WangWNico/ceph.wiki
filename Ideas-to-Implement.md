Data Movement: Details about any data migration or rebalancing operations that are currently in progress, including the number of objects or data chunks being moved and their progress. 
-Implement this using the differences between the epochs from running ceph osd dump.
-Look for the difference between the pgs

Balancing Strategy: Information about the specific balancing strategy or algorithm being used by the balancer. This might include the criteria used to determine when data should be moved.
-Find out how invasive and how often the clusters are balanced.

Time Statistics: Timing information that indicates how long the balancer has been active or how long specific operations have taken.


Log or Progress Messages: Detailed log entries or progress updates related to the balancer's actions. This can help administrators track the balancer's activities and diagnose any issues.

Detail: Create detail command with the specifics of the ideas above.

Optimize Result: Instead of "Unable to find further optimization, or pool(s) pg_num is decreasing, or distribution is already perfect", we can be more specific.