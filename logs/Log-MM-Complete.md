Tstat writes statistics on the RTP and RTCP streams in `log_mm_complete`. Values are
separated by spaces.

Each UDP flow can carry several RTP/RTCP streams, identified by their SSRC, so a flow is
written as several rows: one for each SSRC and direction.

## Classification

RTP and RTCP are identified over UDP by a finite state machine that checks the version
field, the sequence numbers and the payload types. If the first packet of a UDP flow has:

* the version field set to 2,
* an admissible payload type (for RTP or RTCP),
* both UDP ports larger than 1024 (port 137, NetBIOS, would be a common false positive),

the flow is marked as a possible RTP/RTCP flow (`FIRST_RTP`/`FIRST_RTCP`). When the following
packets are observed, Tstat checks again that they can be interpreted as RTP:

* the version is equal to 2,
* a stream with the same SSRC is already present,
* the sequence number is the expected one for that SSRC.

If the checks succeed, the flow is marked as RTP and its analysis starts; every time a new
SSRC is found, a new record is allocated for its statistics. For RTCP, a simpler heuristic is
used: the version must be 2, the payload type a valid one, and both UDP ports larger than
1024.

According to RFC 7983, RTP, RTCP, DTLS, STUN, TURN and ZRTP can be multiplexed over the same
UDP flow, so these flows are classified as RTP_PLUS (type 29 in
[`log_udp_complete`](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-UDP-Complete#udp-type)), and the protocols observed in each
direction are reported in a bitmask (see below).

## Columns

| Col | Name | Unit | Description | Protocol |
|---|---|---|---|---|
| 1 | `a_proto` | R/T | R = RTP, T = RTCP | All |
| 2 | `direction` | C/S | stream direction: C (client to server) or S (server to client) | All |
| 3 | `c_proto` | 29/0 | client protocol: 29 = RTP_PLUS, 0 = unclassified | All |
| 4 | `c_ip` | - | client IP address | All |
| 5 | `c_port` | - | client UDP port | All |
| 6 | `c_internal` | 0/1 | 1 if the client IP address is internal | All |
| 7 | `c_iscrypto` | 0/1 | 1 if the client IP address is anonymized | All |
| 8 | `c_mux_prot` | - | protocols multiplexed in the client direction [*] | All |
| 9 | `s_proto` | 29/0 | server protocol: 29 = RTP_PLUS, 0 = unclassified | All |
| 10 | `s_ip` | - | server IP address | All |
| 11 | `s_port` | - | server UDP port | All |
| 12 | `s_internal` | 0/1 | 1 if the server IP address is internal | All |
| 13 | `s_iscrypto` | 0/1 | 1 if the server IP address is anonymized | All |
| 14 | `s_mux_prot` | - | protocols multiplexed in the server direction [*] | All |
| 15 | `packets` | - | number of packets of the stream | All |
| 16 | `ipg` | ms | average inter-packet gap | All |
| 17 | `jitter_avg` | ms/ts | average jitter: for RTP, computed by Tstat as in RFC 3550 [ms]; for RTCP, extracted from the RTCP header [codec timestamp units] | All |
| 18 | `jitter_max` | ms/ts | maximum jitter (as above) | All |
| 19 | `jitter_min` | ms/ts | minimum jitter (as above) | All |
| 20 | `ttl_avg` | - | average Time To Live | All |
| 21 | `ttl_max` | - | maximum Time To Live | All |
| 22 | `ttl_min` | - | minimum Time To Live | All |
| 23 | `starttime` | s | absolute start time (epoch) | All |
| 24 | `duration` | s | duration | All |
| 25 | `databytes` | bytes | data transferred | All |
| 26 | `speed` | bit/s | average bitrate | All |
| 27 | `SSRC` | - | SSRC of the stream | All |
| 28 | `losses` | - | lost packets, computed with a window-based algorithm | RTP |
| 29 | `oos` | - | out of sequence packets, computed with a window-based algorithm | RTP |
| 30 | `dup` | - | duplicate packets, computed with a window-based algorithm | RTP |
| 31 | `late` | - | late packets, computed with a window-based algorithm | RTP |
| 32 | `pt_id` | - | list of the RTP payload types of the stream | RTP |
| 33 | `pt_counters` | - | number of packets for each payload type (same order) | RTP |
| 34 | `bogus` | - | bogus resets | RTP |
| 35 | `rtcp_losses` | - | cumulative packet loss, extracted from the RTCP header | RTCP |
| 36 | `rtcp_fraclost` | % | average fraction lost, extracted from the RTCP header | RTCP |
| 37 | `rtcp_lenpack` | - | length of the associated RTP stream [packets] | RTCP |
| 38 | `rtcp_lenbytes` | bytes | length of the associated RTP stream [bytes] | RTCP |
| 39 | `rtt_avg` | ms | average Round Trip Time | RTCP |
| 40 | `rtt_max` | ms | maximum Round Trip Time | RTCP |
| 41 | `rtt_min` | ms | minimum Round Trip Time | RTCP |
| 42 | `rtt_samples` | - | number of RTT samples | RTCP |
| 43 | `rtcp_trunc` | - | RTCP header errors (bitmask): 1 = truncated header, 2 = too many report blocks | RTCP |
| 44 | `rtp_max_payload` | bytes | maximum RTP payload | RTP |
| 45 | `rtp_min_payload` | bytes | minimum RTP payload | RTP |
| 46 | `rtp_avg_payload` | bytes | average RTP payload | RTP |
| 47 | `rtp_stdev_payload` | bytes | standard deviation of the RTP payload | RTP |
| 48 | `jitter8k_avg` | ms | average jitter, as for 8000 Hz audio (RFC 3550) | RTP |
| 49 | `jitter8k_max` | ms | maximum jitter, as for 8000 Hz audio (RFC 3550) | RTP |
| 50 | `jitter8k_min` | ms | minimum jitter, as for 8000 Hz audio (RFC 3550) | RTP |
| 51 | `jitter90k_avg` | ms | average jitter, as for 90000 Hz video (RFC 3550) | RTP |
| 52 | `jitter90k_max` | ms | maximum jitter, as for 90000 Hz video (RFC 3550) | RTP |
| 53 | `jitter90k_min` | ms | minimum jitter, as for 90000 Hz video (RFC 3550) | RTP |

[*] Bitmask of the protocols multiplexed on the flow, according to RFC 7983:

```
   XXXXXXXX
    ^^^^^^^
    |||||||____ RTP
    ||||||_____ RTCP
    |||||______ DTLS
    ||||_______ STUN
    |||________ TURN
    ||_________ ZRTP
    |__________ MTURN (not in RFC 7983)
```

No bit set (0) means "no protocol/unknown", while the other bits are set when a packet of
that type is observed on the flow. Common values are 1 (RTP), 3 (RTP/RTCP), 7
(RTP/RTCP/DTLS), 11 (RTP/RTCP/STUN), and 15 (RTP/RTCP/DTLS/STUN).
