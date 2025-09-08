# ✅ 30-Day WordPress + LAMP Admin Roadmap

## Week 1 – Linux & LAMP Foundation  
🎯 Goal: Get comfortable with Linux basics, install & configure Apache, PHP, MySQL, and practice serving simple apps.

- [ ] **Day 1–2: Linux Admin Basics**  
  - [ ] Navigate filesystem (`ls`, `cd`, `find`, `du`, `df`)  
  - [ ] File editing (`vim`, `nano`)  
  - [ ] User management (`adduser`, `passwd`, `sudo`)  
  - [ ] Permissions & ownership (`chmod`, `chown`)  
  - [ ] Process management (`ps`, `top`, `htop`, `kill`)  
  - [ ] Networking (`ping`, `curl`, `ss -tulpn`, `ifconfig/ip addr`)  
  - [ ] Service management (`systemctl start/stop/status apache2`)  
  - [ ] **Practice:** Create a new user with sudo access and SSH into EC2  

- [ ] **Day 3–4: Install & Test LAMP**  
  - [ ] Install Apache (`sudo apt install apache2`)  
  - [ ] Install PHP (`sudo apt install php libapache2-mod-php`)  
  - [ ] Install MySQL (`sudo apt install mysql-server`)  
  - [ ] Secure MySQL (`mysql_secure_installation`)  
  - [ ] Create test DB + user in MySQL  
  - [ ] Create & test `phpinfo()` page  
  - [ ] **Practice:** Deploy a PHP page that connects to DB & prints “Connected Successfully”  

- [ ] **Day 5–6: Apache Deep Dive**  
  - [ ] Understand document root (`/var/www/html`)  
  - [ ] Create & enable a **virtual host**  
  - [ ] Enable modules (`a2enmod rewrite`)  
  - [ ] Explore Apache logs (`/var/log/apache2/`)  
  - [ ] **Practice:** Create 2 vhosts (blog.local, test.local)  

- [ ] **Day 7: Recap & Task**  
  - [ ] Deploy a sample mini PHP app (login form/guestbook)  

---

## Week 2 – WordPress Setup & Operations  
🎯 Goal: Install, configure, migrate, and manage WordPress confidently.

- [ ] **Day 8–9: Install WordPress on EC2**  
  - [ ] Download WP (`wget https://wordpress.org/latest.tar.gz`)  
  - [ ] Configure `wp-config.php` with DB details  
  - [ ] Fix permissions for `wp-content/uploads`  
  - [ ] Access site using EC2 public IP  
  - [ ] **Practice:** Create a sample post & install a theme  

- [ ] **Day 10–11: Database Management**  
  - [ ] Connect to MySQL (`mysql -u root -p`)  
  - [ ] Create & delete WP DB + users  
  - [ ] Backup DB (`mysqldump`)  
  - [ ] Restore DB (`mysql < backup.sql`)  
  - [ ] Explore `wp_options` table  
  - [ ] **Practice:** Backup & restore WP DB  

- [ ] **Day 12–13: WordPress Admin Panel**  
  - [ ] Install & update themes/plugins  
  - [ ] Explore user roles (Admin, Editor, Author, Subscriber)  
  - [ ] Install SEO plugin (Yoast/RankMath)  
  - [ ] Install Security plugin (Wordfence/iThemes)  
  - [ ] **Practice:** Create 2 users with different roles  

- [ ] **Day 14: Break/Fix Task**  
  - [ ] Break WordPress (wrong DB password) → Fix it  

---

## Week 3 – Security, Backups, Monitoring  
🎯 Goal: Harden server, automate backups, monitor logs, and improve reliability.

- [ ] **Day 15–16: Server Security**  
  - [ ] Setup SSH key-based login  
  - [ ] Disable root login in SSH  
  - [ ] Configure UFW firewall (22, 80, 443)  
  - [ ] Install Fail2Ban  
  - [ ] Enable SSL with Let’s Encrypt (`certbot --apache`)  
  - [ ] **Practice:** Access site via HTTPS  

- [ ] **Day 17–18: Backups**  
  - [ ] Automate DB backup with cron  
  - [ ] Compress WP files (`tar`)  
  - [ ] Sync backups to S3 (`aws s3 cp` or `rclone`)  
  - [ ] **Practice:** Daily cron job for DB backup  

- [ ] **Day 19–20: Monitoring & Logs**  
  - [ ] Watch Apache logs (`tail -f access.log`)  
  - [ ] Check MySQL slow query log  
  - [ ] Use `htop`, `dstat`, `iotop` for system monitoring  
  - [ ] (Optional) Install Prometheus + Grafana  
  - [ ] **Practice:** Simulate high CPU load & monitor  

- [ ] **Day 21: Disaster Simulation**  
  - [ ] Delete WordPress folder → restore from backup  

---

## Week 4 – DevOps Practices & Scaling  
🎯 Goal: Work like a DevOps engineer—Git, CI/CD, scaling, disaster recovery.

- [ ] **Day 22–23: Git & Version Control**  
  - [ ] Init Git repo for WP theme/plugin  
  - [ ] Add `.gitignore` (exclude `uploads/`)  
  - [ ] Practice branching & merging  
  - [ ] Deploy via `git clone`  
  - [ ] **Practice:** Track theme changes with Git  

- [ ] **Day 24–25: Deployment Workflow**  
  - [ ] Pull changes from GitHub → EC2  
  - [ ] Deploy plugin/theme via Git  
  - [ ] (Optional) Jenkins/GitHub Actions  
  - [ ] **Practice:** Simple deploy script (`git pull && restart apache`)  

- [ ] **Day 26–27: Performance & Scaling**  
  - [ ] Install caching plugin (W3 Total Cache, LiteSpeed)  
  - [ ] Optimize DB with WP-CLI (`wp db optimize`)  
  - [ ] Setup Cloudflare CDN  
  - [ ] Learn EC2 + RDS + Load Balancer basics  
  - [ ] **Practice:** Run GTmetrix test & optimize  

- [ ] **Day 28–29: Disaster Recovery Drills**  
  - [ ] Launch new EC2 instance  
  - [ ] Restore WP (files + DB)  
  - [ ] Point domain via Route 53  

- [ ] **Day 30: Documentation & SOP**  
  - [ ] Write Wiki/Playbook:  
    - [ ] SSH access  
    - [ ] Backup & restore procedure  
    - [ ] Update procedure (plugins/themes)  
    - [ ] SSL renewal  
    - [ ] Troubleshooting (500 errors, DB errors, SSL expiry)  

---

## 🏆 Final Outcomes After 30 Days
- [ ] Confident in Linux & EC2  
- [ ] Can install & run WordPress on LAMP  
- [ ] Can secure server (firewall, SSL, Fail2Ban)  
- [ ] Can automate backups & monitoring  
- [ ] Can troubleshoot & recover from issues  
- [ ] Can use Git & CI/CD for workflow  
- [ ] Can migrate & scale WordPress on AWS  
- [ ] Have a **complete documented SOP** for company blog  