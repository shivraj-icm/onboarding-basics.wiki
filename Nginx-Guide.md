# NGINX Reference Guide

> A comprehensive reference for NGINX configuration, directives, and practical tasks.

---

## 1. Introduction to NGINX

**NGINX** is a versatile open‑source server software that excels at handling high volumes of web traffic with minimal resource consumption. It can function as an HTTP server, a reverse proxy, an IMAP/POP3 proxy, and a load balancer. Unlike traditional process‑based servers, NGINX uses an **asynchronous, event‑driven architecture**, which allows a small number of worker processes to handle thousands of simultaneous connections efficiently.

When you launch NGINX, the **master process** reads the configuration files and manages **worker processes**. Each worker process handles client connections and executes the tasks defined by your configuration. This division of labor enables NGINX to restart or reload configurations without dropping existing connections.

### Key Terminologies

Below are foundational terms and concepts you’ll encounter when working with NGINX:

- **Web Server**: A software application that listens for HTTP requests from clients (usually browsers) and serves back content such as HTML pages, images, and other static files. NGINX excels as a high-performance web server due to its event-driven design.

- **Reverse Proxy**: A server that sits between client devices and one or more backend servers. It receives client requests, forwards them to the appropriate backend (e.g., application servers), and then returns the server’s response to the client. NGINX reverse proxying adds benefits like load distribution, security, and SSL termination.

- **Forward Proxy**: A proxy server that sits between client applications and the Internet, forwarding outbound requests on behalf of clients. Unlike a reverse proxy, clients explicitly configure a forward proxy in their applications or browsers to filter or cache requests.

- **Load Balancing**: The process of distributing incoming network traffic across multiple backend servers to optimize resource use, maximize throughput, reduce latency, and ensure high availability. NGINX supports several load‑balancing algorithms (round‑robin, least‑connections, IP hash) to suit different needs.

- **Context**: A **block** in the NGINX configuration that groups related directives. Contexts determine where directives are valid and how they are inherited. For example:
  - The **`main`** context sets global parameters (worker processes, user).
  - The **`events`** context configures connection handling (worker_connections).
  - The **`http`** context wraps all HTTP‑related settings, including MIME types and logging.
  - Nested inside `http` are **`server`** contexts (each representing a virtual host) and **`location`** contexts (rules for processing specific request URIs).
  Contexts exist so NGINX can apply settings hierarchically, allowing defaults to be overridden at more specific levels without duplicating configuration.

- **Directive**: A **single configuration statement** that defines a behavior, parameter, or value within a specific context. Every directive ends with a semicolon (`;`). Directives tell NGINX exactly what to do, such as setting timeouts, defining server names, or including additional files. For instance:
  ```nginx
  worker_processes auto;      # In main context: set worker count
  worker_connections 1024;    # In events context: max simultaneous connections per worker
  listen 80;                  # In server context: bind to port 80
  location /static/ { ... }   # In server context: define request handling for /static/
  ```
  Directives exist to make NGINX’s behavior **explicit** and **configurable** at each level, from global settings down to individual request handling rules.


- **Worker Connections**: The maximum number of simultaneous connections a single worker process can handle. Controlled in the `events { worker_connections ... }` context.

- **Master Process**: The parent NGINX process responsible for reading configuration files, spawning worker processes, and performing reloads or graceful shutdowns without dropping connections.

- **Worker Processes**: Child processes that handle client I/O and request processing. Typically set equal to the number of CPU cores to maximize parallelism.

- **Virtual Host (Server Block)**: A named server configuration that allows NGINX to handle requests for multiple domains or IP addresses on a single machine. Defined in the `server {}` context.

- **SSL/TLS Termination**: Decrypting incoming HTTPS traffic at the proxy (NGINX) level before passing unencrypted HTTP to backend servers. Offloading SSL/TLS improves performance and centralizes certificate management.

---

## 2. Installing and Starting NGINX on Ubuntu

Before using NGINX, you must install it and ensure the service runs automatically on system boot. Follow these steps:

1. **Update the package index**:
   ```bash
   sudo apt update
   ```
   This command fetches the latest list of available packages, ensuring you install the most recent version of NGINX and its dependencies.

2. **Install NGINX**:
   ```bash
   sudo apt install nginx -y
   ```
   Adding `-y` automatically confirms installation prompts. This step installs the NGINX master and worker processes, default configuration files, and helpful management utilities.

3. **Start and enable the NGINX service**:
   ```bash
   sudo systemctl start nginx
   sudo systemctl enable nginx
   ```
   - `start` launches NGINX immediately.
   - `enable` configures your system to start NGINX automatically at boot.

4. **Verify service status**:
   ```bash
   sudo systemctl status nginx
   ```
   This displays whether NGINX is active (running) and provides recent log entries. A green "active (running)" status means your server is ready to serve HTTP requests.

