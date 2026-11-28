> **Navigation:** [← Back to README](../README.md) • [Full Lab Guide](apache-httpd-static-website-ngrok-lab.md)

<div align="center">

# Apache HTTPD, Static Website & Ngrok – Troubleshooting Guide

**A practical troubleshooting guide for diagnosing and resolving common issues encountered while installing, configuring, and managing Apache HTTPD on RHEL, CentOS Stream, and Fedora.**

*This guide also covers static website hosting, SELinux, firewalld, network connectivity, and ngrok tunnelling.*

<p>
  <img src="https://img.shields.io/badge/Linux-RHEL%20%7C%20CentOS%20%7C%20Fedora-black?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Web%20Server-Apache%20HTTPD-red?style=flat-square&logo=apache&logoColor=white" alt="Apache HTTPD" />
  <img src="https://img.shields.io/badge/Security-SELinux%20%7C%20firewalld-blue?style=flat-square" alt="SELinux and firewalld" />
  <img src="https://img.shields.io/badge/Tunneling-ngrok-purple?style=flat-square&logo=ngrok&logoColor=white" alt="ngrok" />
  <img src="https://img.shields.io/badge/Guide-Runbook%20%26%20Diagnostics-brightgreen?style=flat-square" alt="Diagnostics Runbook" />
</p>

<p>
  <a href="#quick-symptom-finder">Symptom Finder</a> •
  <a href="#1-httpd-service-issues">Service</a> •
  <a href="#2-port-and-network-issues">Network</a> •
  <a href="#3-website-access-issues">HTTP Errors</a> •
  <a href="#5-selinux-issues">SELinux</a> •
  <a href="#6-firewall-issues">Firewall</a> •
  <a href="#8-ngrok-installation-and-authentication-issues">Ngrok</a> •
  <a href="#11-quick-troubleshooting-commands">Cheat Sheet</a>
</p>

</div>

---

## Table of Contents

