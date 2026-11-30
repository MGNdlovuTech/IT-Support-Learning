# Networking Diagnostics
## Project Overview
This project documents a basic network connectivity investigation on a Windows computer using built-in Command Prompt tools.
The goal was to practise checking IP configuration, testing connectivity, resolving domain names, and tracing the route to an external destination.
## Tools Used
- `ipconfig`
- `ipconfig /all`
- `ping`
- `nslookup`
- `tracert`
## Key Findings
- The computer was connected to a local Wi-Fi network.
- The default gateway responded with no packet loss.
- An external IP address was reachable with no packet loss.
- DNS successfully resolved `google.com` to IPv4 and IPv6 addresses.
- Traceroute reached `8.8.8.8` in 9 hops.
The tests did not identify a connectivity or DNS failure during the investigation.
## Project Files
- [Diagnostic Report](Diagnostic-Report.md) — commands, results, observations, and findings.
- `screenshots/` — screenshots supporting the investigation.
## Conclusion
The investigation provided practical experience using Windows networking commands to examine IP configuration, connectivity, DNS resolution, and network routing.
The results describe the network at the time of testing. They do not guarantee that the connection will remain unchanged or rule out intermittent issues.

