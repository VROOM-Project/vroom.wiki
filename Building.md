## Install on macOS

Using Homebrew (current supported `vroom` version is `v1.6.0`):

```bash
brew install vroom
```

## Build from sources

### Dependencies

VROOM requires a compiler with support for C++14 and the [boost](http://www.boost.org/) and [OpenSSL](https://www.openssl.org/) libraries.

On e.g. debian/Ubuntu:

```bash
sudo apt install libssl-dev libboost-all-dev
```

### Build

#### Clone the repo

```bash
git clone https://github.com/VROOM-Project/vroom.git
cd vroom/src/
```

#### Checkout the latest stable release

```
git checkout v1.6.0
```

#### Compile

```bash
make
cd ..
```
You can now run the executable at `./bin/vroom` (see [usage](https://github.com/VROOM-Project/vroom/wiki/Usage)).