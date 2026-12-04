# Running Wazuh

## Objective

Start the Wazuh SIEM stack using Docker Compose.

## Commands

From the deployment directory containing the Docker Compose file,
start the containers in the background:

```bash
sudo docker compose up -d
```

Check the status of the deployment's containers:

```bash
sudo docker compose ps
```

Display the Ubuntu server's IP addresses:

```bash
hostname -I
```

## Verification

Review the container status output to check whether the Wazuh
Manager, Indexer, and Dashboard containers are running.