| Category | Sections |
|---|---|
| **Service & Configuration** | 1. [HTTPD Service Issues](#1-httpd-service-issues)<br>7. [Apache Configuration Issues](#7-apache-configuration-issues) |
| **Networking & Firewall** | 2. [Port and Network Issues](#2-port-and-network-issues)<br>6. [Firewall Issues](#6-firewall-issues) |
| **Website, Permissions & SELinux** | 3. [Website Access Issues](#3-website-access-issues)<br>4. [DocumentRoot and Permission Issues](#4-documentroot-and-permission-issues)<br>5. [SELinux Issues](#5-selinux-issues) |
| **Ngrok Tunneling** | 8. [Ngrok Installation and Authentication Issues](#8-ngrok-installation-and-authentication-issues)<br>9. [Ngrok Tunnel Issues](#9-ngrok-tunnel-issues) |
| **Logs, Commands & Workflow** | 10. [Log Monitoring and Debugging](#10-log-monitoring-and-debugging)<br>11. [Quick Troubleshooting Commands](#11-quick-troubleshooting-commands)<br>• [Important Troubleshooting Workflow](#important-troubleshooting-workflow) |

### Quick Symptom Finder

Jump directly to the issue matching what you see in your terminal or browser:

| Error / Symptom | Jump To |
|---|---|
| `Job for httpd.service failed` | [Issue 1.1: HTTPD service fails to start](#issue-11-httpd-service-fails-to-start) |
| `AH00072: make_sock: could not bind to address` | [Issue 2.1: Port 80 is already in use](#issue-21-port-80-is-already-in-use) |
| Works on `localhost`, fails from another PC | [Issue 2.3: Website works locally but not from another machine](#issue-23-website-works-locally-but-not-from-another-machine) |
| Default Apache Test Page appears | [Issue 3.1: Apache Test Page appears instead of your website](#issue-31-apache-test-page-appears-instead-of-your-website) |
| `403 Forbidden` | [Issue 3.2: Website displays 403 Forbidden](#issue-32-website-displays-403-forbidden) & [Issue 5.1: SELinux Issues](#issue-51-selinux-prevents-apache-from-accessing-website-files) |
| `404 Not Found` | [Issue 3.3: Website displays 404 Not Found](#issue-33-website-displays-404-not-found) |
| Port `8080` blocked by firewall | [Issue 6.2: Custom port 8080 is blocked](#issue-62-custom-port-8080-is-blocked) |
| `Syntax error on line XX of httpd.conf` | [Issue 7.1: Apache configuration syntax error](#issue-71-apache-configuration-syntax-error) |
| `ERR_NGROK_4018` | [Issue 8.2: ngrok authentication failed](#issue-82-ngrok-authentication-failed) |
| ngrok reports `connection refused` | [Issue 9.2: ngrok reports connection refused](#issue-92-ngrok-reports-connection-refused) |
| Public ngrok URL stopped working | [Issue 9.3: Public ngrok URL is no longer working](#issue-93-public-ngrok-url-is-no-longer-working) |

---

## 1. HTTPD Service Issues

### Issue 1.1: HTTPD service fails to start

**Error:**

```bash
Job for httpd.service failed because the control process exited with error code.
```

**Possible Causes:**

- Incorrect Apache configuration.
- Port 80 is already being used by another service.
- Missing configuration files.
- Incorrect permissions.
- SELinux-related restrictions.

**Diagnosis:**

Check HTTPD service status:

```bash
systemctl status httpd
```

Check detailed service logs:

```bash
journalctl -xeu httpd
```

Validate Apache configuration:

```bash
httpd -t
```

**Solution:**

If the configuration contains syntax errors, edit the relevant configuration file:

```bash
vi /etc/httpd/conf/httpd.conf
```

Correct the errors and validate again:

```bash
httpd -t
```

Expected output:

```text
Syntax OK
```

Start HTTPD:

```bash
systemctl restart httpd
```

> [!NOTE]
> **Explanation:** Apache checks its configuration before starting. Even a small syntax error can prevent the service from starting.

---

### Issue 1.2: HTTPD service is inactive or stopped

**Diagnosis:**

```bash
systemctl status httpd
```

**Solution:**

Start the service:

```bash
systemctl start httpd
```

Enable automatic startup during boot:

```bash
systemctl enable httpd
```

Verify:

```bash
systemctl is-active httpd
systemctl is-enabled httpd
```

**Expected Output:**

```text
active
enabled
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 2. Port and Network Issues

<div align="center">
  <img src="../assets/diagrams/local-network-flow.svg" alt="Local Network Access Request Flow Diagram" width="100%" />
</div>

<br />

### Issue 2.1: Port 80 is already in use

**Error:**

```text
AH00072: make_sock: could not bind to address 0.0.0.0:80
```

**Possible Causes:**

Another web server or application is already listening on port 80.

For example:

- Nginx
- Another Apache process
- A custom application

**Diagnosis:**

```bash
ss -tulnp | grep ':80'
```

Alternatively:

```bash
lsof -i :80
```

**Solution:**

If Nginx is using port 80 and you do not need it, stop the service:

```bash
systemctl stop nginx
```

Alternatively, change Apache's listening port to 8080.

Edit:

```bash
vi /etc/httpd/conf/httpd.conf
```

Find:

```apache
Listen 80
```

Change it to:

```apache
Listen 8080
```

Validate the configuration:

```bash
httpd -t
```

Restart Apache:

```bash
systemctl restart httpd
```

Verify:

```bash
ss -tulnp | grep ':8080'
```

> [!NOTE]
> **Explanation:** Two different services cannot bind to the same IP address and TCP port combination under normal listening configurations.

---

### Issue 2.2: Port 8080 is already in use

**Diagnosis:**

```bash
ss -tulnp | grep ':8080'
```

**Solution:**

Identify the process using the port.

If it is an unnecessary service, stop it:

```bash
systemctl stop SERVICE_NAME
```

Otherwise, choose another available port and update Apache's `Listen` directive.

Remember to update firewalld as well.

---

### Issue 2.3: Website works locally but not from another machine

**Possible Causes:**

- Incorrect server IP address.
- Firewall blocking incoming traffic.
- HTTPD listening only on localhost.
- Client and server are on different networks without routing.
- Network security rules are blocking traffic.

**Diagnosis:**

Check server IP:

```bash
hostname -I
```

Check Apache listening address:

```bash
ss -tulnp | grep httpd
```

Test locally:

```bash
curl -I http://localhost
```

Test using the server IP:

```bash
curl -I http://SERVER_IP
```

**Solution:**

Ensure Apache listens on the required network interface.

For example:

```apache
Listen 80
```

Allow HTTP traffic through firewalld:

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

Try accessing the website from another machine:

```text
http://SERVER_IP
```

> [!NOTE]
> **Explanation:** Localhost testing only verifies local access. Remote access additionally requires network connectivity and permission for incoming traffic.

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 3. Website Access Issues

### Issue 3.1: Apache Test Page appears instead of your website

**Possible Causes:**

- Website files are not copied to the configured DocumentRoot.
- The default Apache welcome page configuration is active.
- The wrong DocumentRoot is configured.
- Apache is serving another VirtualHost.

**Diagnosis:**

Check the DocumentRoot:

```bash
grep -i DocumentRoot /etc/httpd/conf/httpd.conf
```

Check website files:

```bash
ls -l /var/www/html/
```

Inspect VirtualHost configurations:

```bash
httpd -S
```

**Solution:**

Copy your website files to the configured DocumentRoot:

```bash
cp -r website/* /var/www/html/
```

Check that an index file exists:

```bash
ls -l /var/www/html/index.html
```

Restart Apache:

```bash
systemctl restart httpd
```

> [!NOTE]
> **Explanation:** Apache serves content from the configured DocumentRoot. If your website files are stored elsewhere, Apache will not automatically find them.

---

### Issue 3.2: Website displays 403 Forbidden

**Possible Causes:**

- Incorrect file permissions.
- Incorrect directory ownership.
- Missing Apache directory access configuration.
- SELinux blocking access.
- Missing index file when directory listing is disabled.

**Diagnosis:**

Check permissions:

```bash
ls -ld /var/www/html
ls -l /var/www/html/
```

Check Apache error logs:

```bash
tail -f /var/log/httpd/error_log
```

Check SELinux status:

```bash
getenforce
```

**Solution:**

Set suitable permissions:

```bash
chown -R apache:apache /var/www/html
chmod 755 /var/www/html
find /var/www/html -type f -exec chmod 644 {} \;
```

Verify the Apache directory configuration:

```apache
<Directory "/var/www/html">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

If SELinux is blocking access, configure the correct file context as explained in [Section 5](#5-selinux-issues).

> [!NOTE]
> **Explanation:** Apache needs permission to traverse directories and read website files. A 403 response can also indicate an SELinux or Apache access-control restriction.

---

### Issue 3.3: Website displays 404 Not Found

**Possible Causes:**

- Incorrect URL.
- Requested file does not exist.
- Incorrect DocumentRoot.
- Incorrect VirtualHost configuration.

**Diagnosis:**

```bash
grep -i DocumentRoot /etc/httpd/conf/httpd.conf
```

Check website files:

```bash
find /var/www/html -maxdepth 2 -type f
```

Check the requested resource:

```bash
curl -I http://localhost/index.html
```

**Solution:**

Ensure the requested file exists inside the configured DocumentRoot.

Example:

```bash
ls -l /var/www/html/index.html
```

If using a custom DocumentRoot, verify that the path in Apache configuration matches the actual website directory.

Restart Apache after configuration changes:

```bash
systemctl restart httpd
```

---

### Issue 3.4: Website does not load in the browser

**Diagnosis:**

Check the HTTPD service:

```bash
systemctl status httpd
```

Check the listening port:

```bash
ss -tulnp | grep httpd
```

Test using curl:

```bash
curl -v http://localhost
```

Check logs:

```bash
tail -f /var/log/httpd/access_log
tail -f /var/log/httpd/error_log
```

**Solution:**

Verify:

1. HTTPD is running.
2. Apache is listening on the expected port.
3. Website files exist.
4. Firewall permits incoming traffic.
5. SELinux permits Apache to read the website files.
6. The browser is using the correct IP and port.

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 4. DocumentRoot and Permission Issues

### Issue 4.1: Apache cannot access a custom DocumentRoot

Suppose the configured DocumentRoot is:

```text
/var/www/mywebsite
```

**Possible Causes:**

- Directory does not exist.
- Apache lacks directory traversal permissions.
- SELinux context is incorrect.
- Apache configuration does not permit access.

**Diagnosis:**

```bash
ls -ldZ /var/www/mywebsite
```

Check configuration:

```bash
httpd -t
```

**Solution:**

Create the directory if necessary:

```bash
mkdir -p /var/www/mywebsite
```

Set ownership:

```bash
chown -R apache:apache /var/www/mywebsite
```

Set suitable permissions:

```bash
chmod 755 /var/www/mywebsite
```

Configure SELinux context as explained in [Section 5](#5-selinux-issues).

Ensure Apache configuration includes:

```apache
DocumentRoot "/var/www/mywebsite"

<Directory "/var/www/mywebsite">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

Restart Apache:

```bash
systemctl restart httpd
```

---

### Issue 4.2: Apache cannot find index.html

**Possible Causes:**

- The index file is missing.
- The filename has incorrect capitalization.
- DirectoryIndex is configured incorrectly.

**Diagnosis:**

```bash
ls -l /var/www/html/
```

Check the DirectoryIndex directive:

```bash
grep -i DirectoryIndex /etc/httpd/conf/httpd.conf
```

**Solution:**

Create an index file:

```bash
vi /var/www/html/index.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Apache Web Server</title>
</head>
<body>
    <h1>Welcome to My Apache Web Server!</h1>
</body>
</html>
```

Ensure Apache has a suitable DirectoryIndex directive:

```apache
DirectoryIndex index.html
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 5. SELinux Issues

### Issue 5.1: SELinux prevents Apache from accessing website files

**Symptoms:**

- Website returns 403 Forbidden.
- Apache error logs show permission errors.
- Website works after temporarily changing SELinux to permissive mode.

**Diagnosis:**

Check SELinux status:

```bash
getenforce
```

Check file security contexts:

```bash
ls -lZ /var/www/mywebsite
```

Check SELinux denial logs:

```bash
ausearch -m AVC -ts recent
```

**Solution:**

Install the policy management utilities if required:

```bash
dnf install policycoreutils-python-utils -y
```

Assign the correct Apache content type:

```bash
semanage fcontext -a -t httpd_sys_content_t "/var/www/mywebsite(/.*)?"
```

Apply the context:

```bash
restorecon -Rv /var/www/mywebsite
```

Verify:

```bash
ls -ldZ /var/www/mywebsite
```

> [!IMPORTANT]
> **Explanation:**
> `httpd_sys_content_t` is an SELinux type that permits Apache to read static website content under the standard targeted policy.
>
> Do not disable SELinux to solve routine Apache permission problems.

---

### Issue 5.2: semanage command not found

**Error:**

```text
bash: semanage: command not found
```

**Cause:**

The SELinux policy management utilities are not installed.

**Solution:**

```bash
dnf install policycoreutils-python-utils -y
```

Verify:

```bash
semanage --help
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 6. Firewall Issues

### Issue 6.1: Website is accessible locally but blocked remotely

**Possible Cause:**

firewalld is blocking incoming HTTP traffic.

**Diagnosis:**

```bash
systemctl status firewalld
```

Check the active firewall zone:

```bash
firewall-cmd --get-active-zones
```

List firewall rules:

```bash
firewall-cmd --list-all
```

**Solution:**

Allow HTTP traffic:

```bash
firewall-cmd --permanent --add-service=http
```

Reload firewall:

```bash
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --list-services
```

---

### Issue 6.2: Custom port 8080 is blocked

**Cause:**

Apache is listening on port 8080, but firewalld does not allow incoming TCP traffic on that port.

**Solution:**

Add the port:

```bash
firewall-cmd --permanent --add-port=8080/tcp
```

Reload:

```bash
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --list-ports
```

Expected output should include:

```text
8080/tcp
```

---

### Issue 6.3: Removing an unnecessary firewall port

If you no longer need port 8080:

```bash
firewall-cmd --permanent --remove-port=8080/tcp
```

Reload:

```bash
firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --list-ports
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 7. Apache Configuration Issues

### Issue 7.1: Apache configuration syntax error

**Error:**

```text
Syntax error on line XX of /etc/httpd/conf/httpd.conf
```

**Possible Causes:**

- Missing closing tags.
- Incorrect directive names.
- Missing quotation marks.
- Incorrect configuration syntax.
- Invalid file paths.

**Diagnosis:**

```bash
httpd -t
```

**Solution:**

Open the reported configuration file:

```bash
vi /etc/httpd/conf/httpd.conf
```

Correct the syntax.

Validate again:

```bash
httpd -t
```

Restart Apache only after successful validation:

```bash
systemctl restart httpd
```

---

### Issue 7.2: Apache does not load a configuration file from conf.d

**Possible Causes:**

- Configuration file has an incorrect extension.
- IncludeOptional directive is missing or modified.
- Syntax error in the additional configuration file.

**Diagnosis:**

```bash
ls -l /etc/httpd/conf.d/
```

Check the IncludeOptional directive:

```bash
grep -i IncludeOptional /etc/httpd/conf/httpd.conf
```

**Solution:**

Create a configuration file:

```bash
vi /etc/httpd/conf.d/mywebsite.conf
```

Example:

```apache
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot "/var/www/mywebsite"

    <Directory "/var/www/mywebsite">
        Require all granted
    </Directory>
</VirtualHost>
```

Validate:

```bash
httpd -t
```

Inspect VirtualHosts:

```bash
httpd -S
```

Restart:

```bash
systemctl restart httpd
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 8. Ngrok Installation and Authentication Issues

### Issue 8.1: ngrok command not found

**Error:**

```text
bash: ngrok: command not found
```

**Possible Causes:**

- ngrok is not installed.
- Installation failed.
- Executable is not available in PATH.

**Diagnosis:**

```bash
which ngrok
```

Check version:

```bash
ngrok version
```

**Solution:**

Install ngrok using the official installation instructions:

<https://ngrok.com/docs/getting-started/>

For RPM-based systems, use the official RPM installation method.

After installation, verify:

```bash
ngrok version
```

---

### Issue 8.2: ngrok authentication failed

**Error:**

```text
ERR_NGROK_4018
```

**Possible Causes:**

- Authentication token is missing.
- Invalid authentication token.
- Incorrect token copied from the dashboard.
- Token belongs to a different or revoked account.

**Solution:**

1. Log in to the ngrok dashboard.
2. Navigate to the authentication token section.
3. Copy the correct token.
4. Configure it:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

Verify the configuration:

```bash
ngrok config check
```

> [!WARNING]
> Never publish your authentication token in GitHub repositories, screenshots, or public documentation.
>
> If a token is exposed, revoke or rotate it through your ngrok account.

---

### Issue 8.3: ngrok configuration file not found

**Diagnosis:**

```bash
ngrok config check
```

The configuration file location depends on the ngrok version and installation environment.

Inspect the configuration location using the ngrok CLI documentation:

<https://ngrok.com/docs/agent/config/>

**Solution:**

Reconfigure the authentication token:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

Then validate:

```bash
ngrok config check
```

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 9. Ngrok Tunnel Issues

<div align="center">
  <img src="../assets/diagrams/ngrok-public-flow.svg" alt="Public Internet Access Using Ngrok Tunnel Flow Diagram" width="100%" />
</div>

<br />

### Issue 9.1: ngrok tunnel starts but website does not load

**Possible Causes:**

- Apache is stopped.
- Incorrect local port specified.
- Apache is listening on a different port.
- Website configuration is incorrect.

**Diagnosis:**

Check HTTPD:

```bash
systemctl status httpd
```

Check listening ports:

```bash
ss -tulnp | grep httpd
```

Test locally:

```bash
curl -I http://localhost:8080
```

**Solution:**

If Apache is listening on port 8080, start ngrok using:

```bash
ngrok http 8080
```

If Apache is listening on port 80:

```bash
ngrok http 80
```

Use the generated HTTPS forwarding URL in your browser.

> [!NOTE]
> **Explanation:** ngrok forwards public requests to the local port specified in the command. If the specified local service is not running, the tunnel cannot serve the website successfully.

---

### Issue 9.2: ngrok reports connection refused

**Possible Causes:**

- No service is listening on the specified port.
- Apache is stopped.
- Wrong port specified in the ngrok command.

**Diagnosis:**

```bash
ss -tulnp
```

Test the local endpoint:

```bash
curl -v http://localhost:8080
```

**Solution:**

Start Apache:

```bash
systemctl start httpd
```

Check the configured listening port:

```bash
grep -i '^Listen' /etc/httpd/conf/httpd.conf
```

Restart Apache:

```bash
systemctl restart httpd
```

Start the correct tunnel:

```bash
ngrok http 8080
```

---

### Issue 9.3: Public ngrok URL is no longer working

**Possible Causes:**

- ngrok process was stopped.
- Terminal session was closed.
- Tunnel expired or disconnected.
- The forwarding URL changed.
- Local Apache service is unavailable.

**Solution:**

Check Apache:

```bash
systemctl status httpd
```

Start ngrok again:

```bash
ngrok http 8080
```

Copy the newly generated forwarding URL.

> [!IMPORTANT]
> With standard temporary ngrok endpoints, the public URL can change between tunnel sessions.

---

### Issue 9.4: ngrok works locally but public URL is inaccessible

**Diagnosis:**

First test the local website:

```bash
curl -I http://localhost:8080
```

Check ngrok terminal output.

Check Apache error logs:

```bash
tail -f /var/log/httpd/error_log
```

Check whether the ngrok agent is running:

```bash
pgrep -a ngrok
```

**Solution:**

Ensure:

1. Apache is running.
2. The local website is accessible.
3. ngrok is authenticated.
4. The tunnel targets the correct port.
5. The ngrok agent has outbound internet connectivity.

> [!NOTE]
> Remember that ngrok establishes an outbound connection, so you normally do not need to open the Apache port on your router or public firewall just to use the tunnel.

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 10. Log Monitoring and Debugging

Logs are one of the most important tools for Linux System Administrators.

Apache maintains two primary logs.

### 10.1 Access Log

**Location:**

```text
/var/log/httpd/access_log
```

Displays incoming HTTP requests and their response status codes.

View logs:

```bash
cat /var/log/httpd/access_log
```

Monitor logs in real time:

```bash
tail -f /var/log/httpd/access_log
```

Example:

```text
192.168.1.10 - - "GET /index.html HTTP/1.1" 200
```

HTTP status code examples:

| Status Code | Meaning |
|---|---|
| `200` | Successful request |
| `301` | Permanent redirect |
| `403` | Forbidden |
| `404` | Not Found |
| `500` | Internal Server Error |
| `503` | Service Unavailable |

### 10.2 Error Log

**Location:**

```text
/var/log/httpd/error_log
```

Contains Apache errors and diagnostic information.

View:

```bash
cat /var/log/httpd/error_log
```

Monitor:

```bash
tail -f /var/log/httpd/error_log
```

### 10.3 Systemd Logs

Check HTTPD logs:

```bash
journalctl -u httpd
```

Show recent entries:

```bash
journalctl -u httpd -n 50
```

Follow logs live:

```bash
journalctl -u httpd -f
```

> [!TIP]
> **Best Practice:** When Apache fails to start or a website becomes unavailable, check the HTTPD service status, Apache error log, and systemd journal before changing configuration.

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## 11. Quick Troubleshooting Commands

| Task | Command |
|---|---|
| Check HTTPD status | `systemctl status httpd` |
| Start HTTPD | `systemctl start httpd` |
| Restart HTTPD | `systemctl restart httpd` |
| Reload HTTPD | `systemctl reload httpd` |
| Enable at boot | `systemctl enable httpd` |
| Check Apache version | `httpd -v` |
| Validate configuration | `httpd -t` |
| Show VirtualHosts | `httpd -S` |
| Check listening ports | `ss -tulnp` |
| Check port 80 | `ss -tulnp \| grep ':80'` |
| Check port 8080 | `ss -tulnp \| grep ':8080'` |
| Test website | `curl -I http://localhost` |
| Check server IP | `hostname -I` |
| Check firewall | `firewall-cmd --list-all` |
| Open HTTP service | `firewall-cmd --permanent --add-service=http` |
| Open custom port | `firewall-cmd --permanent --add-port=8080/tcp` |
| Reload firewall | `firewall-cmd --reload` |
| Check SELinux | `getenforce` |
| Check file context | `ls -lZ /var/www/html` |
| Restore SELinux context | `restorecon -Rv /var/www/html` |
| Check Apache access log | `tail -f /var/log/httpd/access_log` |
| Check Apache error log | `tail -f /var/log/httpd/error_log` |
| Check HTTPD journal | `journalctl -xeu httpd` |
| Check ngrok version | `ngrok version` |
| Check ngrok config | `ngrok config check` |
| Start ngrok tunnel | `ngrok http 80` |
| Start tunnel on 8080 | `ngrok http 8080` |

<p align="right"><a href="#table-of-contents">↑ Back to Table of Contents</a></p>

---

## Important Troubleshooting Workflow

When a website is not accessible, follow this diagnostic sequence instead of randomly changing configurations.

```mermaid
flowchart LR
    S1["1. Service<br/>systemctl status"] --> S2["2. Port<br/>ss -tulnp"]
    S2 --> S3["3. Config<br/>httpd -t"]
    S3 --> S4["4. Files<br/>DocumentRoot"]
    S4 --> S5["5. Permissions<br/>755 / 644"]
    S5 --> S6["6. SELinux<br/>ls -Z / restorecon"]
    S6 --> S7["7. Firewall<br/>firewall-cmd"]
    S7 --> S8["8. Network<br/>IP / Routing"]
    S8 --> S9["9. Logs<br/>error_log / access_log"]
    S9 --> S10["10. Ngrok<br/>Tunnel Target Port"]
```

1. **Check the service:** Is HTTPD running?
2. **Check the port:** Is Apache listening on the expected TCP port?
3. **Check the configuration:** Does `httpd -t` return `Syntax OK`?
4. **Check the website:** Does the DocumentRoot contain the correct files?
5. **Check permissions:** Can Apache read the website files?
6. **Check SELinux:** Are the correct security contexts applied?
7. **Check firewalld:** Is the required port or HTTP service allowed?
8. **Check networking:** Can another machine reach the server?
9. **Check logs:** What do Apache's access and error logs report?
10. **Check ngrok:** Is the tunnel targeting the correct local port?

### Final Note

This troubleshooting guide is intended as a practical reference for Linux System Administrators working with Apache HTTPD, static website hosting, Linux networking, SELinux, firewalld, and ngrok.

> [!CAUTION]
> **Security Reminder:**
> - Do not disable SELinux or firewalld as a permanent troubleshooting solution.
> - Avoid running Apache with unnecessarily broad file permissions.
> - Never expose sensitive files or administrative interfaces through public tunnels.
> - Never commit ngrok authentication tokens to GitHub.
> - Use HTTPS and appropriate authentication for applications handling sensitive information.

### Official References

- **Apache HTTP Server:** <https://httpd.apache.org/docs/>
- **Red Hat Documentation:** <https://docs.redhat.com/>
- **firewalld Documentation:** <https://firewalld.org/documentation/>
- **SELinux Project:** <https://github.com/SELinuxProject>
- **ngrok Documentation:** <https://ngrok.com/docs/>

---

<div align="center">

[← Back to README](../README.md) • [Full Lab Guide](apache-httpd-static-website-ngrok-lab.md) • [↑ Back to Top](#apache-httpd-static-website--ngrok--troubleshooting-guide)

</div>