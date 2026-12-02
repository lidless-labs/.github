# Lidless Labs

Lidless Labs develops tools for security operations, threat intelligence, network monitoring, and homelab administration.

## Flagship

- [SOC Stack](https://github.com/lidless-labs/soc-stack): Installs a security operations lab on Proxmox VE with Wazuh, TheHive, Cortex, MISP, Zeek, Suricata, dashboards, and MCP servers.

## Security / SOC

- [wazuh-mcp](https://github.com/lidless-labs/wazuh-mcp): MCP server for querying Wazuh agents, alerts, rules, and vulnerability findings.
- [misp-mcp](https://github.com/lidless-labs/misp-mcp): MCP server for searching MISP events and indicators, checking correlations and warninglists, and exporting indicators.
- [suricata-mcp](https://github.com/lidless-labs/suricata-mcp): MCP server for tracing Suricata alerts through EVE JSON records and related Zeek logs.
- [thehive-mcp](https://github.com/lidless-labs/thehive-mcp): MCP server for inspecting TheHive cases, alerts, tasks, observables, and Cortex results.
- [cortex-mcp](https://github.com/lidless-labs/cortex-mcp): MCP server for submitting observables to Cortex analyzers, retrieving results, and running responders.
- [mitre-mcp](https://github.com/lidless-labs/mitre-mcp): MCP server for querying MITRE ATT&CK, mapping alerts to techniques, and checking detection coverage.
- [zeek-mcp](https://github.com/lidless-labs/zeek-mcp): MCP server for querying Zeek logs and correlating Suricata alerts with Zeek activity.
- [hotwash](https://github.com/lidless-labs/hotwash): Runs incident response playbooks from Markdown and Mermaid, records decisions and evidence, and exports run reports.

## Threat Intelligence & OSINT

- [cyberbrief](https://github.com/lidless-labs/cyberbrief): Generates threat intelligence reports from topics or supplied sources, with confidence ratings, citations, and MITRE ATT&CK mappings.
- [intel-workbench](https://github.com/lidless-labs/intel-workbench): Browser app for weighing evidence against competing hypotheses, recording bias reviews, and extracting indicators.
- [maltego-mcp](https://github.com/lidless-labs/maltego-mcp): MCP server for building Maltego graphs and enriching indicators with RDAP, DNS, and certificate transparency lookups.
- [vervet](https://github.com/lidless-labs/vervet): Threat hunting workbench that scores hosts from Zeek and Suricata logs and saves findings to cases.

## Automation

- [n8nctrl](https://github.com/lidless-labs/n8nctrl): CLI and MCP adapter for inspecting and validating n8n workflows and reviewing executions.

## Network

- [librenmsctrl](https://github.com/lidless-labs/librenmsctrl): CLI and MCP adapter for inspecting LibreNMS devices, ports, alerts, and logs.
- [watchtower](https://github.com/lidless-labs/watchtower): Dashboard for LibreNMS device health, interface traffic, topology, and alerts, with optional Proxmox monitoring.
- [cutsheet](https://github.com/lidless-labs/cutsheet): Records network device configurations in Git and flags risky changes.
- [eero-cli](https://github.com/lidless-labs/eero-cli): CLI for listing eero devices and profiles and changing device nicknames and profile settings.

## Homelab

- [proxmox-mcp](https://github.com/lidless-labs/proxmox-mcp): MCP server for inspecting Proxmox VE guests, storage, and task logs and performing operations such as guest snapshots.
- [adguardctrl](https://github.com/lidless-labs/adguardctrl): CLI and MCP adapter for inspecting AdGuard Home statistics, DNS queries, and filter lists.
- [immichctrl](https://github.com/lidless-labs/immichctrl): CLI and MCP adapter for searching Immich libraries and inspecting albums, storage, and duplicates.
- [jellyctrl](https://github.com/lidless-labs/jellyctrl): CLI and MCP server for checking Jellyfin health, viewing playback sessions, and searching libraries.
- [proxguard](https://github.com/lidless-labs/proxguard): Browser app that audits supplied Proxmox VE configuration and reports findings with remediation steps.
- [lidless-proxmox](https://github.com/lidless-labs/lidless-proxmox): Installs AdGuard Home or Wazuh in Proxmox LXC containers and verifies the installation.

## Shared tooling

- [effect-operator-kit](https://github.com/lidless-labs/effect-operator-kit): TypeScript library for configuration, HTTP requests, retries, and MCP responses in Effect-based tools.
- [lidless-fleet-kit](https://github.com/lidless-labs/lidless-fleet-kit): Shared templates for social cards, README banners, and website metadata.
