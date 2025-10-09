# t1




<div align="center" style="overflow:hidden; height:220px; border-radius:12px;">
  <img
    src="https://github.com/reyestech/Elastic-SIEM-Lab-Runbook/assets/153461962/f7d69934-f43a-4762-93f5-8e7374bb31bc"
    alt="Elastic SIEM Banner"
    style="width:100%; margin-top:-80px; object-fit:cover;"
  />
</div>

# Runbook: Elastic SIEM  
#### Hector M. Reyes | SOC Analyst

---

# **Capstone Introduction**  
**Description**  
A client sought our security services after experiencing a company-wide security breach. We faced a significant challenge because our teams are located in different parts of the US. To provide the best protection for our clients' businesses, we operate across multiple time zones and promptly monitor various systems.

To address this challenge, I created an Elastic SIEM Lab. This lab environment enables me to remotely connect, monitor, test, and analyze various operating systems across multiple network systems. By utilizing these tools, we can ensure prompt and effective protection for our clients' businesses.

---

<div align="center">
  <img src="https://github.com/user-attachments/assets/c70da220-57ba-4bbc-9ef3-505184b9feb7" width="80%" />
</div>

# **Implementing Elastic SIEM**  
## **Blue Team Solution**  
The Blue Team has implemented a Security Information and Event Management (SIEM) system to enhance network security. This system collects logs from various sources, including servers and network devices, to detect unusual activities through correlation and alerts. It also automates incident response and integrates threat intelligence for real-time updates on known threats.

For Blue Teams, the SIEM system is essential in identifying threats early, thereby preventing escalation. It provides contextual insights through log correlation, which is vital for incident response. Additionally, customizable rules enable tailored configurations that enhance both efficiency and effectiveness. Operating continuously, the SIEM ensures 24/7 monitoring for rapid detection of threats.

| **Tools Used**                              | **Environments / Purpose**                      |
|---------------------------------------------|-----------------------------------------------|
| Elastic Cloud / Elastic Stack (Elasticsearch, Logstash, Kibana, SIEM app) | Log processing, storage, visualization, detection |
| Beats (Filebeat, Winlogbeat) & Elastic Agent | Log & metric collection from endpoints     |
| VMware • VirtualBox                          | Virtualization platforms                     |
| Kali Linux                                   | Offensive/testing tools, network simulation (see diagnostics section) |
| BeEF (Browser Exploitation Framework)         | Simulate browser-based attacks / pivoting     |
| PowerShell                                   | Windows scripting & log generation           |

---

## **Purpose**  
SIEM systems analyze log data from various sources to enable swift detection and response to security incidents. Utilizing advanced analytics, they deliver a centralized platform for managing security events, offering a comprehensive view of the organization’s security posture.

**Key Features:**  
- **Early Threat Detection:** Identifies potential threats and suspicious activities promptly.  
- **Insights:** Correlation of logs provides the necessary context for understanding incidents.  
- **Customizable Rules:** Allows adaptation to specific environments and threat landscapes.  
- **Remote Monitoring:** Facilitates round-the-clock monitoring for detecting threats across client networks.  

<img src="https://github.com/user-attachments/assets/5af11229-f21c-467f-b618-84495b065757" width="60%" />

---

## **Quick Explanation — What to Use & Where to Install**  
**(NEW SECTION)**  
Here’s a simple table that shows which tool to use, and where or how it should be installed:

| **Tool / Component**       | **Purpose / Use-Case**                            | **Installation Location / Notes**                     |
|-----------------------------|-------------------------------|-----------------------------|
| Elasticsearch             | Store, index, and search logs / metrics      | On a dedicated Linux (Ubuntu/Debian) VM or server; use systemd (`systemctl`) to manage service. |
| Logstash                  | Ingest, filter, transform, and forward logs  | On same or separate Linux host; configure pipelines in `/etc/logstash/conf.d/`. |
| Kibana (with SIEM app)    | Dashboards, alerts, visualization, investigations | On Linux; connect to Elasticsearch via `elasticsearch.hosts`. UI in browser on port 5601. |
| Beats / Elastic Agent     | Collect logs & metrics from endpoints         | Install on Windows, Linux, etc. (clients). Configure outputs to Logstash or Elasticsearch. |
| Kali Linux                | Attack simulation, diagnostics, reconnaissance | Use as attacker VM; generate logs / simulate breaches; send those logs to Elastic SIEM to test detection. |
| BeEF                      | Browser exploitation & pivoting simulation   | Can run either on Kali or another VM, connect to SIEM for detection of browser-based events. |
| PowerShell scripts        | Generate Windows events, automate tasks      | Run on Windows endpoints to simulate login events, malware, or data exfil. |

