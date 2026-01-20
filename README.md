# 📊 Zabbix Network Monitoring on Docker (ISP Grade)

![Docker](https://img.shields.io/badge/Container-Docker%20Compose-blue)
![Zabbix](https://img.shields.io/badge/App-Zabbix%206.0%20LTS-red)
![Monitoring](https://img.shields.io/badge/Function-SNMP%20%26%20Ping-green)

## 📖 Overview
An ISP cannot operate blindly. You need to know instantly if a MicroTik router goes offline, a Switch overheats, or bandwidth usage hits 100%.

This repository creates a fully functional **Zabbix 6.0 LTS Monitoring Server** using **Docker Containers**. It is pre-configured to monitor:
- **MikroTik Routers** (CPU, RAM, Traffic via SNMP).
- **OLT & Switches** (Port Status).
- **Server Health** (Disk, Memory).

## 🛠 Why Docker?
Installing Zabbix manually takes hours. With this **Docker Compose** setup, you can deploy the entire stack (Server + Database + UI) in **30 seconds**.

## ⚙️ Stack Architecture
- **Zabbix Server:** The core engine that polls devices.
- **Zabbix Web:** The dashboard interface (Nginx based).
- **MySQL 8.0:** Stores historical data and graphs.
- **Zabbix Java Gateway:** For advanced Java-based monitoring.

## 🚀 Deployment Guide

### Step 1: Install Docker
If you haven't installed Docker yet:
```bash
apt-get update
apt-get install docker.io docker-compose -y

Step 2: Clone & Launch
git clone [https://github.com/devalaminbro/zabbix-network-monitoring-docker.git](https://github.com/devalaminbro/zabbix-network-monitoring-docker.git)
cd zabbix-network-monitoring-docker
docker-compose up -d

Step 3: Access Dashboard
Open your browser and go to: http://your-server-ip:8080

User: Admin

Password: zabbix

📝 Configuration Note
This setup uses a persistent volume ./zbx_env, so your monitoring data is safe even if the container restarts.

Author: Sheikh Alamin Santo
Cloud Infrastructure Specialist & DevOps Engineer
