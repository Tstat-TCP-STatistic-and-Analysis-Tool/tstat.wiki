The size of the internal data structures and some key operational parameters have default
values defined at compile time (in `tstat/param.h`). To tailor Tstat to the monitored link
without recompiling it, the defaults can be overridden at startup with the `-G` command line
option and an ini file with a `[globals]` section. The `[globals]` section is valid only in
the `-G` file, and cannot appear in the runtime configuration file (`-T`).

`tstat-conf/globals.conf` is a complete and commented example. `tstat -v` prints the current
values of all the parameters, in the same format.

| Parameter | Default | Description |
|---|---|---|
| **System dimensioning** | | |
| `max_tcp_pairs` | 180000 | Max number of concurrently tracked TCP flows |
| `max_udp_pairs` | 360000 | Max number of concurrently tracked UDP flows |
| `hash_table_size` | 2000003 | Size of the TCP/UDP flow hash tables (an odd, possibly prime, value larger than `max_tcp_pairs` and `max_udp_pairs`) |
| **System performance** | | |
| `tcp_idle_time` | 300.0 | Timeout to close an idle TCP flow [s] |
| `udp_idle_time` | 200.0 | Timeout to close an idle UDP flow [s] |
| `tcp_singleton_time` | 10.0 | Timeout to close a TCP flow with no packets after the SYN [s] |
| `udp_singleton_time` | 10.0 | Timeout to close a UDP flow with no packets after the first one [s] |
| `gc_cycle_time` | 5.0 | Period of the garbage collection of the flow tables [s] |
| `gc_split_ratio` | 10000 | Number of parts the garbage collection cycle is split into (must divide `max_tcp_pairs` and `max_udp_pairs`) |
| **Additional data structures** | | |
| `max_internal_hosts` | 100 | Max number of internal networks (`-N`) |
| `max_internal_ethers` | 20 | Max number of internal MAC addresses (`-M`) |
| `max_crypto_hosts` | 40 | Max number of anonymized networks (`-Y`) |
| `max_white_hosts` | 100 | Max number of whitelisted networks (`-W`) |
| `max_crypto_cache_size` | 130000 | Size of the cache of the anonymized addresses |
| `dns_cache_size` | 100000 | Size of the IPv4 DNS cache used by DN-Hunter |
| `dns_cache_size_ipv6` | 1000 | Size of the IPv6 DNS cache used by DN-Hunter |
| **Logs and measures** | | |
| `runtime_config_idle` | 21.0 | Interval between two checks of the runtime configuration file (`-T`) [s] |
| `runtime_mtime_counter` | 3 | Number of checks the runtime configuration file must stay unmodified before being applied |
| `max_time_step` | 300.0 | Interval between two RRD updates [s]; also the time unit of the log rotation |
| `dirs` | 12 | Number of `max_time_step` intervals after which a new output directory is created (live captures and `stdin`) |
| `log_periodic_interval` | 1.0 | Sampling interval of `log_tcp_periodic` and `log_udp_periodic` [s] |
| **Advanced parameters** | | |
| `max_seg_per_quad` | 100 | Max number of segments tracked for each quadrant of a TCP flow, used for the retransmission analysis (0 = unlimited) |
| `list_search_dept` | 200 | Max depth of the linear search in the flow tables |
| `min_delta_t_tcp_dup_pkt` | 2000.0 | Max inter-arrival time of two TCP packets to consider them network duplicates [us] |
| `min_delta_t_udp_dup_pkt` | 1000.0 | Max inter-arrival time of two UDP packets to consider them network duplicates [us] |
| `crypto_ipv6_mask_0` ... `crypto_ipv6_mask_3` | 0xffffffff, 0xf0f0f0f0, 0x0f0f0f0f, 0x00000000 | Masks applied to the four 32-bit words of IPv6 addresses before their anonymization |

A UDP/TCP flow is closed after at least `*_idle_time` seconds of inactivity; since the
check is done by the garbage collector, the actual timeout is between `*_idle_time` and
`*_idle_time + gc_cycle_time`.

The time step is also used by the RRDs: changing `max_time_step` changes the RRD step, so
existing RRD files must be recreated.

Parameter names are case-insensitive. Values can be integer or floating point, and integer
values can also be written in hexadecimal with the `0x` prefix. Types are loosely enforced:
integer values can be given to floating point parameters, but not the opposite. A warning or
an error is printed when a value is not valid.

Parameters of features removed from Tstat (`max_adx_slots`, `max_cloud_hosts`,
`entropy_sample`, `entropy_threshold`, `rate_sampling`, ...) are accepted and ignored with a
warning.
