[TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/) is the reference benchmark for TSP solving.

## Comprehensive study

A discussion on the performance of VROOM v0.2, along with detailed results can be found [here](http://coupey.fr/vroom/tsplib/vroom_tsplib.pdf). Spoiler: good results achieved in short computing times.

## Sample examples

### 150 points TSPLIB instance kroB150

A 150 cities problem. The travel costs are computed using euclidean distance with the provided coordinates.

![kroB150](http://coupey.fr/vroom/tsplib/kroB150.png)

Tour computing time (including TSPLIB file parsing): 6 milliseconds.

Total distance: 26444.

Solution quality: +1.20% from optimal solution (26130).

Download:

* [request](http://coupey.fr/vroom/tsplib/kroB150.tsp)

* [output](http://coupey.fr/vroom/tsplib/solutions/kroB150_sol.json)

### 1379 points TSPLIB instance nrw1379

Tour of 1379 places in Nordrhein-Westfalen. The travel costs are computed using euclidean distance with the provided coordinates.

![nrw1379](http://coupey.fr/vroom/tsplib/nrw1379.png)

Tour computing time (including TSPLIB file parsing): 5.5s.

Total distance: 58414.

Solution quality: +3.14% from optimal solution (56638).

Download:

* [request](http://coupey.fr/vroom/tsplib/nrw1379.tsp)

* [output](http://coupey.fr/vroom/tsplib/solutions/nrw1379_sol.json)
