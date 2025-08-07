# Learn to Live in Terminal – DevOps Essentials

This guide outlines all essential Linux terminal categories and tools you need to master for a career in DevOps. Each section includes key tools, use cases, and practical significance.

## 1. Process Monitoring

| Tool           | Description                            |
|:---------------|:---------------------------------------|
| ps             | Snapshot of current processes          |
| top            | Real-time process monitoring           |
| htop           | Enhanced top with UI                   |
| kill / killall | Stop a process by PID or name          |
| nice / renice  | Set process priority                   |
| pgrep / pkill  | Find or kill processes by name         |
| systemctl      | Manage services (start, stop, restart) |
| journalctl     | View logs from systemd services        |

## 2. Performance Monitoring

| Tool    | Description                           |
|:--------|:--------------------------------------|
| uptime  | Show load average                     |
| vmstat  | Virtual memory stats                  |
| iostat  | Disk I/O stats                        |
| free -h | Memory usage                          |
| sar     | Historical performance data           |
| dstat   | Real-time stats across CPU, disk, net |
| iotop   | Show real-time disk I/O per process   |
| nmon    | Advanced monitoring UI                |

## 3. Networking Tools

| Tool              | Description                          |
|:------------------|:-------------------------------------|
| ip a / ip r       | Show IP addresses and routes         |
| ss / netstat      | Show listening ports and connections |
| ping / traceroute | Test reachability and path to a host |
| dig / nslookup    | DNS lookups                          |
| curl / wget       | Fetch web content via CLI            |
| nmap              | Port scanning and security auditing  |
| tcpdump           | Capture network traffic              |
| iftop / nethogs   | Real-time bandwidth per process      |

## 4. Text Manipulation

| Tool                  | Description                        |
|:----------------------|:-----------------------------------|
| cat / less / more     | View files                         |
| head / tail           | Top/bottom lines of a file         |
| grep                  | Search using regex                 |
| awk                   | Pattern scanning and reporting     |
| sed                   | Stream editor for find/replace     |
| cut / sort / uniq     | Extract or organize text           |
| tr / wc / xargs       | Transform or count text            |
| jq / yq               | Parse JSON/YAML                    |
| tee                   | Redirect output to multiple places |
| find / xargs / locate | Find files and act on them         |

## 5. File & Disk Management

| Tool                              | Description              |
|:----------------------------------|:-------------------------|
| df / du                           | Check disk usage         |
| lsblk / mount / umount            | Manage partitions        |
| fdisk / parted                    | Edit disk partitions     |
| ls / cp / mv / rm / chmod / chown | File ops and permissions |

## 6. Package & Service Management

| Tool                 | Description                 |
|:---------------------|:----------------------------|
| apt / apt-get / dpkg | Install and manage packages |
| systemctl / service  | Start/stop services         |
| cron / crontab       | Scheduled jobs              |
| snap / flatpak       | Alternate package managers  |

## 7. Security

| Tool                       | Description                    |
|:---------------------------|:-------------------------------|
| ufw / iptables             | Firewall rules                 |
| fail2ban                   | Block brute-force attacks      |
| openssl / gpg              | Encryption tools               |
| passwd / adduser / usermod | User and permission management |

## 8. DevOps-Specific Tools

| Tool                       | Description             |
|:---------------------------|:------------------------|
| Jenkins / GitHub Actions   | CI/CD pipelines         |
| Docker / Podman            | Containers              |
| Kubernetes / kubectl       | Container orchestration |
| Terraform / Ansible        | Infrastructure as Code  |
| Prometheus / Grafana / ELK | Monitoring & logs       |
| git                        | Version control         |

---

## Summary – Real-World DevOps Tasks

- Managing running services
- Monitoring servers
- Diagnosing issues
- Configuring systems
- Automating with scripts
- Deploying and debugging applications