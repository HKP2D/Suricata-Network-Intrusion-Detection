# Suricata Network Intrusion Detection

A hands-on network intrusion detection lab using Suricata, custom signatures, controlled Nmap reconnaissance, and alert analysis inside an isolated VirtualBox environment.

## Objective

Deploy a network IDS, develop and validate custom detection rules, generate controlled traffic, investigate the resulting alerts, and test whether a normal web request triggers the scan signature.

## Lab environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| Network | CyberLab (internal network, 192.168.77.0/24) |
| Monitoring and test host | Kali Linux 2026.4, 192.168.77.101 |
| Target | Metasploitable 2, 192.168.77.100 |
| Sensor interface | eth0 on Kali |
| IDS | Suricata 8.0.8 RELEASE |
| Alert output | fast.log |
| Test date | December 23, 2026 |

```mermaid
flowchart LR
  subgraph Lab["Isolated CyberLab"]
    subgraph Kali["Kali Linux - 192.168.77.101"]
      Traffic["ping / Nmap / curl"]
      NIC["eth0"]
      IDS["Suricata IDS"]
      Logs["fast.log"]
      Traffic --> NIC
      NIC --> IDS --> Logs
    end
    Target["Metasploitable 2 - 192.168.77.100"]
    NIC <-->|Lab traffic| Target
  end
```

## Deployment

Suricata was installed on Kali. Internet access was temporarily enabled on Kali to download packages and update detection content. Kali was then returned to the isolated CyberLab network before traffic testing; the vulnerable target remained isolated.

```bash
sudo apt update
sudo apt install suricata -y
suricata -V
sudo suricata-update
```

The update completed with 69,794 total rules and 53,807 enabled. The subsequent experiments used only the two custom signatures, not the entire updated ruleset.

![Suricata installation and version](01-suricata-install.png)

## Custom detection rules

The rules are available in [cyberlab.rules](cyberlab.rules), transcribed from the actual terminal output.

| Signature ID | Detection | Logic |
| --- | --- | --- |
| 1000001 | CyberLab ICMP Echo Request | Matches ICMP echo requests (type 8) sent from Kali to the target |
| 1000002 | CyberLab Potential Port Scan | Matches TCP SYN packets from Kali to the target and alerts each time ten matching packets occur within a ten-second tracking window per source |

![Custom signatures displayed in Kali](10-custom-rules.png)

Both rules were successfully validated before testing:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -S ~/cyberlab.rules
mkdir -p ~/suricata-lab-logs
sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -S ~/cyberlab.rules -l ~/suricata-lab-logs
```

Suricata ran in one terminal while traffic and log review were performed in another. The `-S` option loads the specified custom rules exclusively.

## Detection results

| Test | Observed result | Assessment |
| --- | --- | --- |
| ICMP echo requests | 4 matching alerts from 4 ping requests | Pass |
| Controlled TCP SYN scan | 10 potential scan alerts | Pass |
| Normal HTTP HEAD request | HTTP 200 OK; scan alert count remained 10 | Pass |

### ICMP traffic detection

Four requests were issued from Kali to the lab target. Each produced a matching ICMP signature alert.

![ICMP alerts in fast.log](06-icmp-alerts.png)

### Potential port scan detection

A controlled SYN scan targeted ports 1–100 on the authorized lab VM. Suricata recorded ten matching threshold alerts from the Kali source IP. The initial Nmap attempt encountered a DNS resolver assertion failure, which was addressed by disabling DNS resolution for the IP-based test.

![Custom port scan alerts](08-port-scan-alerts.png)

### Normal traffic test

A single HTTP HEAD request to the target returned HTTP 200 OK. Comparing the port scan alert count before and after the request showed no additional scan alerts.

![HTTP request and unchanged alert count](09-http-baseline.png)

## Investigation and findings

- Source: 192.168.77.101 (Kali Linux)
- Destination: 192.168.77.100 (Metasploitable 2)
- Evidence: timestamp, protocol, signature ID, source/destination addresses, and TCP ports in the alert log.
- Both signatures generated priority 3 alerts with no assigned classification.
- The scan alerts occurred within a tightly grouped time interval, consistent with the controlled reconnaissance test.
- No additional scan alerts were observed during the single normal HTTP test.

See the [investigation report](investigation-report.md) for the procedure, evidence, and tuning considerations, and [alert-summary.csv](alert-summary.csv) for the alert records transcribed from the screenshots.

## Scope and limitations

The tests monitored traffic visible to Kali's own interface, not an independent sensor covering the entire virtual network. The rules count matching packets rather than distinct destination ports, so legitimate connection bursts can also trigger alerts. A single clean HTTP test does not establish a general false-positive rate. This lab demonstrated detection and investigation, not blocking, exploitation, or a confirmed compromise.

## Skills demonstrated

Linux administration | Virtual networking | Network IDS deployment | Custom rule validation | TCP/IP traffic analysis | Alert triage | Basic detection testing | Technical documentation

