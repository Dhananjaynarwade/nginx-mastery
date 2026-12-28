# **🚀  Section 1: Introduction to NGINX**

## 🎯 Learning Objectives

- What is NGINX?
- NGINX (pronounced "Engine X") is an open-source,
high-performance web server written in C
- A web server is a computer or program that stores website files (like pages, images, and videos) and sends them to your browser when you ask for them.
- In simple words, NGINX receives requests from users and decides how to handle them.
- A reverse proxy acts as a middleman between users and backend servers, forwarding requests and returning responses while hiding backend server details.
## 💡 1. Why Do DevOps Engineers Use NGINX?

NGINX helps DevOps engineers manage application traffic,
improve performance and simplify application deployment.

| Feature | Description |
|---------|-------------|
| 🌐 Web Server | Serves static files such as HTML, CSS, JavaScript and images. |
| 🔄 Reverse Proxy | Receives client requests and forwards them to backend servers. |
| ⚖️ Load Balancer | Distributes incoming traffic across multiple backend servers. |
| 🔐 SSL/TLS Termination | Handles HTTPS encryption and decryption. |
| 💾 Caching | Stores reusable responses to reduce backend workload. |
| 🛡️ Security | Supports rate limiting, access control and request filtering. |

---

## ⚙️ 2. How Does NGINX Work?

NGINX follows an **event-driven, asynchronous and non-blocking architecture**
that allows it to handle multiple connections efficiently.

NGINX mainly consists of two types of processes:

### 🔹 Master Process

- Reads and validates configuration files.
- Creates and manages worker processes.
- Coordinates configuration reloads.

### 🔹 Worker Processes

- Handle incoming client connections.
- Process HTTP and HTTPS requests.
- Serve static content.
- Forward requests to backend servers.
- Handle multiple connections using an event loop.

### Request Flow

```mermaid
flowchart TD
    A[Client / Browser] --> B[NGINX Worker Process]
    B --> C{Request Type}
    C -->|Static Content| D[HTML, CSS, JS, Images]
    C -->|Dynamic Content| E[Backend Application]
    D --> F[Response to Client]
    E --> B
    B --> F
```

---

## ⚖️ 3. Apache vs NGINX

Apache and NGINX are both open-source web servers
used to host websites and applications.

| Feature | Apache HTTPD | NGINX |
|---------|--------------|-------|
| Written In | C | C |
| Initial Release | 1995 | 2004 |
| Architecture | Process, thread or event-based | Event-driven |
| Memory Usage | Can be higher under heavy traffic | Generally efficient |
| Static Content | Good performance | Highly efficient |
| Dynamic Content | Can process through modules | Forwards to external applications |
| Reverse Proxy | Supported | Supported |
| Load Balancing | Supported | Supported |
| .htaccess | Supported | Not supported |
| Ubuntu Configuration File | /etc/apache2/apache2.conf | /etc/nginx/nginx.conf |

> **Note:** Modern Apache also supports an event-based
> processing model called Event MPM.

---

## 🏗️ 4. Thread-Based vs Event-Driven Architecture

### 🔹 Thread-Based Architecture (Traditional Apache Worker Model)

In a thread-based architecture, each active request is
handled by a separate worker thread.

- Each active request occupies a thread.
- A thread may remain occupied while waiting for a response.
- More active threads generally require more memory.
- Requests may need to wait when all threads are busy.

```mermaid
flowchart LR
    A[Request 1] --> D[Thread 1]
    B[Request 2] --> E[Thread 2]
    C[Request 3] --> F[Thread 3]
    D --> G[Web Server Response]
    E --> G
    F --> G
```

**Real-Life Example:** A restaurant where each waiter
serves one customer at a time.

### 🔹 Event-Driven Architecture (NGINX)

In an event-driven architecture, a single worker process
can manage multiple connections using an event loop.

- Handles multiple connections concurrently.
- Uses non-blocking network operations.
- Processes other requests while waiting for network data.
- Uses memory efficiently under high concurrency.

```mermaid
flowchart TD
    A[Request 1] --> D[NGINX Worker]
    B[Request 2] --> D
    C[Request 3] --> D
    D --> E[Event Loop]
    E --> F[Process Ready Events]
    F --> E
    F --> G[Send Responses]
```

**Real-Life Example:** A single waiter takes orders from
multiple customers while their food is being prepared.

### Key Differences

| Thread-Based | Event-Driven |
|--------------|--------------|
| One thread per active request | One worker manages multiple connections |
| Thread may wait for I/O | Worker processes other ready events |
| More thread overhead | Less thread overhead |
| Limited by available threads | Efficient under high concurrency |

---

## 🛠️ 5. Installation of NGINX on Ubuntu EC2

### Prerequisites

- AWS EC2 instance running Ubuntu.
- SSH access to the instance.
- User with sudo privileges.
- Internet connectivity.

### Step 1 — Update Package Information

```bash
sudo apt update
```

Updates the local package index with the latest
available package information.

### Step 2 — Install NGINX

