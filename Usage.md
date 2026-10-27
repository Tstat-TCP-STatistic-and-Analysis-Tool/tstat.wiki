## Synopsis

Tstat is a command line tool. `tstat -h` prints the following help:

    Usage:
        tstat [-htucvwLQX0] [-d[-d]]
              [-s dir]
              [-N file]
              [-M file]
              [-Y file]
              [--keyvalue key | --keyfile file | --keybase64 file]
              [--enc]
              [-W file]
              [-T runtime.conf]
              [-G globals.conf]
              [-z file]
              [-A mask]
              [-6]
              [-F file]
              [-r RRD_out_dir] [-R rrd_conf]
              [-l] [-i interface] [-E snaplen]
              [-f filterfile]
              <file1 file2>

    Options:
        -h: print this help and exit
        -t: print ticks showing the trace analysis progress
        -u: do not trace UDP packets
        -v: print version and exit
        -w: print [lots] of warning
        -c: concatenate the input files
            (input files should already be in the correct order)
        -0: force the strict(er) privacy mode for logs
        -d: increase debug level (repeat to increase debug level)

        -s dir: puts the trace analysis results into directory
                tree dir (otherwise will be <file>.out)
        -N file: specify the file name which contains the
                 description of the internal networks.
                 This file must contain the subnets that will be
                 considered as 'internal' during the analysis.
                 Each subnet can be specified in one of the following types:
                 - <Network IPv4/MaskLen> on a single line
                     130.192.0.0/16
                 - <Network IPv6/MaskLen> on a single line
                     2001:db8::/32
                 - <Network IPv4/NetMask IPv4> on a single line
                     130.192.0.0/255.255.0.0
                 - Pairs of lines with <Network IPv4> and <NetMask IPv4>
                     130.192.0.0
                     255.255.0.0
                 If the option is not specified all networks are
                 considered internal

        -M file: specify the file name which contains the
                 description of the MAC addesses that are to be considered internal.
                 MAC addresses must be in the 6 digit - hex notation.
                 Example:
                        11:22:33:44:55:66
                        66:55:44:33:22:11
                 If this option is specified, the -N param is ignored.

        -Y file: specify the file name which contains the
                 description of the encrypted IPv4 networks.
                 This file must contain the subnets for which the IPv4 address
                 will be anonymized using the Crypto-PAn algorithm.
                 Subnets are specified like in the -N option.

        --keyvalue key: specify a string to be used as the key for address
                 anonymization.
                 Valid only if the -Y option is also specified. Only one option
                 among --keyvalue, --keyfile, and --keybase64 can be used.

        --keyfile file: specify the file name which contain the plain text key
                 for address anonymization.
                 Valid only if the -Y option is also specified. Only one option
                 among --keyvalue, --keyfile, and --keybase64 can be used.

        --keybase64 file: specify the file name which contain the Base64 encoded
                 key for address anonymization.
                 Valid only if the -Y option is also specified. Only one option
                 among --keyvalue, --keyfile, and --keybase64 can be used.

        --enc:   all hostnames in the log files are encrypted using the current key
                 and Base64 encoded.
                 Valid only if the -Y option is also specified.

        -W file: specify the file name which contains the
                 description of the whitelisted IPv4 hosts/networks.
                 This file must contain the subnets for which the IPv4 address
                 will be whitelisted and *NOT* anonymized using the Crypto-PAn algorithm.
                 Subnets are specified like in the -N option.
                 Meaningful only if the -Y option is also specified.

        -L: No log engine: do not create log_* files
        -T runtime.conf: configuration file to enable/disable dumping
                         of traces and logs at runtime
        -G globals.conf: configuration file to provide at startup new values
                         to the internal global configuration constants
        -z file: redirect all the stdout/stderr messages to the file specified
        -A mask: enable XOR-based anonymization for internal IPv4 addresses.
                 'mask' is a decimal, octal, or hexadecimal value.
        -6: disable the L4 processing of IPv6 datagrams
        -X: disable the DN-Hunter DNS engine
        -Q: enable report of wrap-around events in the DN-Hunter caches
        -F file: specify the file name which contains the
                 list of DNS domains to be included/excluded from the
                 TCP traffic dump. Activated in the runtime configuration (-T)
        -R conf: specify the configuration file for integration with
                 RRDtool (see tstat-conf/rrd.conf)
        -r path: path to use to create/update the RRDtool database
        -l: enable live capture using libpcap
        -i interface: specifies the interface to be used to capture traffic
        -E snaplen: specifies the snaplen size used to capture traffic.
                    It might be overridden by the interface slen size
        -f filterfile: specifies the libpcap filter file. Syntax as in tcpdump

        file: trace file to be analyzed
              Use 'stdin' to read from standard input.

    Note:
        When tstat is called with no arguments (on the command line),
        it will first check if a file <tstat.conf> is provided in the
        same directory where the execution started.
        In the latter case, arguments will be read from <tstat.conf>
        rather than from the command line

    Supported Input File Formats:
        tcpdump          pcap and pcapng files, read through libpcap
        tcpdump live     Live capture using libpcap

