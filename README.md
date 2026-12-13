# Ubuntu-Server-Security-Hardening
A project investigating and hardening an Ubuntu Server virtual machine through Linux administration, network assessment and basic security

## Project Overview
This project involves setting up, investigating and securing an Ubuntu virtual machine. The aim of this project is to develop skills in Linux administration, network investigation and security.

## Environment
- Operating System - Ubuntu
- Host Machine - Mac M5 16GB RAM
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

Commands used:
- ip -br addr
- hostnamectl
- ip route

### SSH Security
**Findings:** The root login was commented out so users were able to login as root users through SSH.

**Improvement:** permitrootlogin was set to no, password authentication was left to enabled and SSH public key authentication was left to enabled.

**Verification:** These configurations were verified using sshd -t.

### Firewall Configuration
**Findings:** The UFW was inactive so there was no rules being enforced.

**Improvements:** The UFW was enabled and configured using the rules:
- Default incoming traffic - Deny
- Default outgoing traffic - Allow
- SSH access - Allow

**Verfication:** The status and rules were verified using sudo ufw status verbose.

### Services Investigation
**Findings:** The running services were reviewed and found two unnecessary service for this setup. The services were ModemManager and multipathd.

**Improvements:** These service were disabled so unnecessary services weren't running but their packages were kept in case they are needed in the future.

**Verification:** The status of these services were verified using systemctl is-active and systemctl is-enabled.

## Tools and Commands
The following tools and commands were used during the project.

- hostnamectl - displayed the hostname, operating system and architecture
- ip -br addr - displayed network interfaces and ip addresses
- ip route - displayed the network routing table and default gateway
- ss -tulpn - displayed the listening TCP and UDP ports and the running services
- systemctl - manages and investigates services
- sshd -T - displayed the SSH configurations
- sshd -t - verified SSH configuration syntax
- apt - used to update Ubuntu packages
- ufw status verbose - check the status of the firewall and the rules configured
- systemctl is-active - checks whether a service is active
- systemctl is-enabled - checks whether a service is enabled  
