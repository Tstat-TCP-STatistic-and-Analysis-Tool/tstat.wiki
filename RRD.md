Tstat collects aggregated statistics in *histograms*: for example, `ip_len_in` counts the
incoming IP packets for each packet length. Every `Max_Time_Step` (5 minutes by default)
Tstat computes the configured statistics on each histogram, writes them to Round Robin
Databases (RRD) through the RRDtool library, and resets the histograms.

The RRD output is enabled by giving both the configuration file and the output directory:

    tstat -N net.conf -R tstat-conf/rrd.conf -r rrd_data -l -i eth0

The RRD updates can be paused and resumed at runtime with the `rrd_engine` parameter of the
runtime configuration (see [Runtime Configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration)).

## Configuration

The configuration file (`-R`) contains one line for each histogram to store, listing the
statistics to compute:

    histogram_name [hit] [avg] [min] [max] [var] [stdev] [idx:i1,i2,...[,other]] [prc:p1,p2,...]

| Keyword | Statistic |
|---|---|
| `hit` | number of samples in the interval |
| `avg`, `min`, `max`, `var`, `stdev` | average, minimum, maximum, variance and standard deviation of the samples |
| `idx:i1,i2,...` | number of samples equal to each of the listed values (i.e., falling in the bin of that value) |
| `other` (inside `idx`) | number of samples not counted in any of the listed values |
| `prc:p1,p2,...` | the listed percentiles (floating point values) |

Lines starting with `#` are comments. For example:

    # IP packet length: average, specific values and distribution
    ip_len_in           avg idx:40,1500,other prc:50,90,95,99

    # TCP well known ports: 20 FTP-DATA, 21 FTP, 22 SSH, 23 telnet, 25 SMTP, 80 HTTP
    tcp_port_dst_in     idx:20,21,22,23,25,80,other

    # approximation of the RTT distribution, incoming path contribution only
    tcp_rtt_avg_in      prc:0.1,1,5,10,25,50,75,90,95,99,99.9

`tstat-conf/rrd.conf` is a complete configuration covering all the main statistics, and a
good starting point. With it, Tstat creates about 1000 RRD files.

## RRD files

Each statistic is stored in its own file in the `-r` directory, named
`<histogram>.<statistic>.rrd`. For example, the line

    tstat_var avg min max stdev var idx:e,f,other prc:i,j

produces the files:

    tstat_var.{avg,min,max,stdev,var}.rrd
    tstat_var.idx{e,f,oth}.rrd
    tstat_var.prc{i,j}.rrd

Integer percentiles are written without decimals (`prc95`), the others with three decimals
(`prc99.900`).

The files are created at the first update, with a step equal to `Max_Time_Step` and four
MRTG-like archives (averages of the samples):

| Archive | Resolution | Rows | Time span |
|---|---|---|---|
| daily | 5 minutes | 600 | about 2 days |
| weekly | 30 minutes | 700 | about 2 weeks |
| monthly | 2 hours | 775 | about 2 months |
| yearly | 1 day | 797 | about 2 years |

The resolutions refer to the default `Max_Time_Step` of 5 minutes. Existing files are reused
and never recreated, so remove them after changing `Max_Time_Step`.

The databases can be read with the standard RRDtool commands, such as `rrdtool graph`,
`rrdtool fetch`, `rrdtool dump`, `rrdtool xport` and `rrdtool last`, to whose manual pages
we refer for further information. Their size does not depend on the traffic: with
`tstat-conf/rrd.conf` the whole database takes about 25 MB.

## Bitrate and classification histograms

Some histograms do not count samples: at the end of every interval, they contain the
average bitrate [bit/s] of each class of traffic, and the RRD statistic `idxN` is the bitrate
of class `N`:

| Histograms | Classes |
|---|---|
| `ip_bitrate_{in,out,loc}` | 0 = TCP, 1 = UDP, 2 = ICMP, 3 = all IP traffic |
| `L3_bitrate_{in,out,loc}` | 0 = TCP/IPv4, 1 = UDP/IPv4, 2 = other IPv4, 3 = TCP/IPv6, 4 = UDP/IPv6, 5 = other IPv6 |
| `tcp_bitrate_{in,out,loc}`, `udp_bitrate_{in,out,loc}` | application protocol (see below) |

