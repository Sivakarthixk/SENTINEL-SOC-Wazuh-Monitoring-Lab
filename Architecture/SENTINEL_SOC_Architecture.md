# SENTINEL SOC Architecture

## Environment
- Ubuntu 24.04.5 LTS
- Wazuh Manager 4.14.11
- Wazuh Indexer
- Wazuh Dashboard
- Windows 10 endpoint
- Wazuh Agent ID: 003

## Architecture Diagram

![SENTINEL SOC Architecture](SENTINEL_SOC_Architecture.png)

## Event Flow

1. Windows endpoint generates security events.
2. Wazuh Agent collects and forwards events.
3. Wazuh Manager analyzes events using built-in and custom rules.
4. Wazuh Indexer stores and indexes security data.
5. Wazuh Dashboard displays alerts and visualizations.
6. SOC Analyst investigates detected security events.
