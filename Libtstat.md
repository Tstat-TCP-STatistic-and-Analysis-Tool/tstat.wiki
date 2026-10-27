Libtstat is a shared library that gives external programs access to the analysis
features of Tstat. It is used, for example, by
[tstat-dpdk](https://github.com/Tstat-TCP-STatistic-and-Analysis-Tool/tstat-dpdk), which
captures packets with DPDK and passes them to Libtstat.

## Build and link

Build and install the library with (see [Installation](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Installation) for the build options):

    make libtstat
    sudo make install && sudo ldconfig

This installs `libtstat.so` in `$(PREFIX)/lib`, the header `libtstat.h` in
`$(PREFIX)/include`, and the pkg-config file `libtstat.pc` in `$(PREFIX)/lib/pkgconfig`.
A program using the library is compiled with:

    gcc -o myprog myprog.c $(pkg-config --cflags --libs libtstat)

The directory `libtstat-demo` contains a complete example, which reads a pcap file and feeds
its packets to Libtstat; build it with `make demo`.

## API

Tstat analyzes packets starting from the IP header: the program using the library must
capture or read the packets, parse the link layer headers, and pass a pointer to the IP
header. The functions are declared in `include/libtstat.h`.

**`int tstat_init(char *config_fname)`**

Initializes the library. `config_fname` is a file containing Tstat command line options, one
per line (`#` starts a comment); with `NULL`, `tstat.conf` in the current directory is used.
See `libtstat-demo/tstat.conf`:

    -s /tmp/tstat_log_dir           # output directory
    -N ../tstat-conf/net.all        # network config file
    #-T ../tstat-conf/runtime.conf  # runtime config file

**`void tstat_new_logdir(char *filename, struct timeval *pckt_time)`**

Creates the output directory; it must be called before processing the first packet.
`pckt_time` is the timestamp of the first packet, used to name the directory. If no `-s`
option is given, the output directory is named after `filename` (`<filename>.out` if
`filename` is an existing file, `stdin` if it is `NULL`).

**`int tstat_next_pckt(struct timeval *pckt_time, void *ip_hdr, void *last_ip_byte, int tlen, int ip_direction)`**

Processes a packet. `pckt_time` is its timestamp, `ip_hdr` points to the first byte of the IP
header, `last_ip_byte` to the last captured byte, and `tlen` is the number of captured bytes.
`ip_direction` tells whether the source and destination are internal:

| Value | Meaning |
|---|---|
| 0 | use the internal networks given with `-N` |
| 1 | internal source and internal destination (local packet) |
| 2 | internal source and external destination (outgoing packet) |
| 3 | external source and internal destination (incoming packet) |
| 4 | external source and external destination (ignored) |

**`tstat_report *tstat_close(tstat_report *report)`**

Flushes all the pending flows to the logs, updates the RRDs, closes the output files, and
fills `report` with the overall statistics of the analysis.

**`void tstat_print_report(tstat_report *report, FILE *file)`**

Prints the statistics of `report` to `file`.

When used as a library, Tstat creates a new output directory every `Dirs` x `Max_Time_Step`
seconds (one hour by default), as for live captures.