In the same way, the `L4_flow_number` histogram counts the flows by transport protocol (0 =
TCP, 1 = UDP), `L3_protocol_{in,out,loc}` counts the packets by the classes of
`L3_bitrate_*`, and the `L7_TCP_num_*` and `L7_UDP_num_*` histograms count the flows by
application protocol:

| Value | Protocol | Value | Protocol |
|---|---|---|---|
| 0 | HTTP | 33 | SSL/TLS |
| 1 | RTP | 36 | DNS |
| 2 | RTCP | 37 | SSH |
| 4 | RTSP | 38 | RTMP |
| 25 | SMTP | 44 | DTLS |
| 26 | POP3 | 45 | QUIC |
| 27 | IMAP | 47 | MTURN |
| | | 49 | Unknown |

The values of the protocols that are no longer classified are not reused, so that the RRDs
created by older versions of Tstat stay consistent.

## List of the histograms

The following table lists all the histograms available in Tstat, with the suffix of the
traffic direction they refer to (see [Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output#traffic-directions)).

| Name | Description |
|---|---|
| `ip_protocol_in` | IP protocol - incoming packets |
| `ip_protocol_out` | IP protocol - outgoing packets |
| `ip_protocol_loc` | IP protocol - local packets |
| `ip_bitrate_in` | IP bitrate [bit/s] - incoming packets |
| `ip_bitrate_out` | IP bitrate [bit/s] - outgoing packets |
| `ip_bitrate_loc` | IP bitrate [bit/s] - local packets |
| `ip_len_out` | IP packet length [byte] - outgoing packets |
| `ip_len_in` | IP packet length [byte] - incoming packets |
| `ip_len_loc` | IP packet length [byte] - local packets |
| `ip_ttl_out` | IP TTL - outgoing packtes |
| `ip_ttl_in` | IP TTL - incoming packets |
| `ip_ttl_loc` | IP TTL - local packets |
| `ip_tos_out` | IP TOS - outgoing packets |
| `ip_tos_in` | IP TOS - incoming packets |
| `ip_tos_loc` | IP TOS - local packets |
| `ip6_protocol_in` | IPv6 protocol - incoming packets protocol type |
| `ip6_hop_limit_in` | IPv6 protocol - incoming packets hop limit |
| `ip6_plen_in` | IPv6 protocol - incoming packets payload length |
| `ip6_protocol_out` | IPv6 protocol - outgoing packets protocol type |
| `ip6_hop_limit_out` | IPv6 protocol - outgoing packets hop limit |
| `ip6_plen_out` | IPv6 protocol - outgoing packets payload length |
| `ip6_protocol_loc` | IPv6 protocol -  local packets protocol type |
| `ip6_hop_limit_loc` | IPv6 protocol - local packets hop limit |
| `ip6_plen_loc` | IPv6 protocol - local packets payload length |
| `icmpv6_type_in` | ICMPv6 protocol - incoming traffic type |
| `icmpv6_type_loc` | ICMPv6 protocol - local traffic type |
| `icmpv6_type_out` | ICMPv6 protocol - outgoing traffic type |
| `tcp_port_src_in` | TCP source port - incoming segments |
| `tcp_port_src_out` | TCP source port - outgoing segments |
| `tcp_port_src_loc` | TCP source port - local segments |
| `tcp_port_dst_in` | TCP destination port - incoming segments |
| `tcp_port_dst_out` | TCP destination port - outgoing segments |
| `tcp_port_dst_loc` | TCP destination port - local segments |
| `tcp_port_synsrc_in` | TCP source port of SYN segments - incoming segments |
| `tcp_port_synsrc_out` | TCP source port of SYN segments - outgoing segments |
| `tcp_port_synsrc_loc` | TCP source port of SYN segments - local segments |
| `tcp_port_syndst_in` | TCP destination port of SYN segments - incoming segments |
| `tcp_port_syndst_out` | TCP destination port of SYN segments - outgoing segments |
| `tcp_port_syndst_loc` | TCP destination port of SYN segments - local segments |
| `tcp_bitrate_in` | TCP application bitrate [bit/s] - incoming segments |
| `tcp_bitrate_out` | TCP application bitrate [bit/s] - outgoing segments |
| `tcp_bitrate_loc` | TCP application bitrate [bit/s] - local segments |
| `tcp_opts_SACK` | TCP option: SACK |
| `tcp_opts_WS` | TCP option: WindowScale |
| `tcp_opts_TS` | TCP option: Timestamp |
| `tcp_opts_MPTCP` | TCP option: MPTCP |
| `tcp_mss_a` | TCP declared client MSS [byte] |
| `tcp_mss_b` | TCP declared server MSS [byte] |
| `tcp_mss_used` | TCP negotiated MSS [byte] |
| `tcp_win_ini` | TCP initial RWND [byte] |
| `tcp_win_avg` | TCP average RWND [byte] |
| `tcp_win_max` | TCP max RWND [byte] |
| `tcp_cwnd` | TCP in-flight-size [byte] |
| `tcp_cl_p_out` | TCP flow length [packet] - outgoing flows |
| `tcp_cl_p_in` | TCP flow length [packet] - incoming flows |
| `tcp_cl_p_loc` | TCP flow length [packet] - local flows |
| `tcp_cl_p_c2s` | TCP flow length [packet] - clientflows |
| `tcp_cl_p_s2c` | TCP flow length [packet] - server flows |
| `tcp_cl_b_s_out` | TCP flow length [byte] - fine granularity histogram - outgoing flows |
| `tcp_cl_b_s_in` | TCP flow length [byte] - fine granularity histogram - incoming flows |
| `tcp_cl_b_s_loc` | TCP flow length [byte] - fine granularity histogram - local flows |
| `tcp_cl_b_l_out` | TCP flow length [byte] - coarse granularity histogram - outgoing flows |
| `tcp_cl_b_l_in` | TCP flow length [byte] - coarse granularity histogram - incoming flows |
| `tcp_cl_b_l_loc` | TCP flow length [byte] - coarse granularity histogram - local flows |
| `tcp_cl_b_s_c2s` | TCP flow length [byte] - fine granularity histogram - client flows |
| `tcp_cl_b_s_s2c` | TCP flow length [byte] - fine granularity histogram - server flows |
| `tcp_cl_b_l_c2s` | TCP flow length [byte] - coarse granularity histogram - client flows |
| `tcp_cl_b_l_s2c` | TCP flow length [byte] - coarse granularity histogram - server flows |
| `tcp_rtt_min_out` | TCP flow minimum RTT [ms] - outgoing flows |
| `tcp_rtt_min_in` | TCP flow minimum RTT [ms]- incoming flows |
| `tcp_rtt_min_loc` | TCP flow minimum RTT - local flows |
| `tcp_rtt_min_c2s` | TCP flow minimum RTT [ms] - client flows |
| `tcp_rtt_min_s2c` | TCP flow minimum RTT [ms] - server flows |
| `tcp_rtt_avg_out` | TCP flow average RTT [ms] - outgoing flows |
| `tcp_rtt_avg_in` | TCP flow average RTT [ms] - incoming flows |
| `tcp_rtt_avg_loc` | TCP flow average RTT [ms] - local flows |
| `tcp_rtt_avg_c2s` | TCP flow average RTT [ms] - client flows |
| `tcp_rtt_avg_s2c` | TCP flow average RTT [ms] - server flows |
| `tcp_rtt_max_out` | TCP flow maximum RTT [ms] - outgoing flows |
| `tcp_rtt_max_in` | TCP flow maximum RTT [ms] - incoming flows |
| `tcp_rtt_max_loc` | TCP flow maximum RTT [ms] - local flows |
| `tcp_rtt_max_c2s` | TCP flow maximum RTT [ms] - client flows |
| `tcp_rtt_max_s2c` | TCP flow maximum RTT [ms] - server flows |
| `tcp_rtt_stdev_out` | TCP flow RTT standard deviation [ms] - outgoing flows |
| `tcp_rtt_stdev_in` | TCP flow RTT standard deviation [ms] - incoming flows |
| `tcp_rtt_stdev_loc` | TCP flow RTT standard deviation [ms] - local flows |
| `tcp_rtt_stdev_c2s` | TCP flow RTT standard deviation [ms] - client flows |
| `tcp_rtt_stdev_s2c` | TCP flow RTT standard deviation [ms] - server flows |
| `tcp_rtt_cnt_out` | TCP flow RTT valid samples - outgoing flows |
| `tcp_rtt_cnt_in` | TCP flow RTT valid samples - incoming flows |
| `tcp_rtt_cnt_loc` | TCP flow RTT valid samples - local flows |
| `tcp_rtt_cnt_c2s` | TCP flow RTT valid samples - client flows |
| `tcp_rtt_cnt_s2c` | TCP flow RTT valid samples - server flows |
| `tcp_anomalies_in` | TCP total number of anomalies - incoming flows |
| `tcp_anomalies_out` | TCP total number of anomalies - outgoing flows |
| `tcp_anomalies_loc` | TCP total number of anomalies - local flows |
| `tcp_anomalies_c2s` | TCP total number of anomalies - client flows |
| `tcp_anomalies_s2c` | TCP total number of anomalies - server flows |
| `tcp_rtx_RTO_in` | TCP Number of RTO Retransmission - incoming flows |
| `tcp_rtx_RTO_out` | TCP Number of RTO Retransmission - outgoing flows |
| `tcp_rtx_RTO_loc` | TCP Number of RTO Retransmission - local flows |
| `tcp_rtx_RTO_c2s` | TCP Number of RTO Retransmission - client flows |
| `tcp_rtx_RTO_s2c` | TCP Number of RTO Retransmission - server flows |
| `tcp_rtx_FR_in` | TCP number of FR Retransmission - incoming flows |
| `tcp_rtx_FR_out` | TCP Number of FR Retransmission - outgoing flows |
| `tcp_rtx_FR_loc` | TCP Number of FR Retransmission - local flows |
| `tcp_rtx_FR_c2s` | TCP Number of FR Retransmission - client flows |
| `tcp_rtx_FR_s2c` | TCP number of FR Retransmission - server flows |
| `tcp_reordering_in` | TCP number of packet reordering - incoming flows |
| `tcp_reordering_out` | TCP number of packet reordering - outgoing flows |
| `tcp_reordering_loc` | TCP number of packet reordering - local flows |
| `tcp_reordering_c2s` | TCP number of packet reordering - client flows |
| `tcp_reordering_s2c` | TCP number of packet reordering - server flows |
| `tcp_net_dup_in` | TCP number of Network duplicates - incoming flows |
| `tcp_net_dup_out` | TCP number of Network duplicates - outgoing flows |
| `tcp_net_dup_loc` | TCP number of Network duplicates - local flows |
| `tcp_net_dup_c2s` | TCP number of Network duplicates - client flows |
| `tcp_net_dup_s2c` | TCP number of Network duplicates - server flows |
| `tcp_unknown_in` | TCP number of unknown anomalies - incoming flows |
| `tcp_unknown_out` | TCP number of unknown anomalies - outgoing flows |
| `tcp_unknown_loc` | TCP number of unknown anomalies - local flows |
| `tcp_unknown_c2s` | TCP number of unknown anomalies - client flows |
| `tcp_unknown_s2c` | TCP number of unknown anomalies - server flows |
| `tcp_flow_control_in` | TCP number of Flow Control - incoming flows |
| `tcp_flow_ctrl_out` | TCP number of Flow Control - outgoing flows |
| `tcp_flow_ctrl_loc` | TCP number of Flow Control - local flows |
| `tcp_flow_ctrl_c2s` | TCP number of Flow Control - client flows |
| `tcp_flow_ctrl_s2c` | TCP number of Flow Control - server flows |
| `tcp_unnecessary_rtx_RTO_in` | TCP number of Unneeded RTO retransmission - incoming flows |
| `tcp_unnrtx_RTO_out` | TCP number of Unneeded RTO retransmission - outgoing flows |
| `tcp_unnrtx_RTO_loc` | TCP number of Unneeded RTO retransmission - local flows |
| `tcp_unnrtx_RTO_c2s` | TCP number of Unneeded RTO retransmission - client flows |
| `tcp_unnrtx_RTO_s2c` | TCP number of Unneeded RTO retransmission - server flows |
| `tcp_unnecessary_rtx_FR_in` | TCP number of Unneeded FR retransmission - incoming flows |
| `tcp_unnrtx_FR_out` | TCP number of Unneeded FR retransmission - outgoing flows |
| `tcp_unnrtx_FR_loc` | TCP number of Unneeded FR retransmission - local flows |
| `tcp_unnrtx_FR_c2s` | TCP number of Unneeded FR retransmission - client flows |
| `tcp_unnrtx_FR_s2c` | TCP number of Unneeded FR retransmission - server flows |
| `tcp_tot_time` | TCP flow lifetime [ms] |
| `tcp_thru_c2s` | TCP throughput [kbps] - client flows |
| `tcp_thru_s2c` | TCP throughput [kbps] - server flows |
| `tcp_thru_lf_c2s` | TCP throughput [kbps] - client large flows |
| `tcp_thru_lf_s2c` | TCP throughput [kbps] - server large flows |
| `tcp_interrupted` | TCP Early interrupted flows |
| `udp_cl_p_out` | UDP flow length [packet] - outgoing |
| `udp_cl_p_in` | UDP flow length [packet] - incoming |
| `udp_cl_p_loc` | UDP flow length [packet] - local |
| `udp_cl_b_s_out` | UDP flow length [byte] - outgoing |
| `udp_cl_b_s_in` | UDP flow length [byte] - incoming |
| `udp_cl_b_s_loc` | UDP flow length [byte] - local |
| `udp_cl_b_l_out` | UDP flow length [byte] - outgoing |
| `udp_cl_b_l_in` | UDP flow length [byte] - incoming |
| `udp_cl_b_l_loc` | UDP flow length [byte] - local |
| `udp_tot_time` | UDP flow lifetime [ms] |
| `udp_port_dst_in` | UDP destination post - incoming packets |
| `udp_port_dst_out` | UDP destination port - outgoing packets |
| `udp_port_dst_loc` | UDP destination port - local packets |
| `udp_port_flow_dst` | UDP destination port per flow |
| `mm_type_in` | stream type - incoming flows |
| `mm_type_out` | stream type - outgoing flows |
| `mm_type_loc` | stream type - local flows |
| `mm_uni_multi_in` | unicast/multicast flows - incoming flows |
| `mm_uni_multi_out` | unicast/multicast flows - outgoing flows |
| `mm_uni_multi_loc` | unicast/multicast flows - local flows |
| `mm_rtp_pt_in` | RTP payload type |
| `mm_rtp_pt_out` | RTP payload type |
| `mm_rtp_pt_loc` | RTP payload type |
| `mm_tot_time_in` | stream flow lifetime [s] - incoming flows |
| `mm_tot_time_out` | stream flow lifetime [s] - outgoing flows |
| `mm_tot_time_loc` | stream flow lifetime [s] - local flows |
| `mm_tot_time_s_in` | short stream flow lifetime [ms] - incoming flows |
| `mm_tot_time_s_out` | short stream flow lifetime [ms] - outgoing flows |
| `mm_tot_time_s_loc` | short stream flow lifetime [ms] - local flows |
| `mm_cl_p_out` | long stream flow length [packet] - outgoing flows |
| `mm_cl_p_in` | long stream flow length [packet] - incoming flows |
| `mm_cl_p_loc` | long stream flow length [packet] - local flows |
| `mm_cl_b_out` | long stream flow length [bytes] - outgoing flows |
| `mm_cl_b_in` | long stream flow length [bytes] - incoming flows |
| `mm_cl_b_loc` | long stream flow length [bytes] - local flows |
| `mm_cl_p_s_out` | short stream flow length [packet] - outgoing flows |
| `mm_cl_p_s_in` | short stream flow length [packet] - incoming flows |
| `mm_cl_p_s_loc` | short stream flow length [packet] - local flows |
| `mm_cl_b_s_out` | short stream flow length [bytes] - outgoing flows |
| `mm_cl_b_s_in` | short stream flow length [bytes] - incoming flows |
| `mm_cl_b_s_loc` | short stream flow length [bytes] - local flows |
| `mm_avg_bitrate_out` | stream bitrate [kbit/s] - outgoing flows |
| `mm_avg_bitrate_in` | stream bitrate [kbit/s] - incoming flows |
| `mm_avg_bitrate_loc` | stream bitrate [kbit/s] - local flows |
| `mm_avg_ipg_in` | stream average IPG [0.1 ms]- incoming flows |
| `mm_avg_ipg_out` | stream average IPG [0.1 ms] - outgoing flows |
| `mm_avg_ipg_loc` | stream average IPG [0.1 ms] - local flows |
| `mm_avg_jitter_in` | stream average jitter [0.1 ms] - incoming flows |
| `mm_avg_jitter_out` | stream average jitter [0.1 ms] - outgoing flows |
| `mm_avg_jitter_loc` | stream average jitter [0.1 ms] - local flows |
| `mm_n_oos_in` | stream number of out-of-sequence packets - incoming flows |
| `mm_n_oos_out` | stream number of out-of-sequence packets - outgoing flows |
| `mm_n_oos_loc` | stream number of out-of-sequence packets - local flows |
| `mm_p_oos_in` | stream prob of out-of-sequence packets - incoming flows |
| `mm_p_oos_out` | stream prob of out-of-sequence packets - outgoing flows |
| `mm_p_oos_loc` | stream prob of out-of-sequence packets - local flows |
| `mm_p_dup_in` | stream prob of duplicate packets - incoming flows  |
| `mm_p_dup_out` | stream prob of duplicate packets - outgoing flows |
| `mm_p_dup_loc` | stream prob of duplicate packets - local flows |
| `mm_p_lost_in` | stream prob of lost packets - incoming flows  |
| `mm_p_lost_out` | stream prob of lost packets - outgoing flows |
| `mm_p_lost_loc` | stream prob of lost packets - local flows |
| `mm_p_late_in` | stream prob of late packets - incoming flows  |
| `mm_p_late_out` | stream prob of late packets - outgoing flows |
| `mm_p_late_loc` | stream prob of late packets - local flows |
| `mm_burst_loss_in` | stream burst length [packet]- incoming flows  |
| `mm_burst_loss_out` | stream burst length [packet] - outgoing flows |
| `mm_burst_loss_loc` | stream burst length [packet] - local flows |
| `mm_reord_p_n_in` | stream number of reordered packets - incoming flows  |
| `mm_reord_p_n_out` | stream number of reordered packets - outgoing flows |
| `mm_reord_p_n_loc` | stream number of reordered packets - local flows |
| `mm_reord_delay_in` | stream delay of reordered packets - incoming flows  |
| `mm_reord_delay_out` | stream delay of reordered packets - outgoing flows |
| `mm_reord_delay_loc` | stream delay of reordered packets - local flows |
| `mm_oos_p_in` | stream number of out of sequence packets - incoming flows |
| `mm_oos_p_out` | stream number of out of sequence packets - outgoing flows |
| `mm_oos_p_loc` | stream number of out of sequence packets - local flows |
| `rtcp_cl_p_out` | RTCP flow length [packet] - outgoing flows |
| `rtcp_cl_p_in` | RTCP flow length [packet] - incoming flows |
| `rtcp_cl_p_loc` | RTCP flow length [packet] - local flows |
| `rtcp_cl_b_out` | RTCP flow length [bytes] - outgoing flows |
| `rtcp_cl_b_in` | RTCP flow length [bytes] - incoming flows |
| `rtcp_cl_b_loc` | RTCP flow length [bytes] - local flows |
| `rtcp_avg_inter_in` | RTCP interarrival delay - incoming flows |
| `rtcp_avg_inter_out` | RTCP interarrival delay - outgoing flows |
| `rtcp_avg_inter_loc` | RTCP interarrival delay - local flows |
| `rtcp_rtt_in` | RTCP round trip time [ms] - incoming flows |
| `rtcp_rtt_loc` | RTCP round trip time [ms] - local flows |
| `rtcp_rtt_out` | RTCP round trip time [ms] - outgoing flows |
| `rtcp_jitter_in` | RTCP jitter during interval - incoming flows |
| `rtcp_jitter_loc` | RTCP jitter during interval - local flows |
| `rtcp_jitter_out` | RTCP jitter during interval - outgoing flows |
| `rtcp_lost_in` | RTCP lost packets during interval - incoming flows |
| `rtcp_lost_loc` | RTCP lost packets during interval - local flows |
| `rtcp_lost_out` | RTCP lost packets during interval - outgoing flows |
| `rtcp_dup_in` | RTCP duplicated packets during interval - incoming flows |
| `rtcp_dup_loc` | RTCP duplicated packets during interval - local flows |
| `rtcp_dup_out` | RTCP duplicated packets during interval - outgoing flows |
| `rtcp_f_lost_in` | RTCP fraction of lost packets during interval [%.] - incoming flows |
| `rtcp_f_lost_loc` | RTCP fraction of lost packets during interval [%.] - local flows |
| `rtcp_f_lost_out` | RTCP fraction of lost packets during interval [%.] - outgoing flows |
| `rtcp_t_lost_in` | RTCP lost packets per flow - incoming flows |
| `rtcp_t_lost_loc` | RTCP lost packets per flow - local flows |
| `rtcp_t_lost_out` | RTCP lost packets per flow - outgoing flows |
| `rtcp_mm_cl_p_in` | RTCP associated MM flow length [pkts] - incoming flows |
| `rtcp_mm_cl_p_loc` | RTCP associated MM flow length [pkts] - local flows |
| `rtcp_mm_cl_p_out` | RTCP associeted MM flow length [pkts] - outgoing flows |
| `rtcp_mm_cl_b_in` | RTCP assocaited MM flow length [bytes] - incoming flows |
| `rtcp_mm_cl_b_loc` | RTCP associated MM flow length [bytes] - local flows |
| `rtcp_mm_cl_b_out` | RTCP associated MM flow length [bytes] - outgoing flows |
| `rtcp_mm_bt_in` | RTCP associated MM flow avg bitrate during interval [kbit/s] - incoming flows |
| `rtcp_mm_bt_loc` | RTCP associated MM flow avg bitrate during interval [kbit/s] - local flows |
| `rtcp_mm_bt_out` | RTCP associated MM flow average bitrate during interval [kbit/s] - outgoing flows |
| `rtcp_bt_in` | RTCP average bitrate [bit/s] - incoming flows |
| `rtcp_bt_loc` | RTCP average bitrate [bit/s] - local flows |
| `rtcp_bt_out` | RTCP average bitrate [bit/s] - outgoing flows |
| `L4_flow_number` | Number of tracked TCP/UDP flow |
| `L7_TCP_num_out` | Number of tracked TCP flow per applications - outgoing flows |
| `L7_TCP_num_in` | Number of tracked TCP flow per applications - incoming flows  |
| `L7_TCP_num_loc` | Number of tracked TCP flow per applications - local flows |
| `L7_UDP_num_out` | Number of tracked UDP flow per applications - outgoing flows |
| `L7_UDP_num_in` | Number of tracked UDP flow per applications - incoming flows  |
| `L7_UDP_num_loc` | Number of tracked UDP flow per applications - local flows |
| `udp_bitrate_in` | UDP application bitrate [bit/s] - incoming segments |
| `udp_bitrate_out` | UDP application bitrate [bit/s] - outgoing segments |
| `udp_bitrate_loc` | UDP application bitrate [bit/s] - local segments |
| `L3_protocol_out` | Layer 3 protocols - outgoing packets |
| `L3_protocol_in` | Layer 3 protocols - incoming packets |
| `L3_protocol_loc` | Layer 3 protocols - local packets |
| `L3_bitrate_in` | Layer 3 bitrate [bit/s] - incoming packets |
| `L3_bitrate_out` | Layer 3 bitrate [bit/s] - outgoing packets |
| `L3_bitrate_loc` | Layer 3 bitrate [bit/s] - local packets |
