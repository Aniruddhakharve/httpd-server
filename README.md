<div align="center">

# Apache HTTPD
### Static Website Hosting & Public Access Using Ngrok

**A Hands-on Linux System Administration Project**

<p>
  <img src="https://img.shields.io/badge/Linux-RHEL%20%7C%20CentOS%20%7C%20Fedora-black?logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/Web%20Server-Apache%20HTTPD-red?logo=apache" />
  <img src="https://img.shields.io/badge/Website-HTML5%20%7C%20CSS3%20%7C%20JavaScript-orange" />
  <img src="https://img.shields.io/badge/Security-SELinux%20%7C%20firewalld-blue" />
  <img src="https://img.shields.io/badge/Tunneling-ngrok-purple" />
  <img src="https://img.shields.io/badge/Project-Linux%20Administration-success" />
</p>

<p>
  <b>Install. Configure. Secure. Host. Expose.</b>
</p>

</div>

---

## Overview

This project demonstrates the end-to-end deployment and configuration of an **Apache HTTPD web server** on RHEL-based Linux distributions, including RHEL, CentOS Stream, and Fedora.

The objective is to understand how a Linux server hosts static website content, handles incoming HTTP requests, manages network access, and exposes locally hosted services to the public internet using **ngrok tunneling**.

Rather than simply installing a web server, this project focuses on practical Linux System Administration tasks, including Apache configuration management, custom ports, DocumentRoot configuration, SELinux security contexts, firewall rules, service management, and troubleshooting.

### What I Built

- Installed and configured Apache HTTPD.
- Hosted a modern, responsive static website.
- Configured custom HTTP listening ports and DocumentRoot.
- Explored Apache configuration files and Virtual Hosts.
- Managed file ownership and permissions.
- Configured SELinux for website content.
- Managed incoming HTTP traffic using firewalld.
- Installed and authenticated ngrok.
- Created a public HTTPS tunnel to access the locally hosted website from anywhere.

---

## Architecture

### 1. Local Network Access

The following diagram illustrates how a client accesses the static website hosted on the Linux server over a local network.

```mermaid
flowchart TD
    A["Client Browser"] -->|"HTTP Request :80"| B["Linux Server"]
    B --> C{"firewalld"}
    C -->|"Allow HTTP Traffic"| D["Apache HTTPD"]
    D --> E["SELinux Access Control"]
    E --> F["DocumentRoot"]
    F --> G["Static Website"]
    G -->|"HTML / CSS / JavaScript"| A

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#e0e7ff,stroke:#6366f1,color:#111827
    style D fill:#fee2e2,stroke:#dc2626,color:#111827
    style F fill:#dcfce7,stroke:#16a34a,color:#111827
    style G fill:#dcfce7,stroke:#16a34a,color:#111827
```

### 2. Public Internet Access Using Ngrok

Ngrok establishes an outbound tunnel from the Linux server to the ngrok infrastructure. External users can access the website using the generated public HTTPS URL without directly exposing the server's private IP address.

```mermaid
flowchart TD
    A["Remote User / Browser"] -->|"HTTPS Request"| B["Public Ngrok URL"]
    B --> C["Ngrok Cloud Infrastructure"]
    C -->|"Existing Secure Tunnel"| D["Ngrok Agent"]
    D -->|"Forward to localhost:80"| E["Apache HTTPD"]
    E --> F["DocumentRoot"]
    F --> G["Static Website"]
    G -->|"HTTP Response"| E
    E -->|"Tunnel Response"| D
    D --> C
    C --> B
    B --> A

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#ede9fe,stroke:#7c3aed,color:#111827
    style C fill:#ede9fe,stroke:#7c3aed,color:#111827
    style D fill:#fef3c7,stroke:#d97706,color:#111827
    style E fill:#fee2e2,stroke:#dc2626,color:#111827
    style G fill:#dcfce7,stroke:#16a34a,color:#111827
```

### 3. End-to-End Implementation Workflow

This diagram represents the complete sequence followed during the lab.

```mermaid
flowchart TD
    A(["Start"]) --> B["Prepare Linux Environment"]
    B --> C["Install Apache HTTPD"]
    C --> D["Start and Enable HTTPD"]
    D --> E["Explore httpd.conf"]
    E --> F["Configure Port and DocumentRoot"]
    F --> G["Deploy Static Website"]
    G --> H["Configure File Permissions"]
    H --> I["Configure SELinux"]
    I --> J["Configure firewalld"]
    J --> K["Validate Apache Configuration"]
    K --> L["Test Website Locally"]
    L --> M["Install ngrok"]
    M --> N["Authenticate ngrok"]
    N --> O["Start ngrok Tunnel"]
    O --> P["Access Website Using Public HTTPS URL"]
    P --> Q(["Lab Completed"])

    style A fill:#dcfce7,stroke:#16a34a,color:#111827
    style Q fill:#dcfce7,stroke:#16a34a,color:#111827
    style G fill:#dbeafe,stroke:#2563eb,color:#111827
    style I fill:#fef3c7,stroke:#d97706,color:#111827
    style J fill:#fef3c7,stroke:#d97706,color:#111827
    style O fill:#ede9fe,stroke:#7c3aed,color:#111827
    style P fill:#dcfce7,stroke:#16a34a,color:#111827
```

