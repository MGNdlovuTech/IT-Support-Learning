# Windows Performance Diagnostics
## Project Overview
This project documents a basic performance investigation on a Windows 11 computer using built-in Windows tools.
The aim was to collect performance readings, check for possible bottlenecks, review reliability events, and record findings before making any system changes.
## Objectives
- Inspect CPU, memory, and disk performance.
- Identify whether any resource appeared to be under sustained pressure.
- Use Windows Reliability Monitor to review recorded system events.
- Practice evidence-based troubleshooting and technical reporting.
## Tools Used
- Windows Task Manager
- Windows Reliability Monitor
- Windows Event Viewer
## System Observations
The following readings were recorded during the investigation:
| Component | Observation |
|---|---|
| CPU usage | 6% |
| Memory usage | 66% |
| Highest memory-using application observed | Firefox |
| Memory in use | 5.2 GB |
| Memory available | 2.5 GB |
| Committed memory | 8.5 GB / 10.5 GB |
| Cached memory | 2.3 GB |
| CPU speed observed | 1.38–1.65 GHz |
| Disk type | NVMe SSD |
| Disk capacity | 119 GB |
| Disk active time observed | 0–16% |
| Disk response time observed | 0–143 ms |
| Disk read speed observed | 0–10 KB/s |
| Disk write speed observed | 0–456 KB/s |
These readings are snapshots from the time of observation. They may change depending on running applications and system workload.
## Reliability Monitor Findings
Reliability Monitor displayed a stability index of 4 and recorded the following events:
- A failed Windows Update.
- VMware NAT Service terminated unexpectedly once. Windows recorded Event ID 7031 and attempted to restart the service after one second.
- Two unexpected-shutdown records.
- Microsoft OneDrive stopped working.
One unexpected shutdown may be related to a previously experienced system freeze during a GParted situation. This has not been confirmed for both records.
These events were recorded as secondary observations. Their causes were not fully investigated because the project focuses on performance diagnostics.
## Preliminary Findings
- CPU usage was low during the observed snapshot.
- Memory usage was worth monitoring, but the available memory reading did not by itself confirm a memory bottleneck.
- Disk active time was relatively low during observation. A response-time peak was recorded, but sustained disk overload was not established.
- The available evidence did not confirm a specific performance bottleneck.
## Troubleshooting Approach
The investigation followed an observation-first approach:
1. Review Task Manager performance readings.
2. Inspect CPU, memory, and disk details.
3. Review Reliability Monitor for recorded events.
4. Record observations without making unnecessary system changes.
5. Avoid identifying a root cause without sufficient evidence.
## Evidence
Screenshots will be added to the `screenshots` folder as they become available.
Planned evidence:
- Task Manager — Processes
- Task Manager — Memory
- Task Manager — CPU
- Task Manager — Disk
- Reliability Monitor
## Conclusion
This project provided practical experience using built-in Windows tools to collect performance information and review reliability events.
The observations did not establish a confirmed performance bottleneck. Further testing under a repeatable workload would be needed before making a root-cause diagnosis.
The project demonstrates basic Windows performance monitoring, reliability-event review, and evidence-based troubleshooting.

