Tstat produces three kinds of output:

- **Log files**, plain text files with one row per flow or message. They are enabled in the
  runtime configuration (`-T`) and described in [Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics).
- **RRD files**, time series of aggregated statistics, enabled with `-R` and `-r` and described
  in [RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD).
- **Packet level traces**, pcap files with the packets of selected protocols, enabled in the
  runtime configuration (`-T`) and described in
  [Runtime Configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration#packet-level-traces).

## Output directory

Logs and traces are written in an output directory, which is:

- the directory given with `-s`, if any;
- otherwise, `<file>.out` when analyzing the trace `<file>`, or `stdin` for live captures and
  for the standard input.

Inside it, Tstat creates a subdirectory named after the time of the first packet analyzed,
in the format `YYYY_MM_DD_HH_MM.out`, which contains the log files and the directories of the
packet level traces:

    <output dir>
    |-- CPanKey_<date>             (only with -Y, see Privacy)
    `-- 2025_03_21_16_25.out
        |-- log_tcp_complete
        |-- log_tcp_nocomplete
        |-- log_udp_complete
        |-- ...
        |-- traces00
        |   |-- log.txt
        |   |-- udp_dns.pcap
        |   `-- ...
        `-- traces01
            `-- ...

During live captures (and when reading from the standard input), Tstat closes the logs and
starts a new subdirectory every `Dirs` x `Max_Time_Step` seconds, i.e. every hour by default
(see [Global Constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants)). The logs are rotated also when the
`[options]` section of the runtime configuration changes.

The RRD files are not written in the output directory, but in the directory given with `-r`.

## Traffic directions

Tstat identifies hosts by their IP address. Given the internal networks (`-N` or `-M`, see
[Usage](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Usage#internal-networks)), each packet is:

- *outgoing* (`_out`): from an internal host to an external host;
- *incoming* (`_in`): from an external host to an internal host;
- *local* (`_loc`): between two internal hosts.

Packets between two external hosts are ignored. If no internal network is specified, all the
hosts are internal, so all the traffic is local.

For example, if Tstat is attached to the mirror port of a LAN switch, it observes i)
outgoing packets going to the default gateway, ii) incoming packets coming from the default
gateway, and iii) local packets.

Moreover, Tstat distinguishes the role of the hosts in each flow:

- the *client* opens the connection and the *server* replies; their packets are the
  *client-to-server* (`c2s`, `c_` prefix in the logs) and *server-to-client* (`s2c`, `s_`
  prefix) directions;
- for TCP, the client is the host sending the first SYN;
- for UDP, which has no connection setup, the client is the sender of the first packet of
  the flow.

The RRD statistics are named after the direction they refer to (e.g., `ip_len_in`,
`tcp_rtt_avg_c2s`), while the logs report the client and server addresses and whether each
of them is internal (columns `c_isint` and `s_isint`).
