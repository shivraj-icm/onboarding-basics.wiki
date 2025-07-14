<html><head></head><body><h1>Cloning a WordPress Site: General Process and Example Implementation</h1>
<p>This document outlines a comprehensive, step-by-step process for cloning a WordPress site into a separate UAT (User Acceptance Testing) environment on the same Apache and MySQL server. It covers:</p>
<ol>
<li>
<p><strong>General Process Overview</strong>: A reusable workflow applicable to any WordPress site.</p>
</li>
<li>
<p><strong>Detailed Example Implementation</strong>: Commands and operations executed on a local environment (<code inline="">/blog</code> → <code inline="">/newblog</code>, <code inline="">wp_blog_db</code> → <code inline="">wp_newblog_db</code>).</p>
</li>
<li>
<p><strong>Common Issues &amp; Solutions</strong>: Problems encountered and how they were resolved.</p>
</li>
<li>
<p><strong>Alternative Methods</strong>: Other approaches to achieve the same outcome.</p>
</li>
<li>
<p><strong>Validation &amp; Proof</strong>: How to verify the clone and demonstrate its success.</p>
</li>
</ol>
<hr>
<h2>1. General Process Overview</h2>
<p>Below is a reusable workflow you can apply to clone any WordPress site, with example commands for each step.</p>
<h3>1.1 Prepare the Server Environment</h3>
<pre><code class="language-bash">sudo systemctl status apache2
sudo systemctl status mysql
</code></pre>
<hr>
<h3>1.2 Set Up Apache VirtualHost for the UAT Site (on Port 8080)</h3>
<ol>
<li>
<p><strong>Create a new VirtualHost configuration</strong>:</p>
<pre><code class="language-bash">sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/uat-blog.conf
</code></pre>
</li>
<li>
<p>**Edit **``:</p>
<pre><code class="language-bash">sudo nano /etc/apache2/sites-available/uat-blog.conf
</code></pre>
<p>Change contents to:</p>
<pre><code class="language-apache">&lt;VirtualHost *:8080&gt;
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/newblog

    &lt;Directory /var/www/html/newblog&gt;
        AllowOverride All
        Require all granted
    &lt;/Directory&gt;

    ErrorLog ${APACHE_LOG_DIR}/uat-blog-error.log
    CustomLog ${APACHE_LOG_DIR}/uat-blog-access.log combined
&lt;/VirtualHost&gt;
</code></pre>
</li>
<li>
<p><strong>Allow Apache to listen on port 8080</strong>:</p>
<pre><code class="language-bash">echo "Listen 8080" | sudo tee /etc/apache2/ports.conf
</code></pre>
</li>
<li>
<p><strong>Enable the UAT site</strong>:</p>
<pre><code class="language-bash">sudo a2ensite uat-blog.conf
</code></pre>
</li>
<li>
<p><strong>Restart Apache</strong>:</p>
<pre><code class="language-bash">sudo systemctl restart apache2
</code></pre>
</li>
</ol>
<hr>
<h3>1.3 Duplicate WordPress Files</h3>
<pre><code class="language-bash">cd /var/www/html
sudo cp -a blog newblog
</code></pre>
<h3>1.4 Create a New Database</h3>
<pre><code class="language-bash">sudo mysql
</code></pre>
<pre><code class="language-sql">CREATE DATABASE wp_newblog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_newblog_db.* TO 'shivraj'@'localhost' IDENTIFIED BY 'YourPassword!';
FLUSH PRIVILEGES;
EXIT;
</code></pre>
<h3>1.5 Export Production Data</h3>
<pre><code class="language-bash">mysqldump --no-tablespaces -u shivraj -p wp_blog_db &gt; /tmp/wp_blog_db.sql
</code></pre>
<h3>1.6 Rename Table Prefix in Dump</h3>
<p>Before importing, replace the <code inline="">wp_</code> prefix with <code inline="">wp_uat_</code> in the SQL dump:</p>
<pre><code class="language-bash">sed 's/\bwp_/wp_uat_/g' /tmp/wp_blog_db.sql &gt; /tmp/wp_uat_db.sql
</code></pre>
<h3>1.7 Import into UAT Database</h3>
<pre><code class="language-bash">mysql -u shivraj -p wp_newblog_db &lt; /tmp/wp_uat_db.sql
</code></pre>
<h3>1.8 Configure the UAT Site</h3>
<p>Edit <code inline="">/var/www/html/newblog/wp-config.php</code>:</p>
<pre><code class="language-php">define('DB_NAME', 'wp_newblog_db');
define('DB_USER', 'shivraj');
define('DB_PASSWORD', 'YourPassword!');
define('DB_HOST', 'localhost');
$table_prefix = 'wp_uat_';
</code></pre>
<h3>1.9 Update Site URLs</h3>
<pre><code class="language-bash">cd /var/www/html/newblog
wp search-replace 'http://localhost/blog' 'http://localhost:8080' --all-tables --precise --recurse-objects
</code></pre>
<blockquote>
<p>The <code inline="">--all-tables</code> flag will automatically pick up the new <code inline="">wp_uat_</code> prefixed tables.</p>
</blockquote>
<h3>1.10 Adjust File Ownership &amp; Permissions</h3>
<pre><code class="language-bash">sudo chown -R www-data:www-data /var/www/html/newblog
sudo find /var/www/html/newblog -type d -exec chmod 755 {} \;
sudo find /var/www/html/newblog -type f -exec chmod 644 {} \;
</code></pre>
<h3>1.11 Test &amp; Validate</h3>
<pre><code class="language-bash">curl -I http://localhost/blog
curl -I http://localhost:8080
</code></pre>
<p>Confirm that the UAT site responds correctly on port 8080.</p>
<hr>
<h2>2. Example Implementation: <code inline="">/blog</code> → <code inline="">/newblog</code></h2>
<h3>2.0 Apache VirtualHost Setup (Port 8080)</h3>
<pre><code class="language-bash">sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/uat-blog.conf
sudo nano /etc/apache2/sites-available/uat-blog.conf
</code></pre>
<p>Apache config:</p>
<pre><code class="language-apache">&lt;VirtualHost *:8080&gt;
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/newblog

    &lt;Directory /var/www/html/newblog&gt;
        AllowOverride All
        Require all granted
    &lt;/Directory&gt;

    ErrorLog ${APACHE_LOG_DIR}/uat-blog-error.log
    CustomLog ${APACHE_LOG_DIR}/uat-blog-access.log combined
