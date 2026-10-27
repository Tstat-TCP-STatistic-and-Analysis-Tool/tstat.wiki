The runtime configuration file, given with `-T`, selects the logs to write, the content of
`log_tcp_complete`, and the packet level traces to save. Tstat checks it periodically, so it
can be changed while Tstat is running, without restarting it.

An example with all the available parameters is `tstat-conf/runtime.conf`. The file has an
ini syntax with three sections, `[log]`, `[options]` and `[dump]`. Unless otherwise stated,
the parameters are flags: `1` enables a feature, `0` disables it. Integer values can also be
given in hexadecimal, with the `0x` prefix.

Without `-T`, Tstat writes `log_tcp_complete`, `log_tcp_nocomplete`, `log_udp_complete` and
`log_mm_complete` with the default content (no optional sets), and saves no packet traces.
`-L` disables all the logs.

## Logs

The `[log]` section enables the logs:

    [log]
    rrd_engine = 0                  # RRD updates (requires -R and -r)
    log_tcp_complete = 1            # tcp connections correctly terminated
    log_tcp_nocomplete = 1          # tcp connections not properly terminated
    log_udp_complete = 1            # udp flows
    log_mm_complete = 1             # multimedia (RTP/RTCP)
    log_http_complete = 0           # all the HTTP requests/responses
    log_dns_complete = 1            # all the DNS queries/answers
    log_tcp_periodic = 0            # periodic info on TCP connections
    log_udp_periodic = 0            # periodic info on UDP flows

The logs are described in [Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics). `rrd_engine` pauses (`0`) or resumes
(`1`) the RRD updates; RRDs are enabled at startup when both `-R` and `-r` are given (see
[RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD)).

## Log content

The `[options]` section controls the content of the logs:

    [options]
    tcplog_end_to_end = 0   # End_to_End set of measures (RTT, TTL)
    tcplog_layer7 = 0       # Layer7 set of measures (TLS, HTTP, DNS)
    tcplog_options = 0      # TCP Options set of measures
    tcplog_advanced = 0     # Advanced set of measures (not available with PACKET_STATS=0)
    httplog_full_url = 0    # partial (=1) or full (=2) URLs in log_http_complete

The `tcplog_*` parameters add optional sets of columns to `log_tcp_complete` (see
[Log TCP Complete and No Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete)). `httplog_full_url`
controls how much of the URLs and cookies is written in `log_http_complete` (see
[Log HTTP Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-HTTP-Complete)); it is forced to `0` by the privacy mode `-0`.

Since these parameters change the format of the logs, when any of them changes Tstat closes
the current logs and opens new ones in a new output directory.

## Packet level traces

Tstat can save the packets of the traffic it classifies in pcap files, configured in the
`[dump]` section:

    [dump]
    snap_len = 0        # max num of bytes to dump from ip hdr (included), 0 == all bytes
    slice_win = 0       # dimension (in secs) of the dumping window, 0 == no slicing

    udp_dns = 0
    udp_rtp = 0
    udp_rtcp = 0
    udp_dtls = 0
    udp_quic = 0
    udp_mturn = 0
    udp_stun = 0        # all the udp traffic that is initiated by STUN
    udp_unknown = 0     # all the udp traffic that the DPI doesn't recognize

    ip_complete = 0     # all the IP traffic (including tcp, udp, icmp, ...)
    udp_complete = 0    # all the udp traffic
    udp_maxpackets = 0
    udp_maxbytes = 0
    tcp_complete = 0    # all the tcp traffic
    tcp_maxpackets = 0
    tcp_maxbytes = 0

    dns_filter = 0      # filter the tcp_complete trace based on DNS names (-F)
    stop_dumping_mask = 0