---

## Technology Stack

| Technology | Purpose |
|---|---|
| RHEL / CentOS Stream / Fedora | Linux server environment |
| Apache HTTPD | Web server |
| HTML5 | Website structure |
| CSS3 | Website styling and responsive design |
| JavaScript | Website interactivity |
| DNF | Package management |
| systemd | Service management |
| SELinux | Mandatory access control |
| firewalld | Firewall management |
| Ngrok | Public internet tunneling |
| curl | HTTP request testing |

---

## Repository Structure

```text
httpd-server/
│
├── README.md
│
├── docs/
│   ├── apache-httpd-static-website-ngrok-lab.md
│   └── troubleshooting.md
│
├── website/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── assets/
│
└── screenshots/
    ├── httpd-status.png
    ├── apache-configuration.png
    ├── firewall-configuration.png
    ├── local-website-access.png
    ├── ngrok-tunnel.png
    └── ngrok-public-access.png
```

---

## Implementation

### 1. Apache HTTPD Installation

Installed Apache HTTPD using DNF and configured the service to start automatically during system boot.

```bash
sudo dnf install httpd -y

sudo systemctl start httpd
sudo systemctl enable httpd

sudo systemctl status httpd
```

Verified the installed Apache version:

```bash
httpd -v
```

### 2. Apache Configuration Management

Explored Apache's main configuration file:

```text
/etc/httpd/conf/httpd.conf
```

Worked with important Apache directives:

| Directive | Purpose |
|---|---|
| Listen | Defines the IP address and port Apache listens on |
| ServerName | Defines the server's hostname |
| DocumentRoot | Defines the directory containing website files |
| Directory | Controls access and behavior for a filesystem directory |
| DirectoryIndex | Defines the default index file |
| ServerAdmin | Defines the server administrator contact |
| IncludeOptional | Loads additional configuration files |

Also explored additional configuration files:

```text
/etc/httpd/conf.d/
```

### 3. Custom Port Configuration

Modified the default HTTP listening port from `80` to `8080`.

```apache
Listen 8080
```

Validated Apache configuration:

```bash
sudo httpd -t
```

Restarted Apache:

```bash
sudo systemctl restart httpd
```

Verified the listening port:

```bash
sudo ss -tulnp | grep ':8080'
```

### 4. Custom DocumentRoot Configuration

Configured Apache to serve website files from a custom directory.

```text
/var/www/mywebsite
```

Example configuration:

```apache
Listen 8080

DocumentRoot "/var/www/mywebsite"

<Directory "/var/www/mywebsite">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

### 5. Static Website Deployment

Deployed the website files into Apache's DocumentRoot.

Default website directory:

```text
/var/www/html/
```

Configured ownership and permissions:

```bash
sudo chown -R apache:apache /var/www/html/

sudo find /var/www/html -type d -exec chmod 755 {} \;

sudo find /var/www/html -type f -exec chmod 644 {} \;
```

### 6. SELinux Configuration

Configured SELinux contexts to allow Apache to read website content.

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/mywebsite(/.*)?"

sudo restorecon -Rv /var/www/mywebsite
```

Verified security contexts:

```bash
ls -ldZ /var/www/mywebsite
```

**Note:** SELinux remains enabled. Appropriate security contexts are configured instead of disabling SELinux.

### 7. Firewall Configuration

Allowed incoming HTTP traffic through firewalld.

For the default HTTP port:

```bash
sudo firewall-cmd --permanent --add-service=http

sudo firewall-cmd --reload
```

For the custom TCP port `8080`:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp

