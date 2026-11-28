<div align="center">

# Apache HTTPD
### Static Website Hosting & Public Access Using Ngrok

**A Hands-on Linux System Administration Project**

*Deploy, harden, and publicly expose a static web application on RHEL-based Linux using Apache HTTPD, SELinux, firewalld, and ngrok tunneling.*

<p>
  <img src="https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge" alt="Status" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License" />
  </a>
  <img src="https://img.shields.io/badge/Version-v1.0.0-informational?style=for-the-badge" alt="Version" />
  <a href="#screenshots--demonstration">
    <img src="https://img.shields.io/badge/Live%20Demo-Screenshots%20%26%20Preview-purple?style=for-the-badge&logo=ngrok&logoColor=white" alt="Live Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Linux-RHEL%20%7C%20CentOS%20%7C%20Fedora-black?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Web%20Server-Apache%20HTTPD-red?style=flat-square&logo=apache&logoColor=white" alt="Apache HTTPD" />
  <img src="https://img.shields.io/badge/Website-HTML5%20%7C%20CSS3%20%7C%20JavaScript-orange?style=flat-square" alt="Website Stack" />
  <img src="https://img.shields.io/badge/Security-SELinux%20%7C%20firewalld-blue?style=flat-square" alt="Security" />
  <img src="https://img.shields.io/badge/Tunneling-ngrok-purple?style=flat-square&logo=ngrok&logoColor=white" alt="Ngrok" />
  <img src="https://img.shields.io/badge/Project-Linux%20Administration-success?style=flat-square" alt="Project" />
</p>

<p><b>Install. Configure. Secure. Host. Expose.</b></p>

<br />

<!-- Replace screenshots/ngrok-public-access.png with screenshots/httpd-ngrok-demo.gif once you record a demo GIF -->
<img src="screenshots/ngrok-public-access.png" alt="Apache HTTPD & Ngrok Public Access Demo" width="85%" />

<br /><br />

<p>
  <a href="#overview">Overview</a> •
  <a href="#technology-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#implementation">Implementation</a> •
  <a href="#screenshots--demonstration">Screenshots</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#roadmap--future-improvements">Roadmap</a>
</p>

</div>

---

## Overview

This project demonstrates the deployment and configuration of an **Apache HTTPD web server** on RHEL-based Linux distributions, including RHEL, CentOS Stream, and Fedora.

The lab brings together practical Linux System Administration concepts: Apache service management, custom listening ports, website deployment, `DocumentRoot`, Linux permissions, SELinux, firewalld, HTTP troubleshooting, and public access through **ngrok tunneling**.

The practical deployment uses a prepared static website called **Northstar**. Its HTML, CSS, JavaScript, and assets are deployed under `/var/www/html`, and Apache serves the website on TCP port `8080`. Ngrok forwards public HTTPS requests to the local Apache service.

### Key Features & What I Built

- **Apache HTTPD Service Lifecycle:** Installed, started, enabled, and verified Apache HTTPD.
- **Static Website Deployment:** Deployed an existing responsive static website (Northstar).
- **Custom Port Binding:** Configured Apache to listen on TCP port `8080`.
- **Directory & DocumentRoot Access Control:** Configured `DocumentRoot` and the matching `<Directory>` access block.
- **Configuration & Virtual Host Exploration:** Explored Apache configuration files and Virtual Hosts.
- **Least-Privilege Permissions:** Set appropriate Linux file and directory permissions.
- **SELinux Policy Enforcement:** Applied and verified SELinux file contexts.
- **Host Firewall Configuration:** Allowed local network access through firewalld.
- **Ngrok Agent Setup:** Installed and authenticated the ngrok agent.
- **Public HTTPS Exposure:** Created a public HTTPS tunnel to the locally hosted website.

---

## Technology Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=linux,redhat,html,css,js,bash)](https://skillicons.dev)

</div>

<br />

