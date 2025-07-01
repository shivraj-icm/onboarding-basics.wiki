## Cloning a WordPress Site: General Process and Example Implementation

This document outlines a comprehensive, step-by-step process for cloning a WordPress site into a separate UAT (User Acceptance Testing) environment on the same Apache and MySQL server. It covers:

1. **General Process Overview**: A reusable workflow applicable to any WordPress site.
2. **Detailed Example Implementation**: Commands and operations executed on a local environment (`/blog` → `/newblog`, `wp_blog_db` → `wp_newblog_db`).
3. **Common Issues & Solutions**: Problems encountered and how they were resolved.
4. **Alternative Methods**: Other approaches to achieve the same outcome.
5. **Validation & Proof**: How to verify the clone and demonstrate its success.

---

### 1. General Process Overview

Below is a reusable workflow you can apply to clone any WordPress site, with example commands for each step.

1. **Prepare the Server Environment**
   - Ensure Apache and MySQL are installed and running:
     ```bash
     sudo systemctl status apache2
     sudo systemctl status mysql
     ```
   - Confirm your document root (e.g., `/var/www/html`) and superuser access.

2. **Duplicate WordPress Files**
   - Change into your web root and copy the directory:
     ```bash
     cd /var/www/html
     sudo cp -a <prod-dir> <uat-dir>
     # e.g., sudo cp -a blog newblog
     ```

3. **Create a New Database**
   - Log into MySQL as root and create a new schema:
     ```bash
     sudo mysql
     ```
     ```sql
     CREATE DATABASE <uat_db> CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     CREATE USER '<uat_user>'@'localhost' IDENTIFIED BY '<password>';
     GRANT ALL PRIVILEGES ON <uat_db>.* TO '<uat_user>'@'localhost';
     FLUSH PRIVILEGES;
     EXIT;
     ```

4. **Export Production Data**
   - From the shell (not in `mysql>`), dump the prod database:
     ```bash
     mysqldump --no-tablespaces -u <prod_user> -p <prod_db> > /tmp/prod_dump.sql
     ```

5. **Import into UAT Database**
   - Load that dump into the new database:
     ```bash
     mysql -u <uat_user> -p <uat_db> < /tmp/prod_dump.sql
     ```

6. **Configure the UAT Site**
   - Open `wp-config.php` in the clone directory and update credentials:
     ```php
     define('DB_NAME',     '<uat_db>');
     define('DB_USER',     '<uat_user>');
     define('DB_PASSWORD', '<password>');
     define('DB_HOST',     'localhost');
     ```

7. **Update Site URLs**
   - Use WP-CLI to replace URLs (handles serialized data):
     ```bash
     cd /var/www/html/<uat-dir>
     wp search-replace 'http://<domain>/<prod-dir>' 'http://<domain>/<uat-dir>' --all-tables --precise --recurse-objects
     ```

8. **Adjust File Ownership & Permissions**
   - Determine Apache’s user (e.g., `www-data` or `apache`) and run:
     ```bash
     sudo chown -R <apache_user>:<apache_user> /var/www/html/<uat-dir>
     sudo find /var/www/html/<uat-dir> -type d -exec chmod 755 {} \;
     sudo find /var/www/html/<uat-dir> -type f -exec chmod 644 {} \;
     ```

9. **Verify Apache Configuration**
   - Ensure your VirtualHost or default config allows `.htaccess` overrides:
     ```apache
     <Directory /var/www/html/<uat-dir>>
         AllowOverride All
         Require all granted
     </Directory>
     ```
   - Reload Apache:
     ```bash
     sudo systemctl reload apache2
     ```

10. **Test & Validate**
    - Visit the new site and admin URLs:
      ```bash
      curl -I http://<domain>/<uat-dir>
      curl -I http://<domain>/<uat-dir>/wp-admin
      ```
    - Confirm expected `200 OK` responses and functionality.

---

### 2. Example Implementation: `/blog` → `/newblog`

#### 2.1 File Copy
```bash
cd /var/www/html
# Use sudo if permission denied
auth@shell:~$ sudo cp -a blog newblog
```
- **`cp -a`**: Recursively copies files and preserves attributes (owners, timestamps, symlinks).