&lt;/VirtualHost&gt;
</code></pre>
<pre><code class="language-bash">echo "Listen 8080" | sudo tee /etc/apache2/ports.conf
sudo a2ensite uat-blog.conf
sudo systemctl restart apache2
</code></pre>
<h3>2.1 File Copy</h3>
<pre><code class="language-bash">cd /var/www/html
sudo cp -a blog newblog
</code></pre>
<h3>2.2 Database Setup</h3>
<pre><code class="language-bash">sudo mysql
</code></pre>
<pre><code class="language-sql">CREATE DATABASE wp_newblog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON wp_newblog_db.* TO 'shivraj'@'localhost' IDENTIFIED BY 'YourPassword!';
FLUSH PRIVILEGES;
EXIT;
</code></pre>
<h3>2.3 Data Export &amp; Prefix Rename</h3>
<pre><code class="language-bash">mysqldump --no-tablespaces -u shivraj -p wp_blog_db &gt; /tmp/wp_blog_db.sql
sed 's/\bwp_/wp_uat_/g' /tmp/wp_blog_db.sql &gt; /tmp/wp_uat_db.sql
</code></pre>
<h3>2.4 Import Modified Dump</h3>
<pre><code class="language-bash">mysql -u shivraj -p wp_newblog_db &lt; /tmp/wp_uat_db.sql
</code></pre>
<h3>2.5 Configure <code inline="">wp-config.php</code></h3>
<pre><code class="language-php">define('DB_NAME', 'wp_newblog_db');
define('DB_USER', 'shivraj');
define('DB_PASSWORD', 'YourPassword!');
define('DB_HOST', 'localhost');
$table_prefix = 'wp_uat_';
</code></pre>
<h3>2.6 URL Replacement</h3>
<pre><code class="language-bash">cd /var/www/html/newblog
wp search-replace 'http://localhost/blog' 'http://localhost:8080' --all-tables --precise --recurse-objects
</code></pre>
<h3>2.7 Permissions &amp; Ownership</h3>
<pre><code class="language-bash">sudo chown -R www-data:www-data /var/www/html/newblog
sudo find /var/www/html/newblog -type d -exec chmod 755 {} \;
sudo find /var/www/html/newblog -type f -exec chmod 644 {} \;
</code></pre>
<h3>2.8 Confirm Renamed Tables</h3>
<pre><code class="language-bash">mysql -u shivraj -p -D wp_newblog_db -e "SHOW TABLES LIKE 'wp_uat_%';"
</code></pre>
<p>You should see:</p>
<pre><code>wp_uat_posts
wp_uat_users
wp_uat_options
...
</code></pre>
<h3>2.9 Testing</h3>
<pre><code class="language-bash">curl -I http://localhost/blog
curl -I http://localhost:8080
</code></pre>
<hr>
<h2>3. Issues Encountered &amp; Solutions</h2>

Issue | Solution
-- | --
Permission denied during copy | Use sudo cp -a
mysqldump tablespace error | Use --no-tablespaces flag
Import access denied | Use GRANT ALL PRIVILEGES in MySQL
UAT site not loading on port 8080 | Update ports.conf and add VirtualHost for port 8080


<hr>
<h2>4. Alternative Approaches</h2>
<ul>
<li>
<p><code inline="">rsync</code> for faster directory syncs</p>
</li>
<li>
<p>MySQL <code inline="">CREATE DATABASE new LIKE old</code></p>
</li>
<li>
<p>WP migration plugins (e.g. Duplicator, All-in-One WP Migration)</p>
</li>
</ul>
<hr>
<h2>5. Validation &amp; Proof of Clone</h2>
<pre><code class="language-bash">mysql -u shivraj -p -e "SHOW DATABASES LIKE 'wp_%';"
curl -I http://localhost/blog
curl -I http://localhost:8080

cd /var/www/html/newblog
wp option get siteurl
wp option get home
</code></pre>
<p>All outputs should reflect the UAT site running independently on port 8080.</p></body></html>



### Resources

[apachhe related details ](https://chat.qwen.ai/s/4fa29ce2-0153-4540-9a61-b269e1e6acd1?fev=0.0.134)