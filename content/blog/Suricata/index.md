
---
title: "Building SOC Home Lab: Setting Up Suricata as a Network IDS"
date: 2026-12-03
draft: false
featured: true
summary: "setting up a Network IDS."
tags: ["Suricata", "Ubuntu server", "Wazuh", "SOC LAB"]
---


When I decided to build a proper SOC home lab, one of the questions I had to answer was: how do I actually see what's happening on the network? Logs from individual machines tell you what happened on that machine. But network traffic? That's a different story. That's where Suricata comes in.

This post covers how I set up Suricata as the network-based IDS for a multi-endpoint lab environment, what went wrong during setup, the custom rules I wrote for my attack scenario, and what Suricata actually brings to a blue team setup beyond just "it alerts on bad stuff."

---

## What is Suricata and Why Does It Matter

Suricata is an open-source network IDS/IPS. It sits on a machine, watches the packets going in and out of a network interface, and matches them against a ruleset. When something looks suspicious, it fires an alert.

But that's the textbook definition. What actually makes Suricata valuable in a lab like this is two things:

**It understands protocols.** Suricata doesn't just see raw packets — it reassembles TCP streams, parses HTTP requests, reads TLS handshake metadata, inspects DNS queries. When I write a rule that says "fire when this URI contains cmd=", Suricata actually reads the HTTP URI, not just the bytes. That's application-layer visibility, and it's what separates it from basic packet capture.

**It logs everything to `eve.json`.** Even when no rule fires, Suricata writes structured JSON records for every flow, every DNS query, every TLS session, every HTTP request. When you're investigating an incident, that context is gold. You're not just reading alerts — you're reading the full network story.

![suricata image](images.jpg)

---

## The Setup

I'm running Suricata on two Ubuntu endpoints in the lab: Evilcorp (a web server) and a file/database server. Both are running Ubuntu 26.04 LTS.

Installation is straightforward using the official OISF PPA:

```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt update && sudo apt install suricata -y
sudo suricata-update
```

That last command pulls the Emerging Threats Open ruleset — 53,485 signatures covering known malicious behaviour across HTTP, TLS, DNS, SSH, and more. It's a solid baseline and it's free.

After installation, I configured the output to write to `eve.json` with the following event types enabled:

```yaml
outputs:
  - eve-log:
      enabled: yes
      filename: /var/log/suricata/eve.json
      types:
        - alert
        - http
        - dns
        - tls
        - flow
```

---

## The Problem I Hit — Interface Configuration

Here's a problem you should probably aviod

Suricata was installed and running. `fast.log` was empty. No alerts, no errors, nothing. I ran `curl` commands, generated traffic, still nothing.

The problem: Suricata was configured to watch `tailscale0` — the Tailscale VPN interface — only. My outbound traffic was going through `ens33`, the main network card. Suricata was watching the wrong door.

The fix was to watch both:

```yaml
af-packet:
  - interface: ens33
  - interface: tailscale0
```

The lesson: before you configure a sensor, run this:

```bash
ip route get 8.8.8.8 | awk '{print $5; exit}'
```

That tells you exactly which interface your traffic uses. Put that interface in the config. Test it. Only then move on.

After every config change, I validated with:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Never restart Suricata without running that check first. YAML is unforgiving — one missing header line (`%YAML 1.1` and `---` at the top of the file) will silently crash the service with a cryptic error.

---

## Connecting Suricata to Wazuh

Suricata writes to `eve.json`. Wazuh reads it. The integration is one block in the Wazuh agent's `ossec.conf`:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

The `log_format: json` line is not optional. Without it, Wazuh treats `eve.json` like a plain syslog file. The JSON decoder won't runs, because nothing called on it and nothing would appears in the dashboard. I had Suricata alerting correctly for a while before I noticed the dashboard was empty, i traced it back to this missing line.

Wazuh ships a built-in Suricata decoder and ruleset (parent rule 86601). Once the localfile block is correct, alerts flow from Suricata → `eve.json` → Wazuh agent → manager → dashboard without any additional configuration. You can verify the pipeline is working with:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Paste in a sample Suricata alert JSON and confirm rule 86601 fires.

---

## The Noise Problem

