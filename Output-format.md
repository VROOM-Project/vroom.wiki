The solution is described in `json` format.

* `route`: array containing the ordered list of locations;

* `route_type`: either `open` (when using `-s` or `-e`) or `loop` when computing a round trip;

* `tour`: array describing the route as an ordered list of location ranks;

* `route_geometry`: detailed route compressed as
  [polyline](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html) (`-g` option only);

* `total_time`: total travel time in seconds (`-g` option only);

* `total_distance`: total distance in meters (`-g` option only);

* `solution_cost`: cost of the found solution, estimated from the cost matrix used while solving;

* `computing_times`
    * `matrix_loading`: time required to compute the cost matrix;
    * `route`
        * `heuristic`: time required to run the solving heuristic;
        * `local_search`: time used to improve the initial solution;
    * `detailed_geometry`: time required to compute `route_geometry`, `total_time` and `total_distance` (`-g` option only).

If you are familiar with the
[OSRM API for viaroute queries](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api#service-viaroute),
you already guessed that `route_geometry`, `total_time` and
`total_distance` are actually obtained with a viaroute query on the
`route` array once the solution is found.
