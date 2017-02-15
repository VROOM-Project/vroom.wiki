## Dependencies

VROOM requires the [boost library](http://www.boost.org/) and a compiler with support for C++14 (e.g. gcc 4.8 or later).

## Build

First get into the repo and checkout the latest stable version:

```bash
git clone https://github.com/jcoupey/vroom.git
cd vroom
git checkout v1.0.0
```

Then create a `bin` folder in which the executable is built from the `makefile`:

```bash
mkdir bin 
cd src/
make
cd ..
```
You can now run the executable at `./bin/vroom` (see [usage](https://github.com/VROOM-Project/vroom/wiki/Usage)).