
---
title: "Velociraptor — Endpoint Forensics in a SOC Home Lab"
date: 2026-12-04
draft: false
featured: true
summary: "setting up for Endpoint forensics."
tags: ["Velociraptor", "Ubuntu server", "Endpoint detection", "SOC LAB"]
---

![velociraptor image](v-image.jpg)


There's a gap most SOC setups ignore. Alerts fire, the SIEM lights up, and then what? You SSH into the machine and start poking around, hoping you remember which files to check and which commands leave the least footprint. That works until it doesn't, you are drown in multiple files in across endpoints or you don't even know where to start checking from or the attacker already deleted the obvious stuff.

Velociraptor comes in here. It is an open-source endpoint visibility and forensics platform. An agent runs on each endpoint, a server talks to all of them, and from that server you can query any machine in real time — pull running processes, grab bash history, examine deleted artifacts, run YARA scans, check persistence without touching port 22.

It was built by the team at Velocidex and sees real-world IR use. When a DFIR team needs to triage twenty endpoints at once after a breach, something like Velociraptor is what they reach for. That is worth knowing before you decide whether the setup time is worth it.

---

## How it actually works

The core idea in Velociraptor is VQL; Velociraptor Query Language. Everything is a query. Want running processes on all endpoints? Query. Files modified in the last hour on a specific machine? Query. Contents of `/var/www/html` downloaded to the server? Query. These queries are packaged into artifacts, reusable collection templates and the library covers most of what comes up in a standard investigation. You can also write your own.

The gap between Velociraptor and a SIEM like Wazuh is worth being direct about. Wazuh shows you what agents chose to log. That means what someone decided in advance was worth watching. Velociraptor shows you what is actually on the machine right now things nobody anticipated, things the logging config missed, things the attacker tried to clean up. In forensics that distinction matters more than most people realise until they hit it in a real investigation.

Multi-endpoint investigation is where the tool makes the most sense. Three endpoints is manageable manually. Thirty is not. Running the same collection across all of them simultaneously and seeing which ones match takes about the same amount of time as running it on one.

---

## The setup

Velociraptor 0.77.4. Single binary — download it, make it executable, that's the dependency list.

First step is generating the server config:

```bash
./velociraptor config generate -i
```

The interactive wizard asks for the server's public address (use the Tailscale IP so agents can reach it over the private network), frontend port (8000), and GUI port (8889). It generates `server.config.yaml` with TLS certificates embedded.

Here is what the wizard does not tell you: it generates `server.config.yaml` but it does not automatically create `client.config.yaml`. That file is what every agent needs to authenticate against the server. You pull it out manually:

```bash
./velociraptor --config server.config.yaml config client > client.config.yaml
```

I lost time on this. The config was not where I expected it, nothing in the setup flow indicated I needed to do this step separately, and the first attempt to deploy agents failed because the file simply did not exist. Worth knowing before you start.

Package and install the server:

```bash
mkdir -p ~/velociraptor-pkg
sudo ./velociraptor --config server.config.yaml debian server \
  --output ~/velociraptor-pkg
sudo dpkg -i ~/velociraptor-pkg/velociraptor-server-*.deb
sudo systemctl enable --now velociraptor_server
```

After installation the server config lives at `/etc/velociraptor/server.config.yaml`. The GUI defaults to `bind_address: 127.0.0.1` — only reachable from localhost, which is useless if you're accessing it over Tailscale from your laptop. Change it:

```bash
sudo nano /etc/velociraptor/server.config.yaml
```

```yaml
GUI:
  bind_address: 0.0.0.0
  bind_port: 8889
```

Restart, then open `https://<server-tailscale-ip>:8889` in your browser. Accept the self-signed cert warning.

---

## Deploying agents

Same binary, different packaging. Copy the binary and the client config to each endpoint. For Ubuntu agents over Tailscale using a PEM key:

```bash
scp -i ~/wazuh-sev.pem ~/velociraptor ubuntu@100.71.24.8:/home/ubuntu/velociraptor
scp -i ~/wazuh-sev.pem ~/client.config.yaml ubuntu@100.71.24.8:/home/ubuntu/client.config.yaml
```

The `-i` flag matters here. Without it SCP tries password auth, the server rejects it, and you get a cryptic permission denied that looks like a networking problem.

On each Ubuntu endpoint:

```bash
chmod +x velociraptor
mkdir -p ~/velociraptor-client-pkg
sudo ./velociraptor --config client.config.yaml debian client \
  --output ~/velociraptor-client-pkg
sudo dpkg -i ~/velociraptor-client-pkg/velociraptor_client_*.deb
sudo systemctl enable --now velociraptor_client
```

For Windows the same client config is used but packaged as an MSI. Runs as a Windows service. Shows up in the GUI within thirty seconds of the service starting.

---

## Where it fits in the investigation

Velociraptor's role in this lab is post-alert forensics. When Wazuh fires, the first stop is the Wazuh dashboard — what rule fired, what source IP, what time. Then the second stop is Velociraptor, where you go to see what the endpoint actually looks like.

Say Wazuh flags an unusual file write in `/var/www/html`. Open Velociraptor, select the endpoint, run `Linux.Sys.BashHistory` — every command the user ran, including the attacker if they used the same session. Run `Linux.Forensics.Timeline` against that directory — every file, with creation and modification timestamps, not just the one from the alert. Run `Linux.Sys.Pslist` — full process list with parent-child relationships, which will show a suspicious child process if a web shell is being actively used.

None of this requires SSH. None of it requires that someone thought ahead to log these things. The collection happens on demand, based on what the investigation actually needs.

---

## Why not just SSH

SSH works. It just has real limitations once you think about them.

You are limited to one machine at a time. If the attacker moved laterally, you check each machine sequentially. Velociraptor runs the same collection across all endpoints at once.

Manual investigation is inconsistent. What one analyst checks over SSH is not what another checks. Velociraptor artifacts are standardised queries — same input, same output, every time, regardless of who runs them.

Every SSH command can modify the endpoint. `ls -la` updates access timestamps. In forensics those timestamps are evidence. Velociraptor's agent reads the filesystem without that footprint.

The collection is logged. Every artifact run goes into the Velociraptor server — what was collected, when, by whom. That is chain of custody, and it matters if the investigation ever goes anywhere official.

---

## What it cannot do

Velociraptor is agent-based. No agent running means no remote collection. If the attacker killed the agent, or the machine is offline, or you never deployed the agent before the incident, there is nothing to collect remotely. This is the main reason to deploy agents before you need them, not after.

It is also not a real-time alerting tool. Velociraptor does not replace Wazuh for live detection. Its value is after an alert has fired, not catching the alert in the first place. The two tools solve different problems and both need to be there.

---

## Wrapping up

The setup took longer than expected, mostly because of the client config not being where I assumed it would be, and the GUI binding issue that made the server look broken when it was actually just unreachable. Both are one-line fixes once you know what you're looking at.

What it gives you in return is the ability to actually look at an endpoint after something happens, without depending on what was pre-configured to log. For a forensics-focused setup, that is the capability that makes everything else worth building.

Next post: auditd — syscall-level host monitoring on Linux, and what it catches that Suricata misses entirely.

---

*0xseeker | The Investigator's Journal*
