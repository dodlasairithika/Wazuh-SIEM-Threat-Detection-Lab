# Wazuh SIEM Lab - Setup Guide

## 1. Introduction

In this project, I am setting up Wazuh as a SIEM tool to monitor security events and detect suspicious activities.

I installed Wazuh on an Ubuntu Server virtual machine and connected my Windows 11 system as an agent.

## 2. Tools Used

- Windows 11
- Ubuntu Server 24.04
- Oracle VirtualBox
- Wazuh 4.14.1
- Wazuh Dashboard

## 3. Network Configuration

I used two network adapters for the Ubuntu virtual machine.

- NAT: Used for internet access and dashboard access.
- Host-only Adapter: Used for communication between Windows and Ubuntu.

**Ubuntu Host-only IP:** 192.168.56.102

**Windows Host-only IP:** 192.168.56.1

## 4. Wazuh Installation

I installed the following components on Ubuntu Server:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

After completing the installation, I accessed the Wazuh Dashboard through my browser and logged in successfully.

## 5. Windows Agent Connection

I downloaded and installed Wazuh Agent 4.14.1 on my Windows 11 system.

I configured the Manager IP as 192.168.56.102 and started the Wazuh Agent service.

The agent connected successfully to the Wazuh Manager and its status showed Active in the dashboard.

## 6. Current Status

The Windows 11 agent is connected successfully. The next step is to generate security events and check how Wazuh detects them.