```bash
sudo apt install nginx -y
```

| Command | Meaning |
|---------|---------|
| sudo | Execute with administrator privileges |
| apt | Advanced Package Tool |
| install | Install a package |
| nginx | Package name |
| -y | Automatically confirm installation |

### Step 3 — Check NGINX Service Status

```bash
sudo systemctl status nginx
```

Expected output:

```text
Active: active (running)
```

Press `q` to exit the status screen.

### Step 4 — Check NGINX Version

```bash
nginx -v
```

Displays the installed NGINX version.

### Step 5 — Validate NGINX Configuration

```bash
sudo nginx -t
```

Expected output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Step 6 — Test NGINX Locally

```bash
curl -I http://localhost
```

Expected HTTP status:

```text
HTTP/1.1 200 OK
```

### Step 7 — Configure AWS Security Group

Configure the required inbound rules for your EC2 instance.

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 for public websites |
| HTTPS | TCP | 443 | 0.0.0.0/0 after configuring HTTPS |

For a private learning lab, restrict HTTP and HTTPS
access to your own public IP whenever possible.

### Step 8 — Access NGINX Through a Browser

Open your browser and enter:

```text
http://<EC2-PUBLIC-IP>
```

You should see the default **Welcome to nginx!** page.

---

## 💻 6. Basic NGINX Commands

| Command | Description |
|---------|-------------|
| `sudo systemctl start nginx` | Start NGINX |
| `sudo systemctl stop nginx` | Stop NGINX |
| `sudo systemctl restart nginx` | Stop and start NGINX |
| `sudo systemctl reload nginx` | Apply configuration changes gracefully |
| `sudo systemctl status nginx` | Check service status |
| `sudo systemctl enable nginx` | Enable automatic startup on boot |
| `sudo systemctl disable nginx` | Disable automatic startup on boot |
| `nginx -v` | Check installed version |
| `nginx -V` | Display version and build information |
| `sudo nginx -t` | Test configuration |
| `sudo nginx -T` | Test and display configuration |
| `ps -ef \| grep nginx` | Display NGINX processes |
| `sudo ss -ltnp` | Display listening TCP ports |

### Restart vs Reload

| Restart | Reload |
|---------|--------|
| Stops and starts the service | Gracefully applies configuration changes |
| May interrupt active connections | Allows existing connections to finish |
| Recreates service processes | Starts new workers and retires old workers |

### DevOps Best Practice

Always validate the configuration before reloading NGINX.

```bash
sudo nginx -t && sudo systemctl reload nginx
```

The `&&` operator executes the second command only
when the first command succeeds.

---

## 📁 7. Important NGINX Files and Directories

| File / Directory | Purpose |
|------------------|---------|
| `/etc/nginx/` | Main configuration directory |
| `/etc/nginx/nginx.conf` | Main configuration file |
| `/etc/nginx/sites-available/` | Available website configurations |
| `/etc/nginx/sites-enabled/` | Enabled website configurations |
| `/etc/nginx/conf.d/` | Additional configuration files |
| `/var/www/html/` | Default website root directory |
| `/var/log/nginx/access.log` | Client request logs |
| `/var/log/nginx/error.log` | Error logs |
| `/run/nginx.pid` | Master process ID file |

These are common paths for Ubuntu package installations.

---

## 🎓 8. Interview Questions and Answers

### Q1. What is NGINX?

NGINX is an open-source, high-performance web server
that also functions as a reverse proxy, load balancer
and HTTP cache.

### Q2. Which programming language is NGINX written in?

NGINX is written in C.

### Q3. Why is NGINX efficient under high traffic?

Because it uses an event-driven, asynchronous and
non-blocking architecture to manage multiple connections
with limited worker processes.

### Q4. What is the difference between master and worker processes?

The master process manages configuration and worker
processes, while worker processes handle client requests.

### Q5. What is a reverse proxy?

A reverse proxy acts as an intermediary between clients
and backend servers, forwarding requests and returning responses.

### Q6. What are the default HTTP and HTTPS ports?

- HTTP — Port 80
- HTTPS — Port 443

### Q7. How do you check whether NGINX is running?

```bash
sudo systemctl status nginx
```

### Q8. How do you validate the NGINX configuration?

```bash
sudo nginx -t
```

### Q9. What is the difference between restart and reload?

Restart stops and starts the service, while reload
applies configuration changes gracefully.

### Q10. What is an event loop?

An event loop continuously checks for ready events
and processes them without unnecessarily blocking
other connections.

---

## 📌 Key Takeaways

- NGINX is written in C.
- NGINX follows an event-driven architecture.
- Master processes manage worker processes.
- Worker processes handle client connections.
- NGINX supports reverse proxy and load balancing.
- HTTP uses port 80 and HTTPS uses port 443 by default.
- Always test configuration before reloading.
- Logs are essential for troubleshooting.

---

[⬅️ Back to README](./README.md) | [Next: NGINX Architecture ➡️](./02-nginx-architecture.md)
