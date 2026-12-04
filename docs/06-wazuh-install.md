# Wazuh Deployment/Troubleshooting

## Goal

Deploy a Wazuh SIEM on an Ubuntu Server VM using Docker.

## Environment

- Windows 11
- VirtualBox
- Ubuntu Server 26.04 LTS
- Wazuh 4.14.6

## Steps

1. Created an Ubuntu Server VM.
2. Installed Docker and Docker Compose.
3. Cloned the Wazuh Docker repository.
4. Generated SSL certificates.
5. Started the Wazuh containers.
6. Configured VirtualBox port forwarding (8443 to 443).
7. Accessed the Wazuh dashboard from the host machine.

## Issue Encountered

OpenSearch failed with a **No space left on device** error because the Ubuntu filesystem had not expanded after increasing the virtual disk size.

## Solution

- Expanded the LVM volume.
- Resized the filesystem.
- Restarted the Wazuh containers.

## Result

Successfully accessed the Wazuh Dashboard at:

`https://127.0.0.1:8443`

## Skills

- Ubuntu Linux
- Docker
- VirtualBox
- Port Forwarding
- LVM Disk Management
- Wazuh SIEM
- Troubleshooting
