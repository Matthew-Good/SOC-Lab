# Ubuntu Server Installation

## Project Goal

Create an Ubuntu Server virtual machine that will host the Wazuh security monitoring platform.

## Virtual Machine Configuration

- Hypervisor: Oracle VirtualBox
- Operating system: Ubuntu Server 26.04 LTS
- Memory: 4096 MB
- Processors: 2
- Virtual disk: 50 GB
- Hostname: `wazuh-server`
- Administrative user: `socadmin`
- OpenSSH Server installed

## Initial System Update

Commands used:

```bash
sudo apt update
sudo apt upgrade -y