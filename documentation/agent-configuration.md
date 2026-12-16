# Windows Agent Configuration

## 1. Introduction

In this part of the project, I connected my Windows 11 system to the Wazuh Manager running on Ubuntu Server.

## 2. Network Connection

I configured the Host-only Adapter in VirtualBox so that Windows and Ubuntu could communicate.

The IP addresses used were:

- Ubuntu Server: 192.168.56.102
- Windows 11: 192.168.56.1

I tested the connection using the ping command.

The connection was successful.

## 3. Agent Installation

I downloaded Wazuh Agent version 4.14.1 for Windows from the official Wazuh website.

I installed the agent and configured the Wazuh Manager IP address as:

`192.168.56.102`

I also gave the agent the name `Windows11-Agent`.

## 4. Starting the Agent

After installation, I started the Wazuh Agent service using PowerShell:

```powershell
Start-Service WazuhSvc
```

I checked the service status using:

```powershell
Get-Service WazuhSvc
```

The service status showed `Running`.

## 5. Connection Verification

I checked whether the Manager was reachable through ports 1514 and 1515.

Both port connectivity tests were successful.

I also checked the registered agents on Ubuntu using:

```bash
sudo /var/ossec/bin/agent_control -l
```

The Windows agent appeared with the status `Active`.

## 6. Result

The Windows 11 system was successfully connected to the Wazuh Manager. The agent is active and ready for security event monitoring.