You can adapt this table depending on your lab topology (all-in-one vs distributed vs cloud).

---

## **Diagnostics & Testing using Kali Linux**  
**(NEW SUB-SECTION INSERTED)**  
To validate and test your SIEM’s detection capabilities, I used a **Kali Linux VM** to simulate attacker behavior and generate test logs. This included:

- Performing reconnaissance (e.g. `nmap`, `ssh`, `ftp`, or HTTP scanning).  
- Executing compromises or simulated exploitation (e.g. using `Metasploit`, `BeEF`, or other tools).  
- Generating malicious traffic / anomalous logs that mimic real-world adversarial behavior.  
- Ensuring these events are forwarded to Logstash → Elasticsearch → visible in Kibana, to verify detection, alerting, and correlation.

This process proves that your SIEM environment is not just ingesting logs, but is detecting threats — which is essential for real-world readiness.

---

## **(Continue your existing sections: Pre-Setup, Installation, Configuration, etc.)**





----

----

----


# Runbook: Elastic SIEM (Code-First Version)

**Author:** Hector M. Reyes
**Role:** SOC Analyst
**Repo:** [https://github.com/reyestech/Elastic-SIEM-Lab-Runbook](https://github.com/reyestech/Elastic-SIEM-Lab-Runbook)

> This version replaces UI screenshots with copy‑pasteable commands and config snippets. It’s optimized for Ubuntu/Debian labs. Adapt paths/commands for RHEL/CentOS as needed.

---

## 0) Prerequisites

```bash
# Update OS
sudo apt update && sudo apt -y upgrade

# Optional: set hostname and basic tools
sudo hostnamectl set-hostname elastic-lab
sudo apt -y install curl jq apt-transport-https gnupg lsb-release
```

---

## 1) Purpose

SIEM systems analyze log data from many sources and surface threats via detection rules, correlations, and alerts. Elastic SIEM (Kibana Security app) centralizes ingest (Logstash/Beats), storage (Elasticsearch), search & analytics (Elasticsearch), and visualization/alerting (Kibana).

---

## 2) Installation (ELK on Ubuntu/Debian)

**Option A: Quick install from Ubuntu repo (often not latest):**

```bash
sudo apt update
sudo apt -y install elasticsearch logstash kibana
```

**Option B: Install official Elastic packages (recommended):**

```bash
# Import Elastic’s GPG key and add APT repo
curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic.gpg

echo "deb [signed-by=/usr/share/keyrings/elastic.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | \
  sudo tee /etc/apt/sources.list.d/elastic-8.x.list

sudo apt update
sudo apt -y install elasticsearch logstash kibana

# Check versions
elasticsearch --version
logstash --version
kibana --version
```

---

## 3) Configuration

### 3.1 Elasticsearch

**File:** `/etc/elasticsearch/elasticsearch.yml`

```yaml
# ===== Basic single-node lab settings =====
cluster.name: elastic-lab
node.name: node-1
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# Bind to localhost for a workstation lab; use 0.0.0.0 only in trusted networks
network.host: 127.0.0.1
http.port: 9200

# Single-node discovery to avoid bootstrap checks
discovery.type: single-node

# Security: for 8.x, security is on by default. For a simple lab:
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
```

**Initialize built‑in users and set passwords (Elastic 8.x):**

```bash
# Enable service just to run setup safely (it may already be enabled)
sudo systemctl enable elasticsearch
sudo systemctl daemon-reload
sudo systemctl start elasticsearch

# Wait until HTTP is up
until curl -s http://localhost:9200 >/dev/null; do sleep 2; done

# Run the built-in password tool (interactive)
sudo /usr/share/elasticsearch/bin/elasticsearch-setup-passwords interactive
# Save the generated elastic, kibana_system, logstash_system passwords in your lab vault
```

### 3.2 Kibana

**File:** `/etc/kibana/kibana.yml`

```yaml
server.host: "0.0.0.0"   # or "127.0.0.1" if only local access
server.port: 5601

# Point Kibana to Elasticsearch
elasticsearch.hosts: ["http://localhost:9200"]

# Use the built-in kibana_system user
elasticsearch.username: "kibana_system"
elasticsearch.password: "<REPLACE_WITH_kibana_system_PASSWORD>"
```

### 3.3 Logstash

**Pipeline directory:** `/etc/logstash/conf.d/`

**Example pipeline:** `/etc/logstash/conf.d/01-syslog.conf`

```conf
input {
  udp { port => 514 type => "syslog" }
  tcp { port => 514 type => "syslog" }
}

filter {
  if [type] == "syslog" {
    # Minimal grok; adjust for your devices
    grok { match => { "message" => "%{SYSLOGTIMESTAMP:timestamp} %{HOSTNAME:host} %{DATA:program}: %{GREEDYDATA:msg}" } }
    date { match => ["timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss"] }
  }
}

output {
  stdout { codec => rubydebug }
  elasticsearch {
    hosts => ["http://localhost:9200"]
    user => "logstash_system"
    password => "<REPLACE_WITH_logstash_system_PASSWORD>"
    index => "syslog-%{+YYYY.MM.dd}"
  }
}
```

---

## 4) Starting Services

```bash
sudo systemctl daemon-reload

# Start and enable Elasticsearch
sudo systemctl enable --now elasticsearch
sudo systemctl status elasticsearch --no-pager

# Start and enable Kibana
sudo systemctl enable --now kibana
sudo systemctl status kibana --no-pager

# Start and enable Logstash
sudo systemctl enable --now logstash
sudo systemctl status logstash --no-pager
```

---

## 5) Basic Usage

### 5.1 Verify Elasticsearch is healthy

```bash
# If security is enabled, pass -u elastic:Password
curl -s http://localhost:9200 | jq
curl -s http://localhost:9200/_cluster/health?pretty
```

### 5.2 Access Kibana

```
http://<host-or-ip>:5601
```

Login with `elastic` user (or another admin). Navigate to **Security** app (SIEM) and to **Stack Management → Index Patterns** to register patterns like `syslog-*` or `filebeat-*`.

---

## 6) Beginner Commands (Elasticsearch)

### 6.1 Create an index

```bash
curl -s -X PUT "http://localhost:9200/lab-idx-1" | jq
```

### 6.2 Index a document

```bash
curl -s -X POST "http://localhost:9200/lab-idx-1/_doc" \
  -H 'Content-Type: application/json' \
  -d '{"event":"hello","severity":"info","ts":"'"$(date -Iseconds)"'"}' | jq
```

### 6.3 Search documents

```bash
curl -s -X GET "http://localhost:9200/lab-idx-1/_search?q=event:hello&pretty"
```

---

## 7) Intermediate (Logstash)

### 7.1 Validate pipeline syntax

```bash
sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t
```

### 7.2 Debug a pipeline in foreground

```bash
sudo systemctl stop logstash
sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash \
  -f /etc/logstash/conf.d/01-syslog.conf --log.level debug
```

---

## 8) Advanced (Elasticsearch DSL)

### 8.1 Query DSL example (match + aggregation)

```bash
curl -s -X POST "http://localhost:9200/syslog-*/_search" -H 'Content-Type: application/json' -d @- <<'JSON'
{
  "size": 10,
  "query": { "match": { "msg": "failed" } },
  "aggs": {
    "by_host": { "terms": { "field": "host.keyword", "size": 5 } }
  }
}
JSON
```

### 8.2 Create an index lifecycle policy (ILM) for daily syslog

```bash
# Policy: hot 7d, delete after 30d
curl -s -X PUT "http://localhost:9200/_ilm/policy/syslog-30d" -H 'Content-Type: application/json' -d @- <<'JSON'
{
  "policy": {
    "phases": {
      "hot":    { "actions": { "rollover": { "max_age": "7d", "max_size": "20gb" } } },
      "delete": { "min_age": "30d", "actions": { "delete": {} } }
    }
  }
}
JSON
```

---

## 9) SOP Highlights

* **Detection/Alerting:** Build and tune detection rules in **Kibana → Security → Rules**. Use rule schedules, suppression, and exception lists.
* **Triage:** Use **Security → Alerts**; pivot into **Timeline** for correlations. Document with case comments.
* **Containment:** Maintain runbooks for blocking IPs, isolating hosts, and disabling accounts (outside Elastic via EDR/IdP).

---

## 10) Documentation & Reporting

### 10.1 Save dashboards & export

```text
Kibana → Dashboard → Create; add Lens/TSVB visualizations → Save → Share → Export as PDF/PNG or link.
```

### 10.2 Export saved objects (backup dashboards/rules)

```bash
# From Kibana Dev Tools API console or curl (requires Kibana API key or auth)
# Example (curl with basic auth) — adjust URL and credentials
curl -s -X POST "http://localhost:5601/api/saved_objects/_export" \
  -H "kbn-xsrf: true" -H "Content-Type: application/json" \
  -d '{"type":["dashboard","visualization","index-pattern","security-rule"]}' > kibana-objects.ndjson
```

---

## 11) Compliance Considerations

* Map detections and dashboards to frameworks (e.g., MITRE ATT&CK, NIST 800‑53, CIS).
* Use **auditd / Winlogbeat** for audit trails and **Kibana spaces/roles** for segregation of duties.

---

## 12) Troubleshooting

### 12.1 Log locations

```text
Elasticsearch: /var/log/elasticsearch/
Logstash:      /var/log/logstash/
Kibana:        /var/log/kibana/
```

### 12.2 Quick health checks

```bash
# Elasticsearch health
curl -s http://localhost:9200/_cluster/health?pretty

# Indices summary
curl -s http://localhost:9200/_cat/indices?v

# Kibana status
curl -s http://localhost:5601/api/status | jq '.status.overall'
```

### 12.3 Common fixes

```bash
# If ports are in use
sudo ss -lntup | grep -E ':9200|:5601|:5044|:514'

# Fix permissions for Logstash pipeline files
sudo chown -R logstash:logstash /etc/logstash/conf.d
sudo chmod -R 640 /etc/logstash/conf.d/*.conf
```

---

## 13) Ingest Integrations (replace screenshots)

### 13.1 Beats (Linux syslog via Filebeat)

```bash
sudo apt -y install filebeat

# Enable system module and point to Elasticsearch or Logstash
sudo filebeat modules enable system
sudo sed -i 's|output.elasticsearch:.*|#output.elasticsearch:|g' /etc/filebeat/filebeat.yml
sudo sed -i 's|#output.logstash:|output.logstash:|g' /etc/filebeat/filebeat.yml
sudo sed -i 's|#  hosts:.*|  hosts: ["localhost:5044"]|g' /etc/filebeat/filebeat.yml

sudo systemctl enable --now filebeat
```

### 13.2 Windows Event Logs (Winlogbeat)

```powershell
# On Windows (PowerShell as Admin)
choco install winlogbeat -y   # or download MSI from Elastic

# Configure output to Logstash
# C:\ProgramData\Elastic\Beats\winlogbeat\winlogbeat.yml
# output.logstash:
#   hosts: ["<elk-host>:5044"]

Start-Service winlogbeat
Set-Service winlogbeat -StartupType Automatic
```

---

## 14) Backup & Disaster Recovery (Snapshots)

```bash
# Register a shared snapshot repo (local FS example)
sudo mkdir -p /var/backups/es-snapshots
sudo chown elasticsearch:elasticsearch /var/backups/es-snapshots

curl -s -X PUT "http://localhost:9200/_snapshot/lab_snapshots" \
  -H 'Content-Type: application/json' -d '{
  "type": "fs",
  "settings": {"location": "/var/backups/es-snapshots"}
}'

# Create a snapshot of all indices
curl -s -X PUT "http://localhost:9200/_snapshot/lab_snapshots/snap-$(date +%Y%m%d%H%M%S)?wait_for_completion=true"

# Restore example
curl -s -X POST "http://localhost:9200/_snapshot/lab_snapshots/<SNAP_NAME>/_restore" \
  -H 'Content-Type: application/json' -d '{"indices":"syslog-*","include_global_state":false}'
```

---

## 15) Automation Ideas

* Use **Kibana Alerting** to send email/Webhook/PagerDuty on critical detections.
* Use **Fleet/Elastic Agent** to centrally manage integrations (Endpoint Security, Cloud, etc.).
* Wire **webhooks** to SOAR/Lambda/Logic Apps for auto‑response (block IP, disable account, isolate host).

---

## 16) Appendix — Service Management Cheatsheet

```bash
# Enable services at boot
sudo systemctl enable elasticsearch kibana logstash

# Start/Stop/Restart
sudo systemctl start  elasticsearch kibana logstash
sudo systemctl stop   elasticsearch kibana logstash
sudo systemctl restart elasticsearch kibana logstash

# Check logs quickly
sudo journalctl -u elasticsearch -e --no-pager
sudo journalctl -u kibana        -e --no-pager
sudo journalctl -u logstash      -e --no-pager
```

---

## How to Use This in the README

1. **Replace** each `<img ...>` screenshot with the nearest code block from these sections.
2. **Keep** short explanations above each block (what/why), avoid wall‑of‑text UI steps.
3. **Parameterize** secrets (use `<REPLACE_WITH_...>` placeholders; don’t commit secrets).
4. **Link out** to Elastic docs for deep dives (version‑specific).
5. **Test** every block in a fresh VM/container to ensure copy‑paste fidelity.