| Technology | Purpose |
|---|---|
| RHEL / CentOS Stream / Fedora | Linux server environment |
| Apache HTTPD | Web server |
| HTML5 | Website structure |
| CSS3 | Website styling and responsive design |
| JavaScript | Browser-side interactivity |
| DNF | Package management |
| systemd | Service management |
| SELinux | Mandatory access control |
| firewalld | Firewall management |
| ngrok | Public internet tunneling |
| `curl` | HTTP request testing |

---

## Architecture

### 1. Local Network Access

A client on the local network connects to the Linux server on port `8080`. Firewalld permits the traffic, Apache handles the HTTP request, and the website files are served from the configured `DocumentRoot`.

<div align="center">
  <img src="assets/diagrams/local-network-flow.svg" alt="Local Network Access Animated Architecture Diagram" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart TD
    A["Client Browser"] -->|"HTTP :8080"| B["Linux Server"]
    B --> C{"firewalld"}
    C -->|"Allow 8080/tcp"| D["Apache HTTPD"]
    D --> E["SELinux Access Control"]
    E --> F["DocumentRoot: /var/www/html"]
    F --> G["Northstar Static Website"]
    G -->|"HTML / CSS / JavaScript / Assets"| A
```

</details>

### 2. Public Internet Access Using Ngrok

The ngrok agent opens an outbound connection to ngrok's cloud service. External visitors connect to the generated public HTTPS URL; ngrok forwards their requests through the tunnel to Apache on the Linux machine's local port `8080`.

<div align="center">
  <img src="assets/diagrams/ngrok-public-flow.svg" alt="Public Internet Access Using Ngrok Animated Architecture Diagram" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart TD
    A["Remote User / Browser"] -->|"HTTPS Request"| B["Public Ngrok HTTPS URL"]
    B --> C["Ngrok Cloud Infrastructure"]
    C -->|"Secure outbound tunnel"| D["Ngrok Agent"]
    D -->|"Forward to localhost:8080"| E["Apache HTTPD :8080"]
    E --> F["DocumentRoot: /var/www/html"]
    F --> G["Northstar Static Website"]
    G --> E --> D --> C --> B --> A
```

</details>

> **Security note:** The public tunnel makes the local website reachable from the internet. Only expose services that are safe to make public, and do not publish ngrok authentication tokens.

### 3. End-to-End Implementation Workflow

<div align="center">
  <img src="assets/diagrams/implementation-workflow.svg" alt="End-to-End Implementation Workflow Animated Diagram" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart TD
    A(["Start"]) --> B["Prepare Linux Environment"]
    B --> C["Install Apache HTTPD"]
    C --> D["Start and Enable HTTPD"]
    D --> E["Configure Listen 8080"]
    E --> F["Deploy Northstar Website"]
    F --> G["Configure DocumentRoot and Directory Access"]
    G --> H["Set File Permissions"]
    H --> I["Verify SELinux Contexts"]
    I --> J["Configure firewalld for 8080/tcp"]
    J --> K["Validate and Test Locally"]
    K --> L["Install and Authenticate ngrok"]
    L --> M["Start ngrok http 8080"]
    M --> N["Test Public HTTPS Access"]
    N --> O(["Lab Completed"])
```

</details>

---

## Repository Structure

```text
httpd-server/
├── README.md
├── assets/
│   └── diagrams/
│       ├── local-network-flow.svg
│       ├── ngrok-public-flow.svg
│       └── implementation-workflow.svg
├── docs/
│   ├── apache-httpd-static-website-ngrok-lab.md
│   └── troubleshooting.md
├── website/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── assets/
│       └── favicon.svg
└── screenshots/
    ├── apache-config.png
    ├── firewall-config.png
    ├── httpd-status.png
    ├── ngrok-public-access.png
    └── website-local-access.png
