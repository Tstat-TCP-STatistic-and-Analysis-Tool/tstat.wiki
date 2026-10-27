Tstat writes its measurements in plain text log files, in the output directory described in
[Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output#output-directory). In each file, a row corresponds to a flow (or to a
message, for HTTP and DNS) and each column to a measurement. Columns are separated by spaces
(by tabs in `log_http_complete`), and, where it makes sense, they are grouped by direction:
C2S (client-to-server, `c_` prefix) and S2C (server-to-client, `s_` prefix).

The first row of each file is a header with the name and the number of every column, e.g.
`#c_ip:1 c_port:2 ...`. Since some logs have optional columns, always refer to the header to
find the columns of a given file.

The logs are enabled and disabled in the `[log]` section of the
[runtime configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration) (`-T`); without it, `log_tcp_complete`,
`log_tcp_nocomplete`, `log_udp_complete` and `log_mm_complete` are written.

| Log | Content | Default |
|---|---|---|
| [`log_tcp_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete) | TCP connections with a complete handshake | on |
| [`log_tcp_nocomplete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete) | TCP connections with an incomplete handshake (e.g., unanswered SYNs) | on |
| [`log_udp_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-UDP-Complete) | UDP flows | on |
| [`log_mm_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-MM-Complete) | RTP and RTCP streams | on |
| [`log_tcp_periodic`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-and-UDP-Periodic) | periodic samples of the TCP connections | off |
| [`log_udp_periodic`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-and-UDP-Periodic) | periodic samples of the UDP flows | off |
| [`log_http_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-HTTP-Complete) | HTTP requests and responses | off |
| [`log_dns_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-DNS-Complete) | DNS requests and responses | off |

## Flows

A **TCP connection** starts when the first SYN segment is observed, and ends when either:

- the FIN/ACK or RST segments are observed;
- only SYN segments have been observed and no new packet arrives for 10 s
  (`TCP_Singleton_Time`);
- no packet has been observed (from both sides) for 5 min (`TCP_Idle_Time`).

Packets of connections whose opening SYN was not observed are ignored. When a connection
ends, it is written in `log_tcp_complete` if both the client and the server sent their SYN
segments (or the connection was closed by FIN segments in both directions), otherwise in
`log_tcp_nocomplete`.

A **UDP flow** starts with the first packet of a UDP socket pair. It ends when no packet has
been observed (from both sides) for 10 s after the first packet, if the flow has a single
packet (`UDP_Singleton_Time`), or for 3 min 20 s after the last packet (`UDP_Idle_Time`).
The client is the sender of the first packet.

The timeouts can be changed with `-G` (see [Global Constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants)); since
they are checked periodically, a flow can actually be closed up to `GC_Cycle_Time` (5 s)
later. Flows between two external hosts are ignored (see [Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output#traffic-directions)).

## Common columns

- `c_isint`, `s_isint`: 1 if the client/server address is internal (see
  [Usage](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Usage#internal-networks)).
- `c_iscrypto`, `s_iscrypto`: 1 if the client/server address is anonymized with Crypto-PAn
  (see [Privacy](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Privacy)).
- `fqdn`: the server name recovered by DN-Hunter, i.e. the name the client resolved via DNS
  before contacting the server (`-` if unknown, or if DN-Hunter is disabled with `-X`).
- Hostnames marked with `[$]` in the following pages are encrypted and Base64-encoded when the
  `--enc` option is used.
