# Network IDS Investigation Report

**Date:** December 23, 2026  
**Environment:** Authorized, isolated CyberLab virtual network  
**Disposition:** Controlled test activity; expected detection results

## 1. Preparation

Suricata 8.0.8 was installed on Kali and its upstream rule content was updated. The update utility reported 69,794 total rules, 53,807 enabled, and completed its configuration test. The target VM remained on the isolated internal network, and Kali was returned to that network after the downloads.

Evidence: [Rule update](02-rule-update.png), [internal network configuration](03-isolated-network.png).

```bash
ip -br addr
ping -c 4 192.168.77.100
```

Kali's eth0 address was 192.168.77.101/24. The initial reachability check returned four replies with 0% packet loss. This check was performed before starting the custom-rule sensor.

Evidence: [Connectivity](04-network-connectivity.png).

The custom rule file was edited with nano and checked using Suricata's configuration test mode. The successful result confirmed that the configuration loaded. The IDS was then started in the foreground using eth0, the custom rules file, and a separate log directory.

Evidence: [Initial validation](05-rule-validation.png), [second validation and sensor restart](12-second-validation.png), [exact custom rules](10-custom-rules.png).

## 2. Positive detection tests

### ICMP signature 1000001

```bash
ping -c 4 192.168.77.100
sudo cat ~/suricata-lab-logs/fast.log
```

| Field | Result |
| --- | --- |
| Signature | CyberLab ICMP Echo Request |
| Protocol | ICMP |
| Source address | 192.168.77.101 |
| Destination address | 192.168.77.100 |
| ICMP type/code displayed | Echo request (8/0) |
| Priority | 3 |
| Alert count | 4 |
| First timestamp | 05:03:35.178227 |
| Last timestamp | 05:03:38.242227 |

All four requests matched the rule. The first sensor run was then stopped before adding the second rule. Its shutdown summary reported 13 captured packets, zero drops, and zero invalid checksums.

Evidence: [ICMP alert output](06-icmp-alerts.png), [first-run shutdown summary](11-sensor-shutdown.png).

### TCP SYN signature 1000002

The second signature detects repeated SYN packets between the two lab IPs. A threshold of ten matching packets within ten seconds per source reduces alerts compared with matching every SYN.

The initial scan command failed with an Nmap DNS resolver assertion in the offline lab. The intended scan was retried with DNS resolution disabled.

```bash
sudo nmap -sS -p 1-100 192.168.77.100
# Retry after the resolver error:
sudo nmap -n -sS -p 1-100 192.168.77.100
sudo tail -n 15 ~/suricata-lab-logs/fast.log
sudo grep -c "CyberLab Potential Port Scan" ~/suricata-lab-logs/fast.log
```

| Field | Result |
| --- | --- |
| Signature | CyberLab Potential Port Scan |
| Protocol | TCP |
| Source address | 192.168.77.101 |
| Source port | 47691 |
| Destination address | 192.168.77.100 |
| Destination ports in alert evidence | 14, 58, 54, 75, 99, 23, 69, 34, 66, 79 |
| Priority | 3 |
| Confirmed alert count | 10 |
| Earliest/latest displayed packet timestamps | 05:07:22.370453 to 05:07:22.373149 |

The ten alerts constitute evidence of the signature matching a burst of TCP traffic from the known lab source. The destination ports shown in alerts do not establish which ports were open, and the successful Nmap result table was not retained in the supplied screenshots.

Evidence: [Resolver error](07-nmap-dns-error.png), [scan alerts](08-port-scan-alerts.png), [alert count](09-http-baseline.png).

## 3. Negative detection test

While Suricata was still running, the scan-alert count was measured before and after a legitimate HTTP HEAD request.

```bash
sudo grep -c "CyberLab Potential Port Scan" ~/suricata-lab-logs/fast.log
curl -I http://192.168.77.100/
sudo grep -c "CyberLab Potential Port Scan" ~/suricata-lab-logs/fast.log
```

| Measurement | Result |
| --- | --- |
| Prior scan-alert count | 10 |
| HTTP status | 200 OK |
| HTTP server response header | Apache/2.2.8 (Ubuntu) DAV/2 |
| Subsequent scan-alert count | 10 |
| Newly generated scan alerts | 0 |

The HTTP response established that real service traffic was exchanged. The rule did not alert on this one normal request, contrasting with the earlier controlled SYN scan.

Evidence: [HTTP negative test](09-http-baseline.png).

## 4. Triage and recommendations

In a production investigation, repeated SYN traffic would warrant identifying the source device, confirming whether a scheduled scan or legitimate service generated the traffic, and correlating the alerts with network flows and endpoint logs before escalating. The observed activity here was authorized, originated from the test host, and occurred at the expected point in the exercise.

Potential improvements:

- Test normal concurrent connections and repeat tests at multiple traffic rates to evaluate false positives.
- Refine detection by considering destination-port uniqueness and tune alert frequency to avoid repetitive notifications.
- Add an explicit rule classification and document appropriate severity.
- Expand monitoring to a dedicated sensor with suitable network visibility, and correlate structured EVE JSON output with a SIEM.

These are proposed improvements, not completed tests.

## 5. Evidence and reproducibility

The included PNGs are cropped captures of the actual lab screens. The rule file and CSV are manually transcribed from that evidence, not exported originals. Alert timestamps in the CSV use the Kali terminal's displayed time without an assumed timezone conversion. The log documents priority 3 and a null classification for each alert. The tests ran in alert-only mode on Kali's interface using the custom file with `-S`; neither the complete updated ruleset nor inline blocking was evaluated.

### Technical references

- [Suricata documentation: command-line options](https://docs.suricata.io/en/suricata-8.0.6/command-line-options.html)
- [Suricata documentation: thresholding keywords](https://docs.suricata.io/en/suricata-8.0.0/rules/thresholding.html)
