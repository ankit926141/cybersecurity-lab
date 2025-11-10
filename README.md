# 🧠 Cybersecurity & SIEM Lab (GitHub Codespaces Edition)

### Author: Ankit Kumar  
### Created: November 2025  
### Purpose: Learn and practice network security, packet capture, and SIEM fundamentals in a safe, cloud-based Linux lab using GitHub Codespaces.

---

## 🚀 Overview
This project is a lightweight **cybersecurity and SIEM lab** built entirely inside **GitHub Codespaces**, allowing you to:
- Learn **Linux fundamentals** for security analysis  
- Use **tcpdump** and **tshark (CLI Wireshark)** for packet capture  
- Build a **mini SIEM pipeline** using **Elasticsearch** and **Kibana (ELK Stack)**  
- Simulate and detect **failed SSH login attempts**  
- Practice **safe environment management** with no local exposure

> 🧩 All tools and logs are cloud-based — perfect for learning safely on a corporate or personal device.

---

## ⚙️ 1. Setup Instructions

### 🧩 Create Codespace
1. Create a GitHub repo named `cybersecurity-lab`.
2. Launch a **Codespace** from the GitHub interface.

---

### 🧰 Update and Verify Environment
```bash
sudo apt update
uname -a

🐳 Verify Docker
GitHub Codespaces includes Docker by default. Confirm:
docker --version
docker ps

If needed, start the Docker daemon:
sudo dockerd &


🧩 2. Install Core Cybersecurity Tools
Install essential network and analysis utilities:
sudo apt install -y tcpdump tshark nmap netcat iputils-ping curl wget


🧪 3. Capture and Inspect Packets
Capture Packets:
sudo tcpdump -i any -c 10

Save and Read:
sudo tcpdump -i any -w packets.pcap
tshark -r packets.pcap


🧰 4. Build Your SIEM Environment (ELK Stack)
Create docker-compose.yml
version: '3'
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    ports:
      - "9200:9200"
    networks:
      - elk

  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.0
    container_name: kibana
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    ports:
      - "5601:5601"
    networks:
      - elk

networks:
  elk:
    driver: bridge


Start the Stack
sudo docker compose up -d

Check status:
sudo docker ps


Access Kibana


In the GitHub Codespaces toolbar, open the Ports tab.


Open port 5601 in your browser → Kibana dashboard loads.



🧩 5. Simulate Security Events (Failed Logins)
Create a Sample Log
echo "Nov 10 12:30:22 server sshd[2021]: Failed password for invalid user admin from 192.168.1.15 port 54321 ssh2" >> auth.log

Detect Failed Logins
grep "Failed password" auth.log
grep -c "Failed password" auth.log


⚙️ 6. Real-Time Log Monitoring Script
Create monitor_failed_logins.sh:
#!/bin/bash
LOGFILE="auth.log"

echo "Monitoring failed login attempts..."
tail -Fn0 "$LOGFILE" | \
while read line ; do
  echo "$line" | grep "Failed password" >/dev/null
  if [ $? = 0 ]; then
    echo "[ALERT] Failed login detected: $line"
  fi
done

Make it executable:
chmod +x monitor_failed_logins.sh

Run it:
./monitor_failed_logins.sh

Simulate a new failed login:
echo "Nov 10 13:01:12 server sshd[2034]: Failed password for invalid user test from 10.0.0.2 port 4444 ssh2" >> auth.log


🔐 7. Safe Shutdown & Cleanup (Data Security)
Stop and Remove Containers
sudo docker compose down

Verify All Stopped
sudo docker ps

Stop Docker Daemon
sudo pkill dockerd

Optional — Full Cleanup
sudo docker system prune -a --volumes -f

Delete Codespace


Visit https://github.com/codespaces


Stop or delete your Codespace for complete data isolation.



✅ This ensures no open ports, no running services, and no residual data on GitHub or your corporate machine.


🧠 8. What You Learned


Basic network packet capture and analysis


SSH brute-force detection through log parsing


How a SIEM pipeline ingests and visualizes security data


Safe environment handling inside GitHub Codespaces



🔮 Next Steps


Add Logstash to ingest auth.log into Elasticsearch.


Expand with Wazuh or Security Onion for advanced SIEM.


Experiment with Microsoft Sentinel for cloud SIEM understanding.


Create a reusable Codespace template for future cybersecurity labs.



⚠️ Security Note
All work is performed inside GitHub’s isolated container environment.
No system files, credentials, or network traffic from your corporate device are accessed.
Always stop or delete the Codespace after lab use.

🧾 License
This project is for educational and research purposes only.
Unauthorized network scanning or data collection outside controlled environments is prohibited.

🧩 Credits


Elastic Stack (Elasticsearch, Kibana)


Wireshark CLI (tshark)


GitHub Codespaces


Linux Networking Tools




“Security is not a product, but a process.” — Bruce Schneier


---