Each enabled parameter creates a pcap file named after it (e.g., `udp_dns.pcap`) in a
`tracesNN` directory inside the output directory (see [Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output#output-directory)).
`NN` is a counter incremented every time the runtime configuration changes, and each
`tracesNN` directory contains a `log.txt` file with the dump configuration used for its
traces.

The `udp_*` parameters save the UDP flows classified as the given protocol;
`udp_unknown` saves the UDP flows that are not classified. For example,

    udp_rtp = 1
    udp_dns = 1
    udp_unknown = 1

produces three traces: `udp_rtp.pcap`, `udp_dns.pcap` and `udp_unknown.pcap`.

The aggregated traces are `udp_complete` (all the UDP traffic), `tcp_complete` (all the TCP
traffic) and `ip_complete` (all the IP traffic, including ICMP and the other protocols over
IP). They are not mutually exclusive: when several of them are enabled, a packet is saved
in more than one trace. TCP traffic cannot be saved per protocol, since the classification
happens after the 3-way handshake and the saved flows would be incomplete.

### Format of the traces

Every packet is saved with a bogus Ethernet header (all zeros except for the type field,
IPv4 or IPv6) followed by the original packet starting from the IP header. `snap_len`
truncates the packets to the given number of bytes, starting from the IP header. For example,
with `snap_len = 40` a UDP/IPv4 packet is saved as 54 bytes:

    14 (bogus ethernet) + 20 (IP) + 8 (UDP) + 12 (payload)

`slice_win` splits the traces in time windows of the given number of seconds: each trace is
then saved in numbered files, e.g. `udp_dns00.pcap`, `udp_dns01.pcap`, and so on.

### Limiting the size of the flows

When saving all the TCP (`tcp_complete`) or UDP (`udp_complete`) traffic, the dump of each
flow can be limited to a maximum number of packets or bytes. For example, to save just the
first 30 segments or the first 30000 bytes of each TCP flow (whichever is reached first):

    tcp_complete = 1
    tcp_maxpackets = 30
    tcp_maxbytes = 30000

`udp_maxpackets` and `udp_maxbytes` do the same for UDP flows. With both parameters set to 0
the complete flows are saved.

### Filtering by DNS name

`dns_filter = 1` filters the TCP flows saved in `tcp_complete` according to the DNS name
requested by the client, as learned by DN-Hunter. The rules are read from the file given with
the `-F` command line option, whose content cannot be changed at runtime. Each line contains a
string matched against the end of the DNS name and `1` (dump) or `0` (do not dump); the first
matching rule applies and `ANY.ANY` sets the default. See `tstat-conf/DNS_config.txt`:

    ANY.ANY 0
    mail.google.com 0
    google.com 1

dumps the flows to `*google.com`, but not those to `*mail.google.com`.

### Filtering by protocol

`stop_dumping_mask` stops the dump of the TCP flows of the given protocols, as soon as they
are classified. It is a bitmask of the `con_t` values of `log_tcp_complete` (see
[Log TCP Complete and No Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete#connection-type)): for
example, `1025` (1+1024) discards HTTP and SMTP. The packets seen before the
classification, like the 3-way handshake, are always saved.

    stop_dumping_mask = 0x1BC17 # discard everything we know except UNKNOWN
    stop_dumping_mask = 0x1BC16 # log only UNKNOWN and HTTP
    stop_dumping_mask = 0x19C17 # log only UNKNOWN and SSL/TLS
    stop_dumping_mask = 1       # log everything which is not HTTP
    stop_dumping_mask = 0       # log everything

## Reloading the configuration

Tstat checks the modification time of the file every `Runtime_Config_Idle` seconds (21 by
default), and applies a change after the file has stayed unmodified for
`Runtime_Mtime_Counter` checks (3 by default), i.e. about one minute after the last change.
Both values can be changed with `-G` (see [Global Constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants)).

Parameters of features removed from Tstat (e.g., `log_video_complete`, `tcplog_p2p`,
`udp_edk`, `histo_engine`) are accepted and ignored with a warning, so that old configuration
files still work.
