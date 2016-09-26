## Input and output

The problem can be read from standard input:

```bash
vroom INPUT
```
or from a file, using the `-i` flag.

```bash
vroom -i myfile
```
The solution is written to standard output unless a file name is specified with `-o`.

See [the documentation](https://github.com/VROOM-Project/vroom/blob/master/docs/API.md) for input and output syntax and examples.

## Use with OSRM

VROOM will default to using OSRM for all routing-related matters, such as computing the cost matrix and getting the detailed route geometry once the solution is computed. See [how to build your own OSRM instance](https://github.com/Project-OSRM/osrm-backend/wiki/Building-OSRM).

If the OSRM server is running on the same machine on the default port (5000), all is fine. Otherwise the `-a` and `-p` options are required to set the corresponding address and port for the server (see complete usage and options list below).

**Important:** if you plan to use a number of locations that overpass the default maximum in OSRM `table` and `route` plugins, you have to set the `--max-table-size` and `--max-viaroute-size` options accordingly for `osrm-routed`.

## Complete usage and options list for v1.0.0

```
$ vroom -h
VROOM Copyright (C) 2015-2016, Julien Coupey
Version: 1.0.0
Usage:
	vroom [OPTION]... "INPUT"
	vroom [OPTION]... -i FILE
Options:
	-a ADDRESS	 OSRM server address ("0.0.0.0")
	-p PORT,	 OSRM listening port (5000)
	-g,		 get detailed route geometry for the solution
	-i FILE,	 read input from FILE rather than from
			 command-line
	-o OUTPUT,	 output file name
	-t THREADS,	 number of threads to use
	-v,		 turn on verbose output
	-V,		 turn on verbose output with all details
```

## User-defined cost matrix

VROOM can easily run on user-defined problems, either by providing an explicit cost matrix or by listing the locations along with the way distances should be computed.

The required syntax follows the [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/)
format, for two reasons: the format is quite simple and this allows to run the code on this well-known benchmark (see [[Benchmark]]).

### Supported syntax

Because of the variety of instances that have been described in TSPLIB, the syntax can seem a little picky and redundant. Only a subset is required or supported in VROOM, but it should be enough for most use-cases.

* Mandatory tags:
    * DIMENSION
    * EDGE_WEIGHT_TYPE

* Supported use-cases
    * problems with provided list of nodes (with `EDGE_WEIGHT_TYPE` among `GEO`, `EUC_2D`, `CEIL_2D`, `ATT`);
    * problems with detailed matrix (with `EDGE_WEIGHT_TYPE:EXPLICIT` and `EDGE_WEIGHT_FORMAT` among `FULL_MATRIX`, `UPPER_ROW`, `UPPER_DIAG_ROW` and `LOWER_DIAG_ROW`).

### Open trips with TSPLIB format

To be consistent with the TSPLIB specification, VROOM defaults to computing a round trip that starts and end at the first input location. Open trips can be computed using the additional `START` and/or `END` keywords to specify which input locations should be used for route start and/or end.