```

---

## Implementation

The commands below summarize the practical deployment. Replace example values only where the instructions say to do so. The main lab guide contains the detailed explanations and troubleshooting steps.

<details>
<summary><b>Environment Variables & Sensitive Configuration Reference (<code>.env</code> / Local Placeholders)</b></summary>

<br />

Keep secrets such as your ngrok authentication token out of Git commits, screenshots, and documentation. If you script or parameterize this lab locally with an `.env` file (excluded via `.gitignore`), use the following values:

```env
# Apache HTTPD Configuration
APACHE_PORT=8080
DOCUMENT_ROOT=/var/www/html

# Network & Firewall Configuration
FIREWALL_ZONE=public
SERVER_PRIVATE_IP=YOUR_SERVER_PRIVATE_IP

# Ngrok Authentication (Keep Private — Never Commit)
NGROK_AUTHTOKEN=YOUR_AUTH_TOKEN
```

</details>

### 1. Apache HTTPD Installation

Installed Apache HTTPD using DNF and configured the service to start automatically during system boot.

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo systemctl status httpd
httpd -v
```

### 2. Apache Configuration Management

The main Apache configuration file is:

```text
/etc/httpd/conf/httpd.conf
```

Additional configuration files are commonly stored in:

```text
/etc/httpd/conf.d/
```

Important directives explored in this project:

| Directive | Purpose |
|---|---|
| `Listen` | Defines the IP address and port Apache listens on |
| `ServerName` | Defines the server's hostname |
| `DocumentRoot` | Defines the directory containing website files |
| `<Directory>` | Controls access and behavior for a filesystem directory |
| `DirectoryIndex` | Defines the default index file |
| `ServerAdmin` | Defines the server administrator contact |
| `IncludeOptional` | Loads additional configuration files when present |

### 3. Custom Port Configuration

The practical deployment uses TCP port `8080` instead of the default HTTP port `80`. In `/etc/httpd/conf/httpd.conf`, configure the listening port:

```apache
Listen 8080
```

Set a suitable `ServerName` if required by your environment, then validate and restart Apache:

```bash
sudo httpd -t
sudo systemctl restart httpd
sudo ss -tulnp | grep ':8080'
```

Expected configuration test result:

```text
Syntax OK
```

### 4. Static Website Deployment

The prepared Northstar website was extracted into:

```text
/var/www/html/
```

The directory should contain the website's `index.html` and its referenced assets. A typical layout is:

```text
/var/www/html/
├── index.html
├── style.css
├── script.js
└── assets/
    └── favicon.svg
```

Check the deployed files:

```bash
sudo ls -la /var/www/html/
sudo find /var/www/html -maxdepth 3 -name index.html -print
```

If `index.html` is inside a nested directory, use that exact directory as the `DocumentRoot` and in the matching `<Directory>` block instead.

### 5. DocumentRoot Configuration

Configure Apache to serve the website from `/var/www/html`. The relevant part of `/etc/httpd/conf/httpd.conf` should look like this:

```apache
Listen 8080

DocumentRoot "/var/www/html"

<Directory "/var/www/html">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
    DirectoryIndex index.html
</Directory>
```

The `DocumentRoot` and `<Directory>` paths should match the directory containing `index.html`.

Validate the configuration and restart Apache after making changes:

```bash
sudo httpd -t
sudo systemctl restart httpd
```

### 6. Linux File Permissions

For a static website, Apache needs to traverse the directories and read the files. It does not need write access to the website content, and the files do not need to be owned by the `apache` user.

```bash
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
namei -l /var/www/html/index.html
```

Typical permissions:

| Type | Mode | Reason |
|---|---:|---|
| Directories | `755` | Apache can traverse and read directory contents |
| Static files | `644` | Apache can read HTML, CSS, JavaScript, and images |

Avoid making website files world-writable. Keep ownership with an administrative or deployment user unless the application has a specific need for Apache to write content.

### 7. SELinux Configuration

