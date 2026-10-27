To cope with privacy concerns and legal requirements, Tstat has a few options to limit the
user information exposed in the log files.

## IP addresses

Tstat offers two ways to hide the IP addresses of the users.

### XOR-based obfuscation (`-A`)

`-A mask` applies a XOR with the 32-bit `mask` (decimal, octal or hexadecimal) to the
**internal IPv4** addresses, as defined by `-N` or `-M`. If no internal network is defined,
all the addresses are internal and they are all obfuscated, making it hard to identify
well-known services in the logs. IPv6 addresses are not obfuscated.

The obfuscation is applied as soon as the IP header is parsed, so the saved packet level
traces contain the obfuscated addresses as well. Obfuscated addresses are not marked in the
logs.

### Crypto-PAn anonymization (`-Y`)

`-Y file` anonymizes the addresses of the listed networks (IPv4 and IPv6, in the same format
as `-N`) with [Crypto-PAn](https://en.wikipedia.org/wiki/Crypto-PAn), a prefix-preserving
anonymization algorithm. `-W file` lists networks to exclude: addresses matching both lists
are written in clear.

The anonymization is used only when writing the addresses in the logs, where the columns
`c_iscrypto` and `s_iscrypto` mark the anonymized ones. Tstat still uses the original
addresses internally, so the packet level traces contain the **original, non anonymized**
addresses. Since Crypto-PAn is CPU intensive, the anonymized addresses are kept in a cache
whose size is set by the `max_crypto_cache_size` global constant.

IPv6 addresses are anonymized as four IPv4 addresses, after masking each 32-bit word to hide
trivial patterns (see the `crypto_ipv6_mask_*` [global constants](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Global-Constants)): this
keeps the prefix-preserving property. TCP and UDP ports are never anonymized.

`-A` and `-Y` can be used together, to obfuscate the internal addresses and anonymize
another, possibly overlapping, set of addresses.

### The anonymization key

The Crypto-PAn key can be given:

- on the command line, with `--keyvalue key`;
- in a file containing the key in plain text, with `--keyfile file`;
- in a file containing the key in Base64, with `--keybase64 file`, suitable for binary keys.

The key is 32 bytes long: longer keys are truncated, shorter keys are padded with zeros.
Without any of these options, Tstat reads a random key from `/dev/random`, so the key
changes every time Tstat starts (and, if the system lacks entropy, Tstat might take some time
to start).

The key of each session is saved, in Base64, in the file `CPanKey_<date>` in the output
directory given with `-s`, so it can be reused later with `--keybase64`.

## Hostnames and URLs

The logs contain information about the contacted servers: the TLS SNI and certificate names
and the HTTP Host of `log_tcp_complete` (Layer 7 set), the QUIC SNI and the DNS names of
`log_udp_complete`, and the requests of `log_http_complete` and `log_dns_complete`.

When `-Y` is used, `--enc` encrypts the hostnames of `log_tcp_complete` and
`log_udp_complete` before writing them, and encodes them in Base64. For simplicity, this uses
the Rijndael ECB cipher of Crypto-PAn with the first 16 bytes of the key: the protection is
weak from a cryptographic point of view, so stronger solutions might be needed in more
sensitive scenarios.

`--enc` does not apply to `log_http_complete` and `log_dns_complete`, which always contain
the hostnames in clear (their IP addresses are anonymized by `-Y` as in the other logs): do
not enable these logs when the hostnames must be hidden.

The URLs and the cookies of `log_http_complete` are controlled by the `httplog_full_url`
parameter of the [runtime configuration](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Runtime-Configuration) (see
[Log HTTP Complete](/Tstat-TCP-STatistic-and-Analysis-Tool/tstat/wiki/Log-HTTP-Complete)). The strict privacy mode `-0` forces it to `0`, so
that only the base URLs are logged.
