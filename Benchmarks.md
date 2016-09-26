[TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/) is the reference benchmark for TSP solving.

## Comprehensive study

There is a [discussion on the performance of VROOM v0.3.1](http://vroom-project.org/benchmarks/tsplib/vroom_tsplib.pdf), along with detailed results. Spoiler: good results achieved in short computing times.

## Sample examples

### 150 points TSPLIB instance kroB150

A 150 cities problem. The travel costs are computed using euclidean distance with the provided coordinates.

![kroB150](http://vroom-project.org/benchmarks/tsplib/kroB150.png)

Tour computing time (including TSPLIB file parsing): 5 milliseconds.

Total distance: 26444.

Solution quality: +1.20% from optimal solution (26130).

Download:

* [request](http://vroom-project.org/benchmarks/tsplib/kroB150.tsp)

* [output](http://vroom-project.org/benchmarks/tsplib/solutions/kroB150_sol.json)

### 1379 points TSPLIB instance nrw1379

Tour of 1379 places in Nordrhein-Westfalen. The travel costs are computed using euclidean distance with the provided coordinates.

![nrw1379](http://vroom-project.org/benchmarks/tsplib/nrw1379.png)

Tour computing time (including TSPLIB file parsing): 2.5s.

Total distance: 58414.

Solution quality: +3.14% from optimal solution (56638).

Download:

* [request](http://vroom-project.org/benchmarks/tsplib/nrw1379.tsp)

* [output](http://vroom-project.org/benchmarks/tsplib/solutions/nrw1379_sol.json)
