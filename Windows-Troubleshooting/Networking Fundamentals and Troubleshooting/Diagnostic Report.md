# Networking Diagnostics — Diagnostic Report
## 1. Project Overview
This report documents a basic network connectivity investigation performed on a Windows computer using built-in Command Prompt tools.
The investigation covered IP configuration, local gateway connectivity, external IP connectivity, DNS resolution, and route tracing.
## 2. Environment and Tools
**Operating system:** Windows  
**Connection tested:** Wi-Fi  
**Tools used:**
- `ipconfig`
- `ipconfig /all`
- `ping`
- `nslookup`
- `tracert`
The tests were performed on November 30, 2026.
## 3. IP Configuration
### Command
```cmd
ipconfig /all
```
### Relevant Wi-Fi configuration
| Setting | Observed value |
|---|---|
| IPv4 address | `192.168.0.160` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.0.1` |
| DHCP enabled | Yes |
| DHCP server | `192.168.0.1` |
| DNS server | `192.168.0.1` |
The active Wi-Fi adapter received its network configuration through DHCP. The default gateway and DNS server were both set to the local router.
The subnet mask corresponds to the `192.168.0.0/24` local IPv4 network.
The computer also had VMware virtual network adapters. These were separate from the active Wi-Fi connection and were not the focus of the connectivity tests.
## 4. Gateway Connectivity Test
### Command
```cmd
ping 192.168.0.1 -n 4
```
### Results
| Measurement | Result |
|---|---:|
| Packets sent | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum response time | 10 ms |
| Maximum response time | 21 ms |
| Average response time | 14 ms |
### Finding
The default gateway responded to all four ping requests. This confirmed communication with the local router at the time of testing.
This test alone did not confirm access to the internet or successful DNS resolution.
## 5. External IP Connectivity Test
### Command
```cmd
ping 8.8.8.8 -n 4
```
### Results
| Measurement | Result |
|---|---:|
| Packets sent | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum response time | 76 ms |
| Maximum response time | 105 ms |
| Average response time | 90 ms |
### Finding
The computer received replies from the external IP address `8.8.8.8` with no packet loss.
This confirmed that the destination was reachable by IP address during the test. Because the command used an IP address directly, it did not test DNS resolution.
## 6. DNS Resolution Test
### Command
```cmd
nslookup google.com
```
### Results
The DNS server shown was `192.168.0.1`. The output identified the server as `UnKnown`, but returned addresses for `google.com`:
- IPv6: `2c0f:fb50:4002:805::200e`
- IPv4: `142.251.47.206`
### Finding
DNS resolution was successful because the query returned IPv4 and IPv6 addresses for `google.com`.
The `UnKnown` server label did not indicate that the query had failed. The response was marked non-authoritative, meaning it was returned by a DNS resolver rather than directly from the domain's authoritative DNS server.
## 7. Traceroute Test
### Command
```cmd
tracert 8.8.8.8
```
### Results
The trace completed successfully and reached `8.8.8.8` in 9 hops.
| Hop | Address or label |
|---:|---|
| 1 | `192.168.0.1` |
| 2 | `10.137.121.253` |
| 3 | `10.137.117.167` |
| 4 | `196.22.65.3` |
| 5 | `66.8.52.103` |
| 6 | `142.250.175.36` |
| 7 | `192.178.99.147` |
| 8 | `192.178.73.127` |
| 9 | `8.8.8.8` (`dns.google`) |
### Finding
The trace reached the destination. The first hop was the local router, followed by intermediate network devices and the destination.
Response times varied between hops. This variation alone does not confirm a network fault, because routers may handle traceroute probes differently from ordinary forwarded traffic.
## 8. Final IP Configuration Review
### Command
```cmd
ipconfig
```
The final review showed the Wi-Fi adapter using:
- IPv4 address: `192.168.0.160`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.0.1`
These values were consistent with the earlier IP configuration results.
## 9. Summary of Findings
| Test | Result |
|---|---|
| IP configuration review | Configuration collected |
| Gateway ping | Successful; 0% packet loss |
| External IP ping | Successful; 0% packet loss |
| DNS resolution | Successful |
| Traceroute | Destination reached in 9 hops |
| Final configuration review | Consistent with earlier results |
## 10. Conclusion
The investigation confirmed that the computer had a configured Wi-Fi connection, could communicate with its default gateway, could reach an external IP address, successfully resolved a domain name, and completed a traceroute to the destination.
No connectivity or DNS failure was identified during these tests.
The findings apply to the time of testing. Additional testing would be needed to investigate intermittent or workload-specific network problems.
## 11. Evidence
Screenshots of the command outputs are stored in the `screenshots/` folder.
Screenshots should show the relevant command and result clearly. Personal or identifying information, such as physical addresses, should be excluded or obscured before publication.

