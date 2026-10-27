Tstat writes every tracked UDP flow in `log_udp_complete`: see
[Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics#flows) for the definition of a UDP flow. Values are separated by
spaces, and columns are grouped by direction: C2S (client-to-server) and S2C
(server-to-client), the client being the sender of the first packet.

| C2S | S2C | Name | Unit | Description |
|---|---|---|---|---|
| 1 | 10 | `c_ip` / `s_ip` | - | IP address of the client/server |
| 2 | 11 | `c_port` / `s_port` | - | UDP port of the client/server |
| 3 | 12 | `*_first_abs` | ms | absolute time of the first packet from the client/server (epoch) |
| 4 | 13 | `*_durat` | s | time between the first and the last packet from the client/server |
| 5 | 14 | `*_bytes_all` | bytes | number of bytes sent in the UDP payload |
| 6 | 15 | `*_pkts_all` | - | number of packets sent by the client/server |
| 7 | 16 | `*_isint` | 0/1 | 1 if the IP address is internal |
| 8 | 17 | `*_iscrypto` | 0/1 | 1 if the IP address is anonymized with Crypto-PAn |
| 9 | 18 | `*_type` | - | protocol identified in each direction (see [below](#udp-type)) |

| Col | Name | Unit | Description |
|---|---|---|---|
| 19 | `fqdn` | - | server name recovered by DN-Hunter [$] |
| 20 | `quic_SNI` | - | QUIC: server name indicated by the client in the TLS Client Hello [$] |
| 21 | `quic_UA` | - | QUIC: User Agent advertised by the client (Google QUIC transport parameter), percent-encoded [$] |
| 22 | `quic_c_vers` | - | QUIC: version of the client Initial packets (e.g., `0x00000001`) |
| 23 | `quic_s_vers` | - | QUIC: version of the server Initial packets |
| 24 | `quic_zero_rtt` | - | QUIC: number of 0-RTT packets |
| 25 | `quic_ech` | bytes | QUIC: length of the Encrypted Client Hello extension, if any |

Columns 22-25 are `-` and `0` for non-QUIC flows.

[$] If the `--enc` command line option is used, this field contains an encrypted,
Base64-encoded value (see [Privacy](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Privacy)).

Unless Tstat has been built with `PACKET_STATS=0` (see
[Installation](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Installation#build-options)), 52 more columns follow, with the same meaning
as in the advanced set of [`log_tcp_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete#advanced-set)
(except for the PSH-related ones): `c_pktsize_count`, `c_pktsize1` ... `c_pktsize10`, the
same for the server, the inter-arrival times `c_sit1` ... `c_sit9` and `s_sit1` ... `s_sit9`,
and the averages `*_pkts_data`, `*_pkts_data_avg`, `*_pkts_data_std`, `*_seg_cnt`,
`*_sit_avg` and `*_sit_std`.

## QUIC

A flow is classified as QUIC when the client and the server exchange Initial packets with the
same version. The SNI is extracted by decrypting the client Initial packets, which is
possible for QUIC version 1, drafts 23-32 and the mvfst versions used by Meta
(`0xfaceb002`, `0xfaceb00e`).

QUIC connections whose handshake is not observed (e.g., started before Tstat, or
continuing on a new address after a connection migration) are classified as unknown and have
no SNI.

## UDP type

`c_type` and `s_type` (columns 9 and 18) report the protocol identified in each direction:

| Value | Name | Description |
|---|---|---|
| 0 | `UDP_UNKNOWN` | unknown (unclassified) |
| 1 | `FIRST_RTP` | unknown (possible unclassified RTP flow) |
| 2 | `FIRST_RTCP` | unknown (possible unclassified RTCP flow) |
| 3 | `RTP` | RTP |
| 4 | `RTCP` | RTCP |
| 19 | `DNS` | DNS |
| 26 | `UDP_DTLS` | DTLS |
| 27 | `UDP_QUIC` | QUIC |
| 28 | `FIRST_RTP_PLUS` | unknown (possible unclassified RTP_PLUS flow) |
| 29 | `RTP_PLUS` | RTP_PLUS: RTP/RTCP/STUN/DTLS multiplexed flow (see [Log MM Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-MM-Complete)) |
| 30 | `UDP_MTURN` | Multiplexed TURN, used by Skype and MS Teams |

The values of the protocols no longer classified are not reused, so the logs of older
versions of Tstat remain consistent.
