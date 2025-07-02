
# Cloning a WordPress Site: General Process and Example Implementation

This document outlines a comprehensive, step-by-step process for cloning a WordPress site into a separate UAT (User Acceptance Testing) environment on the same Apache and MySQL server. It covers:

1. **General Process Overview**: A reusable workflow applicable to any WordPress site.
2. **Detailed Example Implementation**: Commands and operations executed on a local environment (`/blog` → `/newblog`, `wp_blog_db` → `wp_newblog_db`).
3. **Common Issues & Solutions**: Problems encountered and how they were resolved.
4. **Alternative Methods**: Other approaches to achieve the same outcome.
5. **Validation & Proof**: How to verify the clone and demonstrate its success.

---

## 1. General Process Overview

Below is a reusable workflow you can apply to clone any WordPress site, with example commands for each step.

### 1.1 Prepare the Server Environment
```bash
sudo systemctl status apache2
sudo systemctl status mysql
```

---

### 1.2 Set Up Apache VirtualHost for the UAT Site (on Port 8080)

1. **Create a new VirtualHost configuration**:
   ```bash
   sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/uat-blog.conf
   ```

2. **Edit `uat-blog.conf`**:
   ```bash
   sudo nano /etc/apache2/sites-available/uat-blog.conf
   ```
   Change contents to:
   ```apache
   <VirtualHost *:8080>
       ServerAdmin webmaster@localhost
       DocumentRoot /var/www/html/newblog

       <Directory /var/www/html/newblog>
           AllowOverride All
           Require all granted
       </Directory>

       ErrorLog ${APACHE_LOG_DIR}/uat-blog-error.log
       CustomLog ${APACHE_LOG_DIR}/uat-blog-access.log combined
   </VirtualHost>
   ```

3. **Allow Apache to listen on port 8080**:
   ```bash
   echo "Listen 8080" | sudo tee /etc/apache2/ports.conf
   ```

4. **Enable the UAT site**:
   ```bash
   sudo a2ensite uat-blog.conf
   ```

5. **Restart Apache**:
   ```bash
   sudo systemctl restart apache2
   ```

---

### 1.3 Duplicate WordPress Files
```bash
cd /var/www/html
sudo cp -a blog newblog
```

### 1.4 Create a New Database
```bash
sudo mysql
```
```sql
CREATE DATABASE wp_newblog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_newblog_db.* TO 'shivraj'@'localhost' IDENTIFIED BY 'YourPassword!';
FLUSH PRIVILEGES;
EXIT;
```

### 1.5 Export Production Data
```bash
mysqldump --no-tablespaces -u shivraj -p wp_blog_db > /tmp/wp_blog_db.sql
```

### 1.6 Import into UAT Database
```bash
mysql -u shivraj -p wp_newblog_db < /tmp/wp_blog_db.sql
```

### 1.7 Configure the UAT Site
Edit `/var/www/html/newblog/wp-config.php`:
```php
define('DB_NAME', 'wp_newblog_db');
define('DB_USER', 'shivraj');
define('DB_PASSWORD', 'YourPassword!');
define('DB_HOST', 'localhost');
```

### 1.8 Update Site URLs
```bash
cd /var/www/html/newblog
wp search-replace 'http://localhost/blog' 'http://localhost:8080' --all-tables --precise --recurse-objects
```

### 1.9 Adjust File Ownership & Permissions
```bash
sudo chown -R www-data:www-data /var/www/html/newblog
sudo find /var/www/html/newblog -type d -exec chmod 755 {} \;
sudo find /var/www/html/newblog -type f -exec chmod 644 {} \;
```

### 1.10 Test & Validate
```bash
curl -I http://localhost/blog
curl -I http://localhost:8080
```

---

## 2. Example Implementation: `/blog` → `/newblog`

### 2.0 Apache VirtualHost Setup (Port 8080)

```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/uat-blog.conf
sudo nano /etc/apache2/sites-available/uat-blog.conf
```

Apache config:
```apache
<VirtualHost *:8080>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/newblog

    <Directory /var/www/html/newblog>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/uat-blog-error.log
    CustomLog ${APACHE_LOG_DIR}/uat-blog-access.log combined
</VirtualHost>
```

```bash
echo "Listen 8080" | sudo tee /etc/apache2/ports.conf
sudo a2ensite uat-blog.conf
sudo systemctl restart apache2
```

### 2.1 File Copy
```bash
cd /var/www/html
sudo cp -a blog newblog
```

### 2.2 Database Setup
```bash
sudo mysql
```
```sql
CREATE DATABASE wp_newblog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_newblog_db.* TO 'shivraj'@'localhost' IDENTIFIED BY 'YourPassword!';
FLUSH PRIVILEGES;
EXIT;
```

### 2.3 Data Export & Import
```bash
mysqldump --no-tablespaces -u shivraj -p wp_blog_db > /tmp/wp_blog_db.sql
mysql -u shivraj -p wp_newblog_db < /tmp/wp_blog_db.sql
```

### 2.4 Configure wp-config.php
```php
define('DB_NAME', 'wp_newblog_db');
define('DB_USER', 'shivraj');
define('DB_PASSWORD', 'YourPassword!');
define('DB_HOST', 'localhost');
```

### 2.5 URL Replacement
```bash
cd /var/www/html/newblog
wp search-replace 'http://localhost/blog' 'http://localhost:8080' --all-tables --precise --recurse-objects
```

### 2.6 Permissions & Ownership
```bash
sudo chown -R www-data:www-data /var/www/html/newblog
sudo find /var/www/html/newblog -type d -exec chmod 755 {} \;
sudo find /var/www/html/newblog -type f -exec chmod 644 {} \;
```

### 2.7 Apache Configuration & Reload
Already completed in Step 2.0.

### 2.8 Testing
```bash
curl -I http://localhost/blog
curl -I http://localhost:8080
```

---

## 3. Issues Encountered & Solutions

| Issue                                 | Solution                                                                 |
|--------------------------------------|--------------------------------------------------------------------------|
| `Permission denied` during copy      | Use `sudo cp -a`                                                         |
| `mysqldump` tablespace error         | Use `--no-tablespaces` flag                                              |
| Import access denied                 | Use `GRANT ALL PRIVILEGES` in MySQL                                     |
| UAT site not loading on port 8080    | Update `ports.conf` and add VirtualHost for port 8080                   |

---

## 4. Alternative Approaches

- `rsync` for faster directory syncs
- MySQL `CREATE DATABASE new LIKE old`
- WP migration plugins (e.g. Duplicator, All-in-One WP Migration)

---

## 5. Validation & Proof of Clone

```bash
mysql -u shivraj -p -e "SHOW DATABASES LIKE 'wp_%';"
curl -I http://localhost/blog
curl -I http://localhost:8080

cd /var/www/html/newblog
wp option get siteurl
wp option get home
```
All outputs should reflect the UAT site running independently on port 8080.

---