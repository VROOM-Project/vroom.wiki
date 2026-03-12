## Build from sources

### Dependencies

VROOM requires a compiler with support for C++20 and depends on the `libasio` and `OpenSSL` libraries.

On e.g. debian/Ubuntu:

```bash
sudo apt install libssl-dev libasio-dev
```

In order to use the `plan` mode (`-c` flag), GLPK is required as a dependency:


```bash
sudo apt install libglpk-dev
```
 

### Build

#### Clone the repo

```bash
git clone https://github.com/VROOM-Project/vroom.git
cd vroom/src/
```

#### Checkout the latest stable release

```
git checkout v1.15.0
```

#### Fetch submodules

```
git submodule init
git submodule update
```

#### Compile

```bash
make
cd ..
```
You can now run the executable at `./bin/vroom` (see [usage](https://github.com/VROOM-Project/vroom/wiki/Usage)).

## Install on macOS

Using Homebrew (then run `vroom -h` to check supported version):

```bash
brew install vroom
```
