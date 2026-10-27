Tstat (TCP STatistic and Analysis Tool) is a passive traffic analyzer. It reads packets from a
live interface or from a pcap/pcapng trace, rebuilds the TCP connections and the UDP flows,
classifies them at the application layer, and produces:

- **Log files**: one row per flow (TCP, UDP, RTP/RTCP) or per message (HTTP, DNS), with
  network, transport and application layer measurements. See [Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics).
- **Round Robin Databases (RRD)**: time series of aggregated statistics (distributions,
  averages, percentiles) updated every 5 minutes. See [RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD).
- **Packet level traces**: pcap files with the packets of selected protocols. See
  [Runtime Configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration#packet-level-traces).

Tstat is also available as a shared library, [Libtstat](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Libtstat), used for example by
[tstat-dpdk](https://github.com/Tstat-TCP-STatistic-and-Analysis-Tool/tstat-dpdk) to analyze
high-speed links.

## Documentation

- [Installation](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Installation): requirements, build options and installation
- [Usage](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Usage): command line options, live capture and trace analysis
- [Output](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Output): structure of the output directory and traffic directions
- [Runtime Configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration): logs, log options and packet traces
  enabled at runtime (`-T`)
- [Global Constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants): internal parameters overridden at startup (`-G`)
- [RRD](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/RRD): RRD configuration and list of the available statistics
- [Privacy](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Privacy): anonymization of addresses and hostnames
- [Libtstat](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Libtstat): the Tstat shared library and its API
- Logs:
  - [Log Basics](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-Basics)
  - [Log TCP Complete and No Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-Complete-and-No-Complete)
  - [Log UDP Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-UDP-Complete)
  - [Log TCP and UDP Periodic](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-TCP-and-UDP-Periodic)
  - [Log DNS Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-DNS-Complete)
  - [Log HTTP Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-HTTP-Complete)
  - [Log MM Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-MM-Complete)

## Authors

Active authors:

    Maurizio Munafo'    <maurizio.munafo@polito.it>
    Martino Trevisan    <martino.trevisan@polito.it>

Other active authors:

    Marco Mellia        <marco.mellia@polito.it>

Other authors:

    Andrea Carpani, Luca Muscariello, Dario Bonfiglio, Robert Birke,
    Vinicius Gehlen, Ignacio Bermudez, Alessandro Finamore, Dario Rossi

Telecommunication Networks Group (TNG), DET, Politecnico di Torino.

## Acknowledgment

Many people contributed to the development of Tstat. Tstat would never have seen
the light had not TCPTrace been invented.
Many thanks to Shawn Ostermann and to the Ohio University for their great program.

Many Master and PhD students took part in the development and debugging of
Tstat. Naming all of them would be impossible. We would then like to thank Luca
Muscariello for the entropy generated in the TCP anomalies identification, and
Prof. Marco Ajmone Marsan and Prof. Fabio Neri who gave us the moral and scientific
support to continue investing in Tstat.

## License

Copyright (c) 2001-2018 Politecnico di Torino. All rights reserved.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.