> **Note**: By default, NGINX serves files from `/var/www/html`. You can confirm this by visiting `http://<server_ip>/` in your browser. A default welcome page indicates a successful installation.

---

## 3. The Main Configuration File (`nginx.conf`)

NGINX’s behavior is governed by the file located at `/etc/nginx/nginx.conf`. This file uses a hierarchical structure consisting of multiple contexts and directives.

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout 65;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

- **`user www-data;`**: Specifies the system user and group under which worker processes run. Running workers as a non‑root user enhances security.
- **`worker_processes auto;`**: Automatically sets the number of worker processes to match CPU cores.
- **`pid /run/nginx.pid;`**: Stores the master process ID, useful for service management.

### 3.1 Contexts and Their Roles

| Context      | Purpose                                                                                   |
|--------------|-------------------------------------------------------------------------------------------|
| **Main**     | The top‑level context where global settings (user, worker processes) are defined.         |
| **Events**   | Specifies how NGINX should handle connections globally, such as maximum file descriptors. |
| **HTTP**     | Wraps all HTTP server configurations, including MIME types, logging, and virtual hosts.  |
| **Server**   | Defines a virtual host: listening sockets, server names, SSL certificates, and more.     |
| **Location** | Handles routing rules for specific URL patterns within a server block.                   |

---

## 4. MIME Types (`mime.types`)

The file `/etc/nginx/mime.types` maps file extensions to their appropriate MIME types, ensuring browsers interpret content correctly.

```nginx
# Core mappings
text/html                             html htm;
application/javascript                js;
image/jpeg                            jpg jpeg;
```

By including this file in the `http {}` block (`include /etc/nginx/mime.types;`), you enable automatic detection of content types for common file extensions, which is essential for serving static assets like HTML, CSS, JavaScript, and images.

---

## 5. Detailed Breakdown of the `location` Block

Within a `server` context, **`location`** blocks determine how NGINX processes requests matching specific URI patterns. This is the core of request routing.

```nginx
server {
    listen 80;
    server_name example.com;

    location /images/ {
        root /var/www/assets;
    }
}
```

In this snippet:
- **`listen 80;`**: Tells NGINX to accept connections on port 80 (standard HTTP).
- **`server_name example.com;`**: Matches requests to `example.com`.
- **`location /images/ { ... }`**: Routes any request starting with `/images/` to the specified handler.

### 5.1 URI Matching Mechanisms

1. **Prefix match** (default, no modifier):
   - Matches URIs that begin with the specified string.
   - NGINX checks these in order and selects the first that matches.
2. **Exact match** (`=`):
   - `location = /favicon.ico { ... }` only matches exactly `/favicon.ico`, nothing more or less.
3. **Case‑sensitive regex** (`~`):
   - `location ~ \.php$ { ... }` uses a regular expression to match `.php` files exactly.
4. **Case‑insensitive regex** (`~*`):
   - `location ~* \.(jpg|png)$ { ... }` matches `.jpg` or `.png` regardless of case.
5. **Longest prefix** (`^~`):
   - Skips regex checks if this prefix matches, speeding up evaluation for common paths.

### 5.2 Serving Files: `root` vs. `alias`

- **`root`**: Takes the request URI and appends it to the specified filesystem path.
  ```nginx
  location /static/ {
      root /var/www/html;
  }
  # Request: /static/js/app.js  →  File: /var/www/html/static/js/app.js
  ```

- **`alias`**: Replaces the location prefix entirely with the specified path.
  ```nginx
  location /static/ {
      alias /var/www/assets/;
  }
  # Request: /static/js/app.js  →  File: /var/www/assets/js/app.js
  ```

### 5.3 Fallbacks with `try_files`

The `try_files` directive checks multiple paths in order and serves the first it finds. If none exist, it returns a fallback (error or internal redirect).

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

- **`$uri`**: The exact request path.
- **`$uri/`**: The same path treated as a directory.
- **`/index.html`**: A default fallback, often used for single‑page applications.


---

## 6. Using Regular Expressions in `location`

When you need pattern matching beyond simple prefixes, regular expressions offer flexibility.

- **Case‑sensitive** (`~`):
  ```nginx
  location ~ \.php$ {
      fastcgi_pass unix:/run/php/php7.4-fpm.sock;
  }
  ```
  This matches any URI ending in `.php` exactly, then forwards the request to a PHP‑FPM socket.

- **Case‑insensitive** (`~*`):
  ```nginx
  location ~* \.(jpg|jpeg|png|gif)$ {
      expires 30d;
  }
  ```
  Matches common image extensions regardless of case and sets a 30‑day client‑side cache expiration.

**Why use regex?** Regex blocks let you group conditions, extract variables, and handle complex routing scenarios in a single location block.

---

## 7. Redirects and Rewrites

### 7.1 Simple Redirects with `return`

Use `return` for straightforward HTTP redirects. It’s efficient because it does not involve URI re‑evaluation.

