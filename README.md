# `rattle-syslog`

**RFC 5424** Structured Syslog, **RFC 3164** BSD Syslog, **RFC 6587** TCP/TLS octet-counting transport framer, and SIEM **Common Event Format (`CEF:0`)** codec written in 100% pure Rattle.

## Features

- **RFC 5424 & RFC 3164 Codecs**: Priority (`Facility * 8 + Severity`), `NILVALUE` (`-`) fields, structured-data elements (`[sd_id k="v"]`) with RFC 5424 §6.3.3 `\"`, `\\`, `\]` escaping and unescaping, plus legacy BSD `<PRI>Mmm dd hh:mm:ss host tag[pid]: msg` formatting and parsing.
- **RFC 6587 Octet-Counting Stream Framer**: Lossless multi-message TCP/TLS `MSG-LEN SP SYSLOG-MSG` encoder and stream decoder supporting embedded newlines.
- **SIEM `CEF:0` Event Builder & Parser**: `CEF:0|Vendor|Product|Version|EventClassId|Name|Severity|Extension` serialization and parsing with header pipe (`\|`) and extension (`\=`, `\n`, `\r`) escaping.

## License

Apache-2.0