Out of the box, Suricata generated hundreds of alerts per hour that had nothing to do with attacks. This was because of Tailscale, which uses STUN (Session Traversal Utilities for NAT) to establish its peer-to-peer connections, and the ET Open ruleset has signatures for STUN traffic that fire constantly.

These alerts are not wrong; STUN is flagged because it's used in some attack tooling — but in an environment where Tailscale is intentional infrastructure, they're pure noise and noise buries real alerts.

The fix: suppression in `/etc/suricata/threshold.conf`:

```
suppress gen_id 1, sig_id 2008581  # ET INFO STUN Binding Response
suppress gen_id 1, sig_id 2008582  # ET INFO STUN Binding Request
```

Suppress at source, not in the SIEM. If you filter noise in the SIEM, you're still generating and storing it. Suppress it in Suricata and it never gets written to `eve.json` at all.

---

## Custom Rules

The Emerging Threats ruleset catches known-bad things. My lab scenario has a specific attack chain, so I wrote four custom rules in `/var/lib/suricata/rules/local.rules` to cover it.

**Rule A — Exfil volume spike:**

```
alert tls any any -> any any (
  msg:"LAB C2 - Abnormal outbound data volume";
  flow:established,to_server;
  tls.sni; content:"attacker-domain.com";
  flow.bytes_toserver:>51200;
  sid:9000010; rev:1;)
```

This is the most important rule in the whole setup. The attacker uses a TLS beacon to phone home. Normal check-ins are small — a few hundred bytes. When exfil starts, the same session suddenly pushes tens of kilobytes. The rule fires on that volume change, not on the domain or the payload. Encrypted traffic can't hide the size of what it's sending.

**Rule B — Web shell interaction:**

```
alert http any any -> $HOME_NET 80 (
  msg:"LAB Web shell access - cmd parameter in URI";
  flow:established,to_server;
  http.uri; content:"cmd=";
  sid:9000011; rev:1;)
```

A PHP web shell takes commands through the URL — `?cmd=whoami`, `?cmd=id`. That `cmd=` pattern in an HTTP URI is not normal web traffic. This rule catches the attacker talking to the shell they planted.

**Rule C — Internal SSH (lateral movement):**

```
alert tcp $HOME_NET any -> $HOME_NET 22 (
  msg:"LAB Internal SSH - possible lateral movement";
  flow:to_server,established;
  threshold:type both, track by_src, count 1, seconds 60;
  sid:9000012; rev:1;)
```

Legitimate SSH into a production server comes from outside the internal network. SSH from one internal server to another is a lateral movement indicator. This rule flags it.

**Rule D — SSH brute force:**

```
alert tcp any any -> $HOME_NET 22 (
  msg:"LAB SSH brute force - multiple connection attempts";
  flow:to_server;
  threshold:type both, track by_src, count 5, seconds 30;
  sid:9000013; rev:1;)
```

Five SSH connections from the same source in thirty seconds is a brute force attempt. The threshold keyword handles the counting inside Suricata — no external logic needed.

---

## What Suricata Cannot See

This matters as much as what it can see.

Suricata watches packets. It cannot see:
- Files being written to disk
- Processes executing
- Cron jobs being created
- Credentials being read from memory

Anything that happens entirely on the host and never touches the network is outside Suricata's reach. That's what auditd handles on Linux and Sysmon handles on Windows. The two layers are complementary — you need both.

Encrypted payloads are also opaque. Suricata can read the TLS handshake: the SNI (what domain the client thinks it's connecting to), the certificate, the JA3 fingerprint. But it cannot see the decrypted data. Rule A works around this by watching session volume rather than content. That's a behavioural detection, not a signature — and it's the approach you have to take in a world where most C2 traffic is encrypted.

---

## Wrapping Up

Suricata is not a plug-and-play tool. Getting it right required understanding which interface traffic actually flows through, validating configs before restarting, tracing the pipeline from `eve.json` to the Wazuh dashboard, and tuning out noise that would obscure real alerts.

What it gives you in return is proper network visibility — protocol-aware, multi-interface, structured output that holds up under investigation. The custom rules cover the network-visible parts of the attack scenario. auditd and Sysmon cover the rest.

Next post: auditd on Linux — syscall-level visibility and why it catches what Suricata misses.

---

*0xseeker*
