# Docker Installation

## Objective
Install Docker on the Ubuntu server to prepare for the Wazuh SOC lab.

## Commands Used

```bash
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
docker --version