The options are described in the related pages: [Runtime Configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration)
(`-T`, `-F`), [Global Constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants) (`-G`), [RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD) (`-R`, `-r`) and
[Privacy](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Privacy) (`-Y`, `-W`, `--key*`, `--enc`, `-A`, `-0`).

The options `-H`, `-S` and `-g` of older versions (text histograms) are still accepted for
compatibility, but they are ignored with a warning.

## Internal networks

Tstat must know which hosts belong to the monitored network, i.e. which IP addresses are
*internal*: this is used to tell incoming, outgoing and local traffic apart (see
[Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output#traffic-directions)). The internal networks are listed in a file passed with
`-N`, in any of the following formats, which can be mixed in the same file:

    # this is a comment
    130.192.0.0/16                  # <Network IPv4/MaskLen>
    192.204.134.0/255.255.255.0     # <Network IPv4/NetMask IPv4>
    2001:db8::/32                   # <Network IPv6/MaskLen>
    192.168.0.0                     # pairs of lines <Network IPv4> and <NetMask IPv4>
    255.255.0.0                     # (only for backward compatibility)

The directory `tstat-conf` contains two examples: `net.all`, where all the addresses are
internal (the same as omitting `-N`), and `net.private`, with the private and unique local
address ranges.

Packets whose source and destination are both external are ignored.

Alternatively, when Tstat sits at the border of the network, the internal traffic can be
identified by the MAC addresses of the router interfaces facing the internal network, listed
in a file passed with `-M` (see `tstat-conf/ether.internal`). When `-M` is used, `-N` is
ignored.

## Live capture

Tstat captures traffic through libpcap with `-l` (root privileges, or the `CAP_NET_RAW` and
`CAP_NET_ADMIN` capabilities, are needed):

    tstat -l -i eth0 -N net.conf -s live_out

`-i` selects the interface, `-E` the snaplen, and `-f` a file with a libpcap filter
(same syntax as tcpdump):

    echo "vlan and ip and host 10.0.0.1" > filter.conf
    tstat -l -i eth0 -f filter.conf -N net.conf -s filtered

## Trace analysis

Tstat reads pcap and pcapng files through libpcap. The files must be uncompressed: compressed
traces can be read from the standard input using the special file name `stdin`:

    tstat -N net.conf -s trace1 trace1.pcap
    zcat trace1.pcap.gz | tstat -N net.conf -s trace1 stdin
    tcpdump -i eth0 -w - | tstat -N net.conf -s piped stdin

Several files can be given on the command line: each one is analyzed separately, unless `-c`
is used to process them as a single trace (the files must be in chronological order).

## Configuration file

When Tstat is run without arguments, it reads them from the file `tstat.conf` in the current
directory, one option per line (`#` starts a comment). See `tstat-conf/tstat.conf`:

    -s outdir      # output directory
    -N net.all     # network config file

## Process signals

- `USR1`: Tstat prints the current statistics to standard error and continues.
- `INT` (or `Ctrl-C`): Tstat terminates gracefully: it writes the pending flows to the logs,
  updates the RRDs, closes the output files and prints the overall statistics.

Any other termination signal, like `TERM` or `KILL`, stops Tstat immediately, losing the
flows still in memory and possibly leaving the logs truncated: use `INT` to stop an
unattended Tstat (`kill -INT <pid>`). Use `-z` to redirect its messages to a file.
