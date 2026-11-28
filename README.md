# Apache HTTPD Static Website Hosting & Ngrok Tunneling Lab

A hands-on Linux System Administration project demonstrating how to install, configure, and manage an Apache HTTPD web server on RHEL, CentOS Stream, and Fedora. This project covers static website hosting, custom Apache configurations, SELinux, firewalld, network troubleshooting, and exposing a locally hosted website to the public internet using ngrok.

## Project Overview

In this lab, I configured an Apache HTTPD web server on a Linux machine and hosted a modern, responsive static website.

The project demonstrates a real-world Linux System Administrator workflow, starting from web server installation and configuration to firewall management and public internet access through ngrok tunneling.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| RHEL / CentOS / Fedora | Linux server environment |
| Apache HTTPD | Web server |
| HTML5 | Website structure |
| CSS3 | Website styling and responsive design |
| JavaScript | Website interactivity |
| firewalld | Linux firewall management |
| SELinux | Mandatory access control and security |
| ngrok | Public internet access through tunneling |
| systemd | HTTPD service management |

## Project Architecture

The following architecture represents how users access the hosted website through the local network and ngrok tunnel.

```text
                 Local Network Access
                          |
                          v
                  +---------------+
                  |  Web Browser  |
                  +---------------+
                          |
                          v
                  +---------------+
                  | Linux Server  |
                  |               |
                  |   firewalld   |
                  |   SELinux      |
                  +---------------+
                          |
                          v
                  +---------------+
                  | Apache HTTPD  |
                  |   Port 80     |
                  +---------------+
                          |
                          v
                  +---------------+
                  | DocumentRoot  |
                  | /var/www/html |
                  +---------------+
                          |
                          v
                  +---------------+
                  | Static Website|
                  | HTML CSS JS   |
                  +---------------+


                  Public Internet Access

                  +---------------+
                  | Remote Browser|
                  +---------------+
                          |
                          v
                  +---------------+
                  | Public HTTPS  |
                  |   ngrok URL   |
                  +---------------+
                          |
                          v
                  +---------------+
                  |  ngrok Cloud  |
                  +---------------+
                          |
                          v
                  +---------------+
                  |  ngrok Agent  |
                  |  Linux Server |
                  +---------------+
                          |
                          v
                  +---------------+
                  | Apache HTTPD  |
                  |   Port 80     |
                  +---------------+
```

## Repository Structure

```text
apache-httpd-static-website-ngrok/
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
    └── ngrok-public-access.png
```

## Key Learning Objectives

Through this project, I practiced the following Linux System Administration concepts:

- Installing and managing Apache HTTPD using DNF.
- Managing Linux services using systemctl.
- Understanding Apache configuration files and directories.
- Modifying the default HTTP listening port.
- Configuring a custom DocumentRoot.
- Understanding Apache Virtual Hosts.
- Hosting a static website using HTML, CSS, and JavaScript.
- Managing website ownership and file permissions.
- Configuring SELinux contexts for custom website directories.
- Managing HTTP traffic using firewalld.
- Troubleshooting HTTPD service and website accessibility issues.
- Understanding Linux networking and TCP ports.
- Installing and authenticating ngrok.
- Exposing a locally hosted website through a public HTTPS URL.

## Practical Implementation

### 1. Apache HTTPD Installation

Installed Apache HTTPD and configured it to start automatically during system boot.

```bash
sudo dnf install httpd -y

sudo systemctl start httpd
sudo systemctl enable httpd

sudo systemctl status httpd
```

### 2. Apache Configuration

Worked with the primary Apache configuration file:

```text
/etc/httpd/conf/httpd.conf
```

Explored important directives:

- Listen
- ServerName
- DocumentRoot
- Directory
- DirectoryIndex
- ServerAdmin

Also explored additional configuration files inside:

```text
/etc/httpd/conf.d/
```

### 3. Static Website Hosting

Hosted a responsive static website using Apache's DocumentRoot:

```text
/var/www/html/
```

Configured website ownership and permissions:

```bash
sudo chown -R apache:apache /var/www/html/

sudo chmod 755 /var/www/html/
```

### 4. SELinux Configuration

Configured appropriate SELinux contexts for website content.

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/mywebsite(/.*)?"

sudo restorecon -Rv /var/www/mywebsite
```

### 5. Firewall Configuration

Allowed incoming HTTP traffic through firewalld:

```bash
sudo firewall-cmd --permanent --add-service=http

sudo firewall-cmd --reload
```

For custom HTTP ports:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp

sudo firewall-cmd --reload
```

### 6. Ngrok Configuration

Installed ngrok, authenticated using an account authentication token, and created a public tunnel.

Authentication:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

Starting the tunnel:

```bash
ngrok http 80
```

For a custom Apache port:

```bash
ngrok http 8080
```

Accessed the hosted website using the public HTTPS forwarding URL generated by ngrok.

## Documentation

Detailed technical documentation is available in the `docs/` directory.

| Documentation | Description |
|---|---|
| Apache HTTPD Static Website & Ngrok Lab | Complete step-by-step installation and configuration guide |
| Troubleshooting Guide | Common HTTPD, SELinux, firewalld, networking, and ngrok issues with solutions |

## Screenshots

Screenshots demonstrating the practical implementation will be added here.

| Screenshot | Description |
|---|---|
| HTTPD Service | Apache HTTPD running successfully |
| Apache Configuration | Custom Apache configuration |
| Firewall Configuration | HTTP port allowed through firewalld |
| Local Website Access | Website accessed using the Linux server IP |
| Ngrok Public Access | Website accessed using the public ngrok HTTPS URL |

## Security Considerations

- Keep SELinux enabled and configure appropriate security contexts.
- Avoid unnecessarily broad file and directory permissions.
- Expose only the required firewall ports.
- Never upload ngrok authentication tokens to GitHub.
- Do not expose sensitive files or administrative interfaces through public tunnels.
- Remember that a public ngrok URL makes the local website accessible to external users.

## Key Takeaway

This project provided practical experience with Apache HTTPD administration, Linux networking, firewall configuration, SELinux security, static website hosting, and ngrok tunneling.

It helped strengthen my understanding of how Linux servers host web applications and how locally running services can be securely exposed for remote access.

---

**Author:** Linux System Administration & DevOps Practice Lab

**Project Type:** Hands-on Linux System Administration

**Focus Areas:** Apache HTTPD | Linux | Networking | SELinux | firewalld | ngrok | Web Hosting