```nginx
server {
    listen 80;
    server_name old.example.com;

    return 301 http://new.example.com$request_uri;
}
```

- **`301`** indicates a permanent redirect, informing clients and search engines that the resource has moved permanently.
- **`$request_uri`** appends the original path and query string to the new domain.

### 7.2 Rewriting URIs with `rewrite`

When you need to alter URIs internally or direct them to specific scripts, `rewrite` uses regex and flags.

```nginx
location /users/ {
    rewrite ^/users/(.*)$ /user_profile.php?user=$1 last;
}
```

- **`^/users/(.*)$`**: Captures anything after `/users/`.
- **`$1`**: Represents the first captured group.
- **`last`**: Stops processing this block and begins a new location search with the rewritten URI.

Other flags include `break` (end rewrite processing), `redirect` (temporary redirect), and `permanent` (301 redirect).

---

## 8. Setting Up Load Balancing

NGINX can distribute incoming requests across multiple backend servers, improving availability and performance.

```nginx
upstream backend {
    server 10.0.0.1;
    server 10.0.0.2;
    #server 10.0.0.3 backup;
}

server {
    listen 80;
    server_name lb.example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

- **`upstream backend { ... }`**: Defines a pool of backend servers.
- **`proxy_pass`**: Forwards requests to the upstream group.
- Commenting out a server and marking it `backup` makes it active only when primary servers are down.

### 8.1 Load Balancing Algorithms

- **round-robin** (default): Sequentially cycles through servers, distributing load evenly.
- **least_conn**: Sends each new request to the server with the fewest active connections.
- **ip_hash**: Uses client IPs to maintain session affinity, sending repeat visits from the same IP to the same server.

Choose the method that best matches your application’s needs—sticky sessions, connection patterns, etc.

---

## 9. Example Tasks and Walkthroughs

Below are practical exercises to cement your understanding. Each walkthrough explains not just the commands, but why they matter.

### Task 1: Serve a Static Site from `/data/www`

1. **Create the directory structure**:
   ```bash
   sudo mkdir -p /data/www/html
   sudo chown -R www-data:www-data /data/www/html
   ```
   - `mkdir -p` ensures parent directories are created.
   - `chown -R` assigns ownership to the `www-data` user and group, which NGINX uses by default.

2. **Place your HTML content** in `/data/www/html/index.html`. This will be the page NGINX serves.

3. **Write the server block**:
   ```nginx
   server {
       listen 80;
       server_name static.example.com;

       location / {
           root /data/www/html;
           try_files $uri $uri/ =404;
       }
   }
   ```
   - **`root`** points to your content directory.
   - **`try_files`** serves the file if it exists, attempts a directory if not, or returns a 404 error otherwise.

4. **Test and reload NGINX**:
   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```
   - `nginx -t` checks syntax and configuration validity.
   - `reload` applies changes without dropping active connections.


### Task 2: Regex-Based Routing for an API

**Goal**: Forward all requests under `/api/v1/` to a local Node.js server.

```nginx
server {
    listen 80;
    server_name api.example.com;

    location ~* ^/api/v1/(.*)$ {
        proxy_pass http://127.0.0.1:3000/$1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- **`~*`**: Enables case-insensitive regex matching.
- **`^/api/v1/(.*)$`**: Captures the remaining path after `/api/v1/`.
- **`proxy_set_header`**: Forwards the original Host header and client IP—essential for logging and backend logic.


### Task 3: Redirect HTTP to HTTPS

To enforce secure connections, redirect all HTTP requests to HTTPS:

```nginx
server {
    listen 80;
    server_name secure.example.com;
    return 301 https://$host$request_uri;
}
```

This rule tells clients and search engines that your HTTPS endpoint is the only valid URL.


### Task 4: Configure a Basic Load Balancer

Combine upstreams and proxying to distribute real traffic:

```nginx
upstream appservers {
    least_conn;
    server 10.0.0.10;
    server 10.0.0.11;
}

server {
    listen 80;
    server_name lb.example.com;

    location / {
        proxy_pass http://appservers;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- **`least_conn`**: Directs new connections to the server with the fewest active sessions.
- **`proxy_set_header X-Real-IP`**: Ensures your application logs and logic see the actual client IP rather than the load balancer’s IP.

---

## 10. Conclusion and Further Reading

By studying each directive’s purpose and practicing with real tasks, you’ll gain confidence managing NGINX. Always test changes (`nginx -t`) and reload gracefully to avoid downtime.

- **Official Documentation**: <https://nginx.org/en/docs/>
- **Community Tutorials**: DigitalOcean, the NGINX blog, and various well‑maintained GitHub repositories.
- **Monitoring**: Enable the `stub_status` module or integrate with Prometheus exporters for real‑time insights.

> NGINX is both powerful and flexible—keep exploring edge cases and advanced features to master its full potential.
