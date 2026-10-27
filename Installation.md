## Requirements

Tstat runs on Linux and is tested on Ubuntu. It requires the following libraries, all
mandatory:

| Library | Ubuntu package | Used for |
|---|---|---|
| libpcap | `libpcap-dev` | live capture and reading pcap/pcapng traces |
| ldns | `libldns-dev` | DNS parsing (`log_dns_complete` and DN-Hunter) |
| OpenSSL (libcrypto) | `libssl-dev` | decryption of the QUIC Initial packets (SNI extraction) |
| RRDtool | `librrd-dev` | [RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD) output |

Install them, together with the compiler, with:

    sudo apt-get install build-essential libpcap-dev libldns-dev libssl-dev librrd-dev

## Build and install

Tstat is built with a plain Makefile:

    git clone https://github.com/Tstat-TCP-STatistic-and-Analysis-Tool/tstat.git
    cd tstat
    make                  # builds tstat/tstat
    sudo make install     # installs tstat under /usr/local

The available targets are:

| Target | Result |
|---|---|
| `make` | the `tstat/tstat` executable |
| `make libtstat` | the shared library `libtstat/libtstat.so` and its `libtstat.pc` (see [Libtstat](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Libtstat)) |
| `make demo` | `libtstat-demo/demo`, a small example program using Libtstat |
| `make install` | installs `tstat` in `$(PREFIX)/bin` and, if it has been built, Libtstat in `$(PREFIX)/lib`, `$(PREFIX)/include` and `$(PREFIX)/lib/pkgconfig` |
| `make clean` | removes all the build products |

The installation prefix defaults to `/usr/local` and can be changed with
`make install PREFIX=/opt/tstat`; `DESTDIR` is supported as well.
The usual `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS` and `LDFLAGS` variables can be used
to change the compilers and their flags (e.g., to use libraries installed in a non-standard
location).

## Build options

Two features are selected at compile time. Both are enabled by default, and can be disabled
by setting them to `0`:

| Option | Effect |
|---|---|
| `RRD_THREADED` | the RRD files are written by a separate thread, so that RRD updates do not stall the packet processing. Suggested for Libtstat used by tstat-dpdk. With `RRD_THREADED=0`, the RRD files are written by the main thread |
| `PACKET_STATS` | adds statistics on the first segments of each flow (sizes and inter-arrival times): the advanced set of `log_tcp_complete` and extra columns in `log_udp_complete`. With `PACKET_STATS=0`, these statistics are not computed, saving some memory and CPU time |

The options are compiled in the object files, so run `make clean` when changing them.
For example, to build Tstat without them:

    make clean
    make RRD_THREADED=0 PACKET_STATS=0
    sudo make install

To build and install both Tstat and Libtstat (e.g., for
[tstat-dpdk](https://github.com/Tstat-TCP-STatistic-and-Analysis-Tool/tstat-dpdk)), build them
before running `make install`, so that `sudo make install` does not compile anything as root:

    make all libtstat
    sudo make install && sudo ldconfig

Run `tstat -v` to check the version and the build information.

## Source tree

| Path | Content |
|---|---|
| `tstat/` | source code of Tstat (also used to build Libtstat) |
| `include/` | `libtstat.h`, the header of Libtstat |
| `libtstat/` | `libtstat.pc.in`, the pkg-config template |
| `libtstat-demo/` | example program using Libtstat |
| `tstat-conf/` | example configuration files (`runtime.conf`, `globals.conf`, `rrd.conf`, network files, ...) |
