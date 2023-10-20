show current evaluations

`./bin/ceph balancer eval-verbose`

set max deviation for pgs

`./bin/ceph config get mgr mgr/balancer/upmap_max_deviation`
<br>
`./bin/ceph config set mgr mgr/balancer/upmap_max_deviation [value]`

show osd maps

`./bin/ceph osd dump -f json-pretty`

turn balancer off/on

`./bin/ceph balancer off`

`./bin/ceph balancer on`

