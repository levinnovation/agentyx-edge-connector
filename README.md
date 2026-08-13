# Agentyx Edge Connector

On-prem agent that pulls from a client database (SQL Server, Postgres, MySQL)
and pushes to the Agentyx portal.

## Install

### Linux/macOS

```bash
curl -fsSL https://github.com/levinnovation/agentyx-edge-connector/releases/download/edge-connector-0.1.0/install.sh | bash -s -- --token <TOKEN> --url <PORTAL_URL>
```

### Windows

Download `install-windows.ps1` from the latest release and run:

```powershell
.\install-windows.ps1 -Token <TOKEN> -ConnectionId <UUID> -PortalUrl <PORTAL_URL>
```

## Usage

```bash
edge-connector heartbeat --connection-id <UUID>
edge-connector discover --connection-id <UUID>
edge-connector daemon --connection-id <UUID>
```
