## Caveat

In many cases the GTFS data does not aggregate related stops in a single station, or several related stops comes from distinct GTFS feed and thus will not have any relationship. For this use case one would like to cluster stops in groups, based on spatial proximity.

## The `SpatialClusterizer` class

To group stops by spatial proximity, one can use the provided `SpatialClusterizer` class. Example of use:

```python
from gtfslib.spatial import SpatialClusterizer

sc = SpatialClusterizer(100) # 100 meters
sc.add_points(dao.stops())
sc.clusterize()

for cluster in sc.clusters():
    print(cluster.id)
    for stop in cluster.items:
        print(stop.stop_name)
```

There are various methods on the `SpatialClusterizer` class:

* `add_point(p)` - Add a new point-like object
* `add_points(points)` - Add a collection of points
* `clusterize()` - Aggregate added points into clusters. Note: after this method has been called you can't add new points anymore.
* `cluster_of(p)` - Return the cluster of a given point
* `in_same_cluster(p1, p2)` - Return true if p1 and p2 are in the same cluster
* `clusters()` - Return the collection of all clusters. Each cluster contains the following:
  * `id` - A numeric unique ID (arbitrary and non stable across runs)
  * `items` - A collection of points in this cluster

Note: A point-like object is anything having a `lat()` and `lon()` methods.

For more information, see the code.

## TODO

The spatial clusterizer do not take into account parent-substop relationship, or transfers. It may be a nice addition to add this to the relation computation on top of spatial distance.