Website content under `/var/www/html` normally receives the appropriate Apache-readable SELinux type from the system's default file-context policy. Restore and verify the expected labels:

```bash
sudo restorecon -Rv /var/www/html
ls -Zd /var/www/html
ls -Z /var/www/html
```

**Note:** SELinux remains enabled. Configure appropriate file contexts rather than disabling SELinux. If content is hosted outside standard web directories, consult the main lab guide for persistent custom file-context configuration.

### 8. Firewall Configuration

Allowed incoming TCP traffic on port `8080` through firewalld. First identify the active zone:

```bash
sudo firewall-cmd --get-active-zones
```

Add the port to the active zone (replace `public` if your active zone has a different name):

```bash
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-port=8080/tcp
sudo firewall-cmd --zone=public --list-all
```

The permanent rule allows other devices on networks permitted by the host's network configuration and firewall zone to connect to Apache on port `8080`.

### 9. Local Website Verification

Test Apache locally:

```bash
curl -I http://localhost:8080
```

Open the website in a browser on the Linux server:

```text
http://localhost:8080
```

To test from another device on the same network, use the Linux server's reachable private IP address:

```text
http://SERVER_PRIVATE_IP:8080
```

Find the server's IP addresses with:

```bash
hostname -I
```

### 10. Ngrok Installation and Authentication

Install the ngrok agent using the official instructions for your Linux distribution:

