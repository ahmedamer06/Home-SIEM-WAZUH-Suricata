# Home SIEM Lab: Wazuh 5.0.0 and Suricata

A home SIEM that detects network activity on a Windows 11 PC with Suricata and shows it in the Wazuh dashboard, tested with a web request and a port scan from Kali Linux.

## Architecture

```mermaid
flowchart LR
    K[Kali VM<br/>external probe] -- Nmap scan over VMnet8 --> S
    subgraph PC[Windows 11 PC]
        S[Suricata + Npcap] --> E[eve.json] --> A[Wazuh agent]
    end
    subgraph VM[Ubuntu Desktop VM]
        M[Wazuh manager] --> I[Indexer] --> D[Dashboard]
    end
    A --> M
```

| Component | Setup |
|---|---|
| Ubuntu Desktop VM | Wazuh 5.0.0 manager, indexer and dashboard |
| Windows 11 PC | Npcap, Suricata 8.0.9, ET Open rules (7.0.3 `emerging.rules.zip`), and Wazuh agent enrolled with a token |
| Kali Linux VM (NAT) | External machine probing the Windows PC |

## Repository layout

| Path | Contents |
|---|---|
| `REPORT.md` | Build, testing and troubleshooting report |
| `configs/suricata-snippet.yaml` | Settings changed in `suricata.yaml` |
| `configs/ossec-snippet.xml` | Log collection block for `ossec.conf` |
| `screenshots/` | Test evidence |

## Prerequisites

- [Wazuh manager, indexer, dashboard and agent](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Suricata](https://suricata.io/download/)
- [Npcap](https://npcap.com/)
- [Emerging Threats rules](https://rules.emergingthreats.net/)

## Quick start

1. Install the Wazuh central components on the Ubuntu VM.
2. Install the Wazuh agent on Windows and enroll it with a token from the manager. Never publish the token.
3. Install Npcap and Suricata, then add the ET rule files to the `rules` folder.
4. Merge `configs/suricata-snippet.yaml` into `suricata.yaml` and replace the placeholders.
5. Add `configs/ossec-snippet.xml` inside `<ossec_config>` in `ossec.conf`.
6. In the dashboard, go to **Ruleset management > Overview**, select the **Standard** space, open **suricata** and enable it.
7. In Administrator PowerShell:

```powershell
Restart-Service -Name wazuh
cd "C:\Program Files\Suricata"
.\suricata.exe -c suricata.yaml -i <CAPTURE_IP> -k none
```

Use the Ethernet IP to monitor internet traffic, or the VMnet8 IP to monitor the Kali scan.

## Viewing findings

In **Explore > Discover**, select `wazuh-findings-v5-*`, search `wazuh.integration.name: suricata` and add the columns `wazuh.rule.title`, `source.ip`, `destination.ip` and `wazuh.agent.name`.

## Scope

Suricata sees this PC's traffic, not most traffic between other devices on the network. Test only systems you own or have permission to test.
