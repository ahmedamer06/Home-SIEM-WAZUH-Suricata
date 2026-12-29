# Project Report: Home SIEM with Wazuh and Suricata

## Objective

Build a home SIEM that collects network detections from a personal PC, displays them centrally, and proves it works with controlled tests.

## Design

- **Wazuh manager, indexer and dashboard** run on an Ubuntu Desktop VM in VMware.
- **Suricata** runs on the Windows PC and writes to `eve.json`.
- **Wazuh agent** on the same PC, enrolled with a token, forwards `eve.json` to the manager.
- **Kali Linux** (NAT mode) probes the Windows PC as an external machine.

Wazuh's indexer and dashboard are OpenSearch-based, so no separate Elasticsearch or Kibana is needed.

## Build

1. Added Emerging Threats rule files to Suricata and listed them in `suricata.yaml`.
2. Set `HOME_NET` to the Ethernet subnet plus the PC's VMnet8 address, and `EXTERNAL_NET` to `!$HOME_NET`, so Kali counts as external.
3. Configured the agent to read `eve.json` as JSON.
4. Enabled the Suricata integration in the Wazuh dashboard.

## Testing

| Test | Command | Result |
|---|---|---|
| Suspicious web request from the PC | `curl.exe -s http://1.1.1.1/` | Finding shown in the dashboard |
| SYN scan from Kali | `sudo nmap -sS -Pn <PC_VMNET8_IP>` | ET SCAN findings shown in the dashboard |

Nmap reported all 1,000 scanned ports as filtered, consistent with Windows Firewall blocking them. Suricata still detected the incoming probes. 

## Evidence

**Agent connected**

![Active Windows agent](screenshots/01-agent-active.png)

**Web request test and matching finding**

![curl test and ET HUNTING finding](screenshots/02-curl-finding.png)

**Port scan from Kali**

![Nmap SYN scan](screenshots/03-nmap-kali.png)

**Findings raised by the scan**

![ET SCAN findings](screenshots/04-et-scan-findings.png)

## Problems solved

| Problem | Finding and fix |
|---|---|
| `*.rules` wildcard gave "Invalid argument" | Listed each rule file by name |
| `suricata.exe -T` failed | 53,685 rules loaded and 27 failed. Test mode treats this as fatal, while a normal run continues |
| `curl` test raised no alert | Disabled checksum validation with `-k none` |
| Old `manage_agents` command not found | Wazuh 5.x removed it from the manager |
| Agent showed a VMnet address | The agent reaches the manager over VMware's virtual network |
| No events reaching the dashboard | The agent was not reading `eve.json`. Checked `ossec.conf` and confirmed collection in `wazuh-logcollector.state` |
| Agent warned that log lines were lost | Its message queue (1024) filled during heavy logging; reducing logged event types is a planned fix |
| Rule fields missing in Discover | Switched from the events index to `wazuh-findings-v5-*` |

## Lessons learned

- Check each stage separately: sensor, log file, agent, manager, then dashboard.
- An event is a logged record, while a finding is a detection.
- The capture address and `HOME_NET` decide what Suricata can detect.

## Limitations

- Monitors one PC, on one capture address at a time.
- Suricata is started manually and only detects; it does not block.
- Encrypted traffic limits what Suricata can inspect.
