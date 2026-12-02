
---
title: "SOC Home Lab: Design, Architecture and Implementation"
date: 2026-12-02
draft: false
featured: true
summary: "setting up a controlled SOC lab environment."
tags: ["Suricata", "Ubuntu server", "Auditd", "Sysmon", "Wazuh", "Velociraptor", "SOC LAB"]
---

![SOC LAB image](lab.jpg)

A small SOC lab built entirely with open-source tools. One security server in AWS collects network, host and endpoint logs from a web server, a database server and an exec laptop, all connected over Tailscale. I built it to attack it with SQL injection and then investigate what the sensors caught.

## Scenario and objectives

Evilcorp is a small fintech startup just getting going. It has two servers and an exec laptop with access to both. The security analyst runs one AWS server that watches everything else. The lab copies that setup: one command centre receiving security events from several endpoints, like a real production environment.

What I wanted out of it:
* A full detection stack across Linux and Windows, with no paid tools
* A clear picture of how an event gets from raw activity to a SIEM alert
* Custom detection rules, with the noise tuned out
* Hands-on use of Velociraptor for forensics after an incident

## Architecture

*lab architecture, 4 machines on one Tailscale network*

Everything reports to the security server, which runs no workload of its own. Tailscale links the machines over encrypted WireGuard tunnels, so no inbound ports are open in AWS.

### Hosts

Each machine keeps a fixed Tailscale IP.

| Machine | Role | OS | Tailscale IP | Hosted on |
| :--- | :--- | :--- | :--- | :--- |
| `ip-172-31-3-62` | Security server: Wazuh and Velociraptor | Ubuntu 26.04 LTS | `100.67.103.69` | AWS EC2 t2.micro |
| `Evilcorp` | Web server (Apache), first target | Ubuntu 26.04 LTS | `100.70.71.44` | Local VM |
| `evilcorp-fileserver` | Database/file server, data target | Ubuntu 26.04 LTS | `100.71.24.8` | AWS EC2 t3.micro |
| `oxseeker` | Executive laptop | Windows 11 25H2 | `100.73.170.33` | Physical machine |

### Security stack

Suricata watches the network, auditd and Sysmon watch the hosts, Velociraptor pulls endpoint data on demand, and Wazuh ties it together.

| Tool | Role | Runs on | Version | Blind spot |
| :--- | :--- | :--- | :--- | :--- |
| **Wazuh** | SIEM, security dashboard and active response; agents forward logs to the manager | Manager on the security server, agents on all three endpoints | 4.14.0 | Sees only what agents read and forward |
| **Suricata** | Network IDS on the main interface and `tailscale0`; ET Open (53,485 signatures) plus custom local rules | `Evilcorp`, `evilcorp-fileserver` | 8.0.8 | Contents of encrypted sessions; host activity |
| **auditd** | Linux syscall-level host monitoring, events tagged by custom audit keys | `Evilcorp`, `evilcorp-fileserver` | n/a | Traffic content |
| **Sysmon** | Windows process, network, file and process-access events (SwiftOnSecurity config) | `oxseeker` | n/a | Traffic that never touches the host |
| **Velociraptor** | Endpoint forensics: process trees, file timelines, bash history, deleted files, network state | Server on the security server, agents on all three endpoints | 0.77.3 | Reactive, not real time |

## Detection engineering

Stock rulesets only catch known-bad signatures, so I wrote custom rules for what they miss. Rule A (`sid 9000010`) is deployed and tested on both Ubuntu servers. The rest are staged for the attack run.

### Suricata

Tailscale's NAT traversal throws hundreds of STUN alerts an hour, so I suppressed sids `2008581` and `2008582` in `threshold.conf`. Rules B to D use `$HOME_NET`, which has to include `100.64.0.0/10` because all lab traffic goes over `tailscale0`.

```suricata
# Rule A: exfil volume spike (primary alert). Fires on a TLS session to the C2 domain
# that sends more than 50 KB to the server; beacon check-ins stay below it.
alert tls any any -> any any (msg:"LAB C2 - Abnormal outbound data volume on known C2 domain"; flow:established,to_server; tls.sni; content:"attacker-domain.com"; flow.bytes_toserver:>51200; sid:9000010; rev:1;)

# Rule B: web shell access. HTTP request carrying a cmd= parameter.
alert http any any -> $HOME_NET 80 (msg:"LAB Web shell access - cmd parameter in URI"; flow:established,to_server; http.uri; content:"cmd="; sid:9000011; rev:1;)

# Rule C: internal east-west SSH. Server-to-server SSH is lateral movement in this environment.
alert tcp $HOME_NET any ->$HOME_NET 22 (msg:"LAB Internal SSH - possible lateral movement between servers"; flow:to_server,established; threshold:type both, track by_src, count 1, seconds 60; sid:9000012; rev:1;)

# Rule D: SSH brute force. More than 5 connection attempts (SYNs) from one source in 30 seconds.
alert tcp any any -> $HOME_NET 22 (msg:"LAB SSH brute force - multiple connection attempts"; flags:S; flow:to_server; threshold:type both, track by_src, count 5, seconds 30; sid:9000013; rev:1;)