sudo firewall-cmd --reload
```

Verified firewall configuration:

```bash
sudo firewall-cmd --list-all
```

### 8. Local Website Verification

Tested the website using curl:

```bash
curl -I http://localhost
```

Accessed the website using the Linux server's private IP address:

```text
http://SERVER_PRIVATE_IP
```

For a custom port:

```text
http://SERVER_PRIVATE_IP:8080
```

### 9. Ngrok Installation and Authentication

Installed ngrok using the official installation instructions.

Official documentation:

https://ngrok.com/docs/getting-started/

Configured the authentication token:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

Verified the configuration:

```bash
ngrok config check
```

### 10. Public Website Access Using Ngrok

Started the tunnel for Apache running on port `80`:

```bash
ngrok http 80
```

For Apache running on port `8080`:

```bash
ngrok http 8080
```

Ngrok generated a public HTTPS forwarding URL.

Accessed the hosted static website using this URL from another network.

**Important:** Ngrok creates an outbound tunnel. Direct inbound firewall access to the Apache port is not normally required for ngrok forwarding. The Apache service must still be reachable by the local ngrok agent.

---

## Configuration Files & Directories

An important part of this project was understanding the purpose of Apache's configuration files and directories.

| Path | Description |
|---|---|
| `/etc/httpd/` | Main Apache configuration directory |
| `/etc/httpd/conf/httpd.conf` | Primary HTTPD configuration file |
| `/etc/httpd/conf.d/` | Additional configuration files |
| `/etc/httpd/conf.modules.d/` | Module loading configuration |
| `/var/www/html/` | Default website DocumentRoot |
| `/var/log/httpd/access_log` | Incoming HTTP request logs |
| `/var/log/httpd/error_log` | Apache error and diagnostic logs |
| `/usr/lib/systemd/system/httpd.service` | Packaged HTTPD systemd service unit |

---

## Skills Demonstrated

This project provided hands-on experience with the following Linux System Administration concepts:

**Linux Service Management**
- Package installation using DNF.
- Starting, stopping, restarting, and enabling services.
- Managing services using systemctl.
- Monitoring service status.

**Apache Web Server Administration**
- Understanding Apache architecture.
- Managing httpd.conf.
- Configuring Listen and DocumentRoot.
- Configuring Virtual Hosts.
- Hosting static website content.

**Linux Security**
- Understanding SELinux modes.
- Managing SELinux file contexts.
- Managing Linux file ownership and permissions.
- Restricting unnecessary directory access.

**Networking & Firewall**
- Understanding TCP ports.
- Checking listening services using ss.
- Managing firewalld zones and rules.
- Testing HTTP connectivity using curl.
- Understanding local network and public internet access.

**Ngrok Tunneling**
- Installing the ngrok agent.
- Configuring authentication.
- Creating public HTTPS tunnels.
- Exposing locally hosted services to remote users.

---

## Screenshots & Demonstration

Practical screenshots will be maintained in the `screenshots/` directory.

| Screenshot | Description |
|---|---|
| HTTPD Service | Apache service running successfully |
| Apache Configuration | Custom listening port and DocumentRoot |
| Firewall Configuration | HTTP traffic allowed through firewalld |
| Local Website | Static website accessed using the Linux server IP |
| Ngrok Tunnel | Active ngrok tunnel and forwarding URL |
| Public Website | Website accessed through the public HTTPS URL |

### Website Preview

<!-- Add your actual website screenshot here after completing the lab. -->

<!-- ![Website Preview](screenshots/local-website-access.png) -->

### End-to-End Demo

After recording your browser demonstration, save it as `screenshots/httpd-ngrok-demo.gif` and uncomment the following line:

<!-- ![Apache HTTPD and Ngrok Demo](screenshots/httpd-ngrok-demo.gif) -->

---

## Troubleshooting

Created a separate troubleshooting reference covering common issues encountered during the implementation.

| Issue | Troubleshooting Area |
|---|---|
| HTTPD service fails to start | Apache configuration and systemd |
| Port already in use | Network and process diagnostics |
| 403 Forbidden | Permissions, Apache access rules, SELinux |
| 404 Not Found | DocumentRoot and website files |
| Website not accessible remotely | Network and firewall |
| SELinux permission denial | File security contexts |
| Ngrok authentication failure | Token configuration |
| Ngrok connection refused | Local service and port configuration |
| Public tunnel unavailable | Ngrok agent and connectivity |

See: **[Troubleshooting Guide](docs/troubleshooting.md)**

---

## Documentation

Detailed implementation documentation is available in the `docs/` directory.

| Documentation | Description |
|---|---|
| [Apache HTTPD Static Website & Ngrok Lab](docs/apache-httpd-static-website-ngrok-lab.md) | Complete step-by-step installation and configuration guide |
| [Troubleshooting Guide](docs/troubleshooting.md) | Common issues, diagnostic commands, and solutions |

---

## Security Considerations

Security was considered throughout the implementation.

- Keep SELinux enabled and configure appropriate security contexts.
- Avoid unnecessarily broad file and directory permissions.
- Expose only the required firewall ports.
- Never publish ngrok authentication tokens or secrets in GitHub.
- Avoid exposing sensitive administrative interfaces through public tunnels.
- Understand that a public ngrok URL makes the local website reachable by external users.
- Validate Apache configuration before restarting the service.

---

## Key Learnings

Through this hands-on project, I developed a better understanding of how a Linux machine can function as a web server in a real-world infrastructure environment.

I learned how Apache HTTPD serves static content, how configuration directives control its behavior, how SELinux and firewalld contribute to server security, and how ngrok can expose a locally running web service to remote users.

Most importantly, this lab helped connect multiple Linux administration concepts into a single working infrastructure workflow instead of learning each command in isolation.

---

## Future Improvements

Potential improvements to extend this lab:

- Configure name-based Apache Virtual Hosts.
- Implement HTTPS using SSL/TLS certificates.
- Configure Apache access and error log rotation.
- Implement custom error pages.
- Configure Apache authentication.
- Set up automated log monitoring.
- Explore reverse proxy configuration.
- Deploy the website using an automated Ansible playbook.

---

<div align="center">

### Built as a Hands-on Linux System Administration Project

**Linux Administration | Apache HTTPD | Networking | SELinux | firewalld | Ngrok**

*Learn by building. Understand by troubleshooting. Improve by documenting.*

</div>