#### 2.2 Database Setup
```bash
# Log in as root to MySQL
auth@shell:~$ sudo mysql
```
```sql
CREATE DATABASE wp_newblog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_newblog_db.* TO 'shivraj'@'localhost' IDENTIFIED BY 'YourPassword!';
FLUSH PRIVILEGES;
EXIT;
```
- **`CREATE DATABASE`**: Establishes a new schema for the clone.
- **`GRANT ALL PRIVILEGES`**: Gives the user full control over the new DB.

#### 2.3 Data Export & Import
```bash
# From shell, not inside mysql>
auth@shell:~$ mysqldump --no-tablespaces -u shivraj -p wp_blog_db > /tmp/wp_blog_db.sql
# Enter password when prompted
```
```bash
auth@shell:~$ mysql -u shivraj -p wp_newblog_db < /tmp/wp_blog_db.sql
```
- **`--no-tablespaces`**: Skips tablespace metadata to avoid PROCESS privilege errors.

#### 2.4 Configure wp-config.php
Edit `/var/www/html/newblog/wp-config.php`:
```php
define('DB_NAME', 'wp_newblog_db');
define('DB_USER', 'shivraj');
define('DB_PASSWORD', 'YourPassword!');
define('DB_HOST', 'localhost');
```
- Sets the clone to connect to the new DB.

#### 2.5 URL Replacement
```bash
cd /var/www/html/newblog
wp search-replace 'http://localhost/blog' 'http://localhost/newblog' --all-tables --precise --recurse-objects
```
- **`wp search-replace`**: Updates all occurrences in tables, handling serialized data.

#### 2.6 Permissions & Ownership
```bash
# Determine run user, e.g., www-data or apache
auth@shell:~$ grep -E 'APACHE_RUN_USER' /etc/apache2/envvars
# Suppose it's www-data
auth@shell:~$ sudo chown -R www-data:www-data /var/www/html/newblog
sudo find /var/www/html/newblog -type d -exec chmod 755 {} \;
sudo find /var/www/html/newblog -type f -exec chmod 644 {} \;
```

#### 2.7 Apache Configuration & Reload
Ensure your `<VirtualHost>` allows serving `newblog` (no changes needed if root already allows). Then:
```bash
sudo systemctl reload apache2
```

#### 2.8 Testing
- **Front‑end:** Visit `http://localhost/newblog` and verify the homepage.
- **Dashboard:** Log in at `http://localhost/newblog/wp-admin`.
- Check posts, pages, media, and plugins under the new path.

---

### 3. Issues Encountered & Solutions

| Issue                                          | Cause & Solution                                                                                     |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------|
| `Permission denied` when copying files        | Needed `sudo` to copy files under `/var/www/html`. Solved by using `sudo cp -a`.                      |
| `mysqldump` tablespace error (`PROCESS`)      | Default dump includes tablespace queries needing elevated privileges. Solved with `--no-tablespaces`.  |
| Access denied importing into new DB           | User lacked privileges on `wp_newblog_db`. Fixed via `GRANT ALL PRIVILEGES` in MySQL as root.         |

---

### 4. Alternative Approaches

- **Using `rsync`** instead of `cp`: Faster for incremental syncs (`rsync -a blog/ newblog/`).
- **Database cloning via MySQL `CREATE DATABASE new LIKE old`** and `INSERT INTO new SELECT * FROM old` for small sites.
- **Plugin-based migration**: Tools like **Duplicator** or **All-in-One WP Migration** to export/import packages.

---

### 5. Validation & Proof of Clone

You can demonstrate the successful clone by:

1. **Listing Databases**:
   ```bash
   mysql -u shivraj -p -e "SHOW DATABASES LIKE 'wp_%';"
   ```
   Should show `wp_blog_db` and `wp_newblog_db`.

2. **Curl Requests**:
   ```bash
   curl -I http://localhost/blog | head -n1
   curl -I http://localhost/newblog | head -n1
   ```
   Both should return `HTTP/1.1 200 OK`.

3. **WP-CLI Checks**:
   ```bash
   cd /var/www/html/newblog
   wp option get siteurl
   wp option get home
   ```
   Both should output `http://localhost/newblog`.


---
*End of Document*
