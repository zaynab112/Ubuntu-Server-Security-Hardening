# Ubuntu-Server-Security-Hardening
A project investigating and hardening an Ubuntu Server virtual machine through Linux administration, network assessment and basic security

## Project Overview
This project involves setting up, investigating and securing an Ubuntu virtual machine. The aim of this project is to develop skills in Linux administration, network investigation and security.

## Environment
- Operating System - Ubuntu
- Architecture - ARM64
- Virtualisation - UTM
- Ram - 4GB
- CPU - 4 cores
- Storage - 40GB

## Objectives
- To understand network interfaces, IP addresses and routing.
- To investigate the listening ports and services.
- To secure SSH access.
- To apply firewall rules using UFW.
- To identify and disable unnecessary services.

## Work Completed
### Network investigation
Investigated:
- Network interface and Ip addresses
- Default gateway and routing
- listening ports and running services

### SSH Security
- Disabled root login
- Kept password authentication for users
- Confirmed configurations

### Firewall Configuration
Configured UFW with:
- Default incoming traffic - Deny
- Default outgoing traffic - Allow
- SSH access - Allow

### Services Investigation
Reviewed running services and identified unnecessary services.
ModemManager and multipathd were stopped from starting automatically.
