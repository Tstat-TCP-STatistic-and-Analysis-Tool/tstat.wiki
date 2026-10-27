Tstat writes every tracked TCP connection in `log_tcp_complete` or `log_tcp_nocomplete`:
see [Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics#flows) for the definition of a connection and of the two logs.
Values are separated by spaces, and columns are grouped by direction: C2S
(client-to-server) and S2C (server-to-client).

`log_tcp_complete` is made of several sets of columns. The core set is always present; the
others are optional and enabled in the `[options]` section of the
[runtime configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration). The order of the sets is fixed:

| Set | Enabled by | Columns |
|---|---|---|
| [Core](#core-set) | always present | 42 |
| [End to End](#end-to-end-set) | `tcplog_end_to_end = 1` | 14 |
| [TCP Options](#tcp-options-set) | `tcplog_options = 1` | 46 |
| [Layer 7](#layer-7-set) | `tcplog_layer7 = 1` | 24 |
| [Advanced](#advanced-set) | `tcplog_advanced = 1`, and Tstat not built with `PACKET_STATS=0` | 76 |

`log_tcp_nocomplete` always contains only the core set.

Since the column numbers depend on the enabled sets, below the optional sets are numbered
relative to their first column; refer to the header row of the file for the actual numbers.
The header starts with `#nn#`, where `nn` is a bitmask of the sets enabled when the file was
created: 1 = End to End, 2 = Layer 7, 8 = TCP Options, 16 = Advanced (e.g., `#27#` means all
sets).

## Core set

| C2S | S2C | Name | Unit | Description |
|---|---|---|---|---|
| 1 | 15 | `c_ip` / `s_ip` | - | IP address of the client/server |
| 2 | 16 | `c_port` / `s_port` | - | TCP port of the client/server |
| 3 | 17 | `*_pkts_all` | - | total number of packets observed from the client/server |
| 4 | 18 | `*_rst_cnt` | 0/1 | 1 if the client/server sent a RST segment |
| 5 | 19 | `*_ack_cnt` | - | number of segments with the ACK field set to 1 |
| 6 | 20 | `*_ack_cnt_p` | - | number of segments with the ACK field set to 1 and no data |
| 7 | 21 | `*_bytes_uniq` | bytes | number of bytes sent in the payload (excluding retransmissions) |
| 8 | 22 | `*_pkts_data` | - | number of segments with payload |
| 9 | 23 | `*_bytes_all` | bytes | number of bytes sent in the payload, including retransmissions |
| 10 | 24 | `*_pkts_retx` | - | number of retransmitted segments (including SYNs and FINs) |
| 11 | 25 | `*_bytes_retx` | bytes | number of retransmitted bytes |
| 12 | 26 | `*_pkts_ooo` | - | number of segments observed out of sequence |
| 13 | 27 | `*_syn_cnt` | - | number of SYN segments observed (including retransmissions) |
| 14 | 28 | `*_fin_cnt` | - | number of FIN segments observed (including retransmissions) |

| Col | Name | Unit | Description |
|---|---|---|---|
| 29 | `first` | ms | absolute time of the first packet of the flow (epoch) |
| 30 | `last` | ms | absolute time of the last packet of the flow (epoch) |
| 31 | `durat` | ms | flow duration, from the first to the last packet |
| 32 | `c_first` | ms | client first segment with payload, since the first flow segment |
| 33 | `s_first` | ms | server first segment with payload, since the first flow segment |
| 34 | `c_last` | ms | client last segment with payload, since the first flow segment |
| 35 | `s_last` | ms | server last segment with payload, since the first flow segment |
| 36 | `c_first_ack` | ms | client first ACK segment (without SYN), since the first flow segment |
| 37 | `s_first_ack` | ms | server first ACK segment (without SYN), since the first flow segment |
| 38 | `c_isint` | 0/1 | 1 if the client has an internal IP address |
| 39 | `s_isint` | 0/1 | 1 if the server has an internal IP address |
| 40 | `c_iscrypto` | 0/1 | 1 if the client IP address is anonymized with Crypto-PAn |
| 41 | `s_iscrypto` | 0/1 | 1 if the server IP address is anonymized with Crypto-PAn |
| 42 | `con_t` | - | connection type: bitmask of the application protocols identified by the DPI (see [below](#connection-type)) |

## End to End set

RTT and TTL measurements. If enabled, the set always follows the core set, i.e. it occupies
columns 43-56.

| C2S | S2C | Name | Unit | Description |
|---|---|---|---|---|
| 43 | 50 | `*_rtt_avg` | ms | average RTT, measured as the time between a data segment and the corresponding ACK |
| 44 | 51 | `*_rtt_min` | ms | minimum RTT |
| 45 | 52 | `*_rtt_max` | ms | maximum RTT |
| 46 | 53 | `*_rtt_std` | ms | standard deviation of the RTT |
| 47 | 54 | `*_rtt_cnt` | - | number of valid RTT samples |
| 48 | 55 | `*_ttl_min` | - | minimum Time To Live |
| 49 | 56 | `*_ttl_max` | - | maximum Time To Live |

## TCP Options set

TCP options and events. The set starts at column X (57 if the End to End set is enabled, 43
otherwise).

| C2S | S2C | Name | Unit | Description |
|---|---|---|---|---|
| X | X+23 | `*_f1323_opt` | 0/1 | window scale option sent |
| X+1 | X+24 | `*_tm_opt` | 0/1 | timestamp option sent |
| X+2 | X+25 | `*_win_scl` | - | window scale factor |
| X+3 | X+26 | `*_sack_opt` | 0/1 | SACK option set |
| X+4 | X+27 | `*_sack_cnt` | - | number of SACK messages sent |
| X+5 | X+28 | `*_mss` | bytes | MSS declared |
| X+6 | X+29 | `*_mss_max` | bytes | maximum segment size observed |
| X+7 | X+30 | `*_mss_min` | bytes | minimum segment size observed |
| X+8 | X+31 | `*_win_max` | bytes | maximum receiver window announced (scaled by the window scale factor) |
| X+9 | X+32 | `*_win_min` | bytes | minimum receiver window announced (scaled by the window scale factor) |
| X+10 | X+33 | `*_win_0` | - | number of segments announcing a zero receiver window |
| X+11 | X+34 | `*_cwin_max` | bytes | maximum in-flight size, i.e. the difference between the largest sequence number so far and the corresponding last ACK on the reverse path (an estimate of the congestion window) |
| X+12 | X+35 | `*_cwin_min` | bytes | minimum in-flight size |
| X+13 | X+36 | `*_cwin_ini` | bytes | first in-flight size, i.e. bytes sent before receiving the first ACK |
| X+14 | X+37 | `*_pkts_rto` | - | number of segments retransmitted after a timeout |
| X+15 | X+38 | `*_pkts_fs` | - | number of segments retransmitted by Fast Retransmit (three duplicate ACKs) |
| X+16 | X+39 | `*_pkts_reor` | - | number of reordered packets |
| X+17 | X+40 | `*_pkts_dup` | - | number of network duplicates |
| X+18 | X+41 | `*_pkts_unk` | - | number of segments out of sequence or duplicated, not classified as a specific event |
| X+19 | X+42 | `*_pkts_fc` | - | number of segments retransmitted to probe the receiver window |
| X+20 | X+43 | `*_pkts_unrto` | - | number of unnecessary retransmissions after a timeout |
| X+21 | X+44 | `*_pkts_unfs` | - | number of unnecessary retransmissions after a Fast Retransmit |
| X+22 | X+45 | `*_syn_retx` | 0/1 | 1 if retransmitted SYN segments have a different initial sequence number |

## Layer 7 set

Application layer information (HTTP, TLS, DNS). The set starts at column K, which depends
on the other enabled sets (103 if all of them are enabled).

| Col | Name | Unit | Description |
|---|---|---|---|
| K | `http_req_cnt` | - | number of HTTP requests (GET/POST/HEAD/...) from the client (HTTP connections) |
| K+1 | `http_res_cnt` | - | number of HTTP responses from the server (HTTP connections) |
| K+2 | `http_res` | - | first HTTP response code from the server (HTTP connections) |
| K+3 | `c_pkts_push` | - | number of PSH-separated messages from the client |
| K+4 | `s_pkts_push` | - | number of PSH-separated messages from the server |
| K+5 | `c_tls_SNI` | - | TLS: server name indicated by the client in the Client Hello [$] |
| K+6 | `s_tls_SCN` | - | TLS: subject CN of the server certificate [$] |
| K+7 | `c_npnalpn` | - | TLS: bitmap of the NPN/ALPN negotiation of the client (see below) |
| K+8 | `s_npnalpn` | - | TLS: bitmap of the NPN/ALPN negotiation of the server (see below) |
| K+9 | `tls_session_stat` | - | TLS: bitmap of the session management information (see below) |
| K+10 | `c_last_handshakeT` | ms | TLS: time of the last client packet before the first Application Data, since the first flow segment |
| K+11 | `s_last_handshakeT` | ms | TLS: time of the last server packet before the first Application Data, since the first flow segment |
| K+12 | `c_appdataT` | ms | TLS: time of the first client Application Data message, since the first flow segment |
| K+13 | `s_appdataT` | ms | TLS: time of the first server Application Data message, since the first flow segment |
| K+14 | `c_appdataB` | bytes | TLS: relative sequence number of the first client Application Data message |
| K+15 | `s_appdataB` | bytes | TLS: relative sequence number of the first server Application Data message |
| K+16 | `fqdn` | - | server name recovered by DN-Hunter [$] |
| K+17 | `dns_rslv` | - | IP address of the DNS resolver used by the client |
| K+18 | `req_tm` | ms | absolute time of the DNS request (epoch) |
| K+19 | `res_tm` | ms | absolute time of the DNS response (epoch) |
| K+20 | `http_hostname` | - | value of the HTTP `Host:` header of the first request (HTTP connections) [$] |
| K+21 | `c_TLSvers` | - | TLS: versions supported by the client (see below) |
| K+22 | `s_TLSvers` | - | TLS: version selected by the server (see below) |
| K+23 | `dns_enc` | 0/1 | 1 if the IP address of the DNS resolver is anonymized |

[$] If the `--enc` command line option is used, this field contains an encrypted,
Base64-encoded value (see [Privacy](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Privacy)).

### NPN/ALPN

NPN (Next Protocol Negotiation, extension 0x3374) is the old TLS mechanism to negotiate the
application layer protocol, replaced by ALPN (Application-Layer Protocol Negotiation,
RFC 7301, extension 0x0010). Both can be used by the client, while the server usually
supports only one of them. The bitmap values are:

```
0000 0000
^^^^ ^^^^
|||| ||||_____ NPN used, no explicit value negotiated (implicitly SPDY)
|||| |||______ NPN used, HTTP/1.x negotiated
|||| ||_______ NPN used, SPDY negotiated
|||| |________ NPN used, HTTP/2 negotiated
||||
||||__________ ALPN used, no explicit value negotiated
|||___________ ALPN used, HTTP/1.x negotiated
||____________ ALPN used, SPDY negotiated
|_____________ ALPN used, HTTP/2 negotiated
```

### TLS versions and session management

TLS 1.3 introduced the "Supported Versions" extension (0x002b). If it is used, `c_TLSvers`
lists the versions supported by the client and `s_TLSvers` contains the version chosen by the
server. Otherwise, the version fields of the Client Hello and Server Hello messages are
reported.

`tls_session_stat` encodes how sessions are resumed. Up to TLS 1.2 it is either 0 (the Client
Hello does not carry a session ID) or 1 (the client tries to resume a session). In TLS 1.3 the
session ID is a legacy field, always present, and the resumption is negotiated with other
extensions, whose presence is encoded in the bitmap:

```
0000 0000
   ^ ^^^^
   | ||||_____ Client Hello carried a Session ID (0/1 for TLS<=1.2, always 1 for TLS 1.3)
   | |||______ Client Hello carried a Pre-Shared Key extension (TLS 1.3 only)
   | ||_______ Client Hello carried an Early Data Indication extension (TLS 1.3 only)
   | |________ Server Hello carried a Pre-Shared Key extension (TLS 1.3 only)
   |__________ Server Hello indicated a Hello Retry Request (TLS 1.3 only)
```

## Advanced set

Statistics on the first messages and segments of the flow, available unless Tstat has been
built with `PACKET_STATS=0` (see [Installation](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Installation#build-options)); otherwise,
enabling the set adds no columns. All the columns are named in the header row:

| Name | Description |
|---|---|
| `c_msgsize_count`, `c_msgsize1` ... `c_msgsize10` | number of PSH-delimited messages from the client, and sizes of the first 10 |
| `s_msgsize_count`, `s_msgsize1` ... `s_msgsize10` | the same for the server |
| `c_pktsize_count`, `c_pktsize1` ... `c_pktsize10` | number of segments with payload from the client, and sizes of the first 10 |
| `s_pktsize_count`, `s_pktsize1` ... `s_pktsize10` | the same for the server |
| `c_sit1` ... `c_sit9` | inter-arrival times [ms] of the first 10 client segments with payload |
| `s_sit1` ... `s_sit9` | the same for the server |
| `c_pkts_data`, `c_pkts_data_avg`, `c_pkts_data_std` | number of client segments with payload, and average and standard deviation of their size [bytes] |
| `s_pkts_data`, `s_pkts_data_avg`, `s_pkts_data_std` | the same for the server |
| `c_seg_cnt`, `c_sit_avg`, `c_sit_std` | number of client segments with payload (0 if less than 2), and average and standard deviation of their inter-arrival time [ms] |
| `s_seg_cnt`, `s_sit_avg`, `s_sit_std` | the same for the server |
| `c_pkts_push`, `s_pkts_push` | number of segments with payload and the PSH flag, from the client/server |

## Connection type

`con_t` (column 42) is a bitmask of the application protocols identified by the DPI:

| Value | Protocol |
|---|---|
| 0 | Unknown |
| 1 | HTTP |
| 2 | RTSP |
| 4 | RTP |
| 16 | RTCP |
| 1024 | SMTP |
| 2048 | POP3 |
| 4096 | IMAP4 |
| 8192 | SSL/TLS |
| 32768 | SSH 2.0/1.99 |
| 65536 | RTMP |

The values of the protocols no longer classified are not reused, so the logs of older
versions of Tstat remain consistent. Since `con_t` is a bitmask, combined values are possible.