- [ngrok Linux download](https://ngrok.com/downloads/linux)
- [ngrok documentation](https://ngrok.com/docs/)

Add your account authtoken:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
ngrok config check
```

Keep the token private. Do not put it in GitHub, screenshots, documentation, or public logs.

### 11. Public Website Access Using Ngrok

Apache is listening locally on port `8080`, so start the tunnel with:

```bash
ngrok http 8080
```

Ngrok displays a public HTTPS forwarding URL. Open that URL from a device outside the local network to verify public access.

**Networking note:** The ngrok agent creates an outbound connection to ngrok. For this tunnel workflow, an inbound firewalld rule for the Apache port is not normally required for ngrok itself; the agent must be able to reach the local Apache service at `localhost:8080`. The firewalld rule above is for direct local-network access.

---

## Configuration Files & Directories

| Path | Description |
|---|---|
| `/etc/httpd/` | Main Apache configuration directory |
| `/etc/httpd/conf/httpd.conf` | Primary HTTPD configuration file |
| `/etc/httpd/conf.d/` | Additional configuration files |
| `/etc/httpd/conf.modules.d/` | Module loading configuration |
| `/var/www/html/` | Website directory used in this practical deployment |
| `/var/log/httpd/access_log` | Incoming HTTP request log |
| `/var/log/httpd/error_log` | Apache errors and diagnostic messages |
| `/usr/lib/systemd/system/httpd.service` | Packaged HTTPD systemd service unit |

---

## Skills Demonstrated

**Linux Service Management**
- Package installation using DNF.
- Starting, stopping, restarting, and enabling services.
- Managing services using `systemctl`.
- Monitoring service status.

**Apache Web Server Administration**
- Understanding Apache configuration and service behavior.
- Managing `httpd.conf` and additional configuration files.
- Configuring `Listen`, `DocumentRoot`, and `<Directory>`.
- Exploring Virtual Hosts.
- Hosting existing static website content.

**Linux Security**
- Understanding SELinux modes and file contexts.
- Managing Linux file ownership and permissions.
- Preventing unnecessary directory listings and write access.

**Networking & Firewall**
- Understanding TCP ports and listening sockets.
- Checking services using `ss`.
- Managing firewalld zones and rules.
- Testing HTTP connectivity using `curl`.
- Understanding local network access versus public tunnel access.

**Ngrok Tunneling**
- Installing the ngrok agent.
- Configuring authentication.
- Creating public HTTPS tunnels.
- Exposing a locally hosted service to remote users.

---

## Screenshots & Demonstration

The following screenshots capture key stages of the Apache HTTPD deployment, configuration, and public access workflow.

### 1. Apache HTTPD Service Status

![HTTPD Service Status](screenshots/httpd-status.png)

### 2. Apache HTTPD Configuration

![Apache Configuration](screenshots/apache-config.png)

### 3. Firewall Configuration

![Firewall Configuration](screenshots/firewall-config.png)

### 4. Website Hosted Locally on Linux

![Local Website Access](screenshots/website-local-access.png)

### 5. Public Website Access Through Ngrok

![Ngrok Public Access](screenshots/ngrok-public-access.png)

### End-to-End Demo

An optional browser demonstration can be added later as `screenshots/httpd-ngrok-demo.gif`.

---

## Troubleshooting

A separate troubleshooting reference covers common issues encountered during the implementation.

| Issue | Troubleshooting Area |
|---|---|
| HTTPD service fails to start | Apache configuration and systemd |
| Port already in use | Network and process diagnostics |
| `403 Forbidden` | Permissions, Apache access rules, and SELinux |
| `404 Not Found` | DocumentRoot and website files |
| Website not accessible remotely | Server IP, network path, and firewall |
| SELinux permission denial | File security contexts |
| Ngrok authentication failure | Token configuration |
| Ngrok connection refused | Local Apache service and port configuration |
| Public tunnel unavailable | Ngrok agent and outbound connectivity |

See the **[Troubleshooting Guide](docs/troubleshooting.md)**.

---

## Documentation

| Documentation | Description |
|---|---|
| [Apache HTTPD Static Website & Ngrok Lab](docs/apache-httpd-static-website-ngrok-lab.md) | Detailed step-by-step installation, configuration, deployment, and verification guide |
| [Troubleshooting Guide](docs/troubleshooting.md) | Common issues, diagnostic commands, and solutions |

---

## Security Considerations

- Keep SELinux enabled and configure appropriate security contexts.
- Avoid unnecessarily broad file and directory permissions.
- Give Apache read access to static content; avoid unnecessary write access.
- Expose only the firewall ports required by your access method.
- Never publish ngrok authentication tokens or other secrets in GitHub.
- Avoid exposing sensitive administrative interfaces through public tunnels.
- Understand that a public ngrok URL makes the local website reachable by external users.
- Validate Apache configuration with `httpd -t` before restarting the service.

---

## Key Learnings

This project helped me understand how a Linux machine can function as a web server and how several system administration concepts work together in a real deployment.

I gained hands-on experience with Apache HTTPD configuration, static website deployment, custom TCP ports, Linux permissions, SELinux, firewalld, HTTP testing, service management, and ngrok tunneling. It also helped me connect these concepts into one end-to-end workflow instead of learning individual commands in isolation.

---

## Roadmap & Future Improvements

### Completed

- [x] Install, start, enable, and verify Apache HTTPD on RHEL-based Linux.
- [x] Deploy the Northstar responsive static website under `/var/www/html` on TCP port `8080`.
- [x] Configure `DocumentRoot`, `<Directory>`, Linux permissions, SELinux file contexts, and `firewalld`.
- [x] Expose the locally hosted website over HTTPS using ngrok tunneling.

### Future Improvements

Potential improvements to extend this lab:

- [ ] Configure name-based Apache Virtual Hosts.
- [ ] Implement HTTPS using SSL/TLS certificates.
- [ ] Configure Apache access and error log rotation.
- [ ] Implement custom error pages.
- [ ] Configure Apache authentication.
- [ ] Set up automated log monitoring.
- [ ] Explore reverse proxy configuration.
- [ ] Deploy the website using an automated Ansible playbook.

---

<div align="center">

### Built as a Hands-on Linux System Administration Project

**Linux Administration | Apache HTTPD | Networking | SELinux | firewalld | Ngrok**

*Learn by building. Understand by troubleshooting. Improve by documenting.*

</div>