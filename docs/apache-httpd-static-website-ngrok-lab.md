> **Navigation:** [← Back to README](../README.md) • [Troubleshooting Guide](troubleshooting.md)

# Apache HTTPD Static Website Lab: Install, Secure, and Publish with ngrok

> A hands-on Linux System Administrator lab for **RHEL**, **CentOS Stream**, and **Fedora**. Install Apache HTTP Server (`httpd`), host a static website, configure SELinux and firewalld, and expose the site to the internet with ngrok.

| Field | Details | 
| ----- | ----- | 
| **Audience** | Beginners who know basic Linux commands and want to learn Apache administration | 
| **Distributions** | RHEL 9 / 10, CentOS Stream 9 / 10, Fedora (current releases: 44 and 45 at the time of writing) | 
| **Package manager** | `dnf` | 
| **Estimated time** | 60–90 minutes | 
| **Last reviewed** | 28 November 2026. The ngrok steps were checked against ngrok's official documentation. | 

## Table of Contents

| Phase | Sections | 
| ----- | ----- | 
| **Phase 1 • Foundations & Setup** | [Conventions Used in This Guide](#conventions-used-in-this-guide) • [1. Introduction](#1-introduction) • [2. Lab Environment and Prerequisites](#2-lab-environment-and-prerequisites) • [3. Installing Apache HTTPD](#3-installing-apache-httpd) | 
| **Phase 2 • Configuration & Hosting** | [4. Understanding HTTPD Configuration Files and Directories](#4-understanding-httpd-configuration-files-and-directories) • [5. Understanding and Modifying httpd.conf](#5-understanding-and-modifying-httpdconf) • [6. Hosting a Static Website](#6-hosting-a-static-website) | 
| **Phase 3 • Security, Networking & Public Access** | [7. SELinux Configuration](#7-selinux-configuration) • [8. Configuring firewalld](#8-configuring-firewalld) • [9. Accessing the Website Through a Browser](#9-accessing-the-website-through-a-browser) • [10. Installing and Configuring ngrok](#10-installing-and-configuring-ngrok) | 
| **Phase 4 • Practical Lab, Diagnostics & Interview Prep** | [11. Complete End-to-End Practical Lab](#11-complete-end-to-end-practical-lab) • [12. Troubleshooting Guide](#12-troubleshooting-guide) • [13. Important Linux Commands Cheat Sheet](#13-important-linux-commands-cheat-sheet) • [14. Interview Questions and Answers](#14-interview-questions-and-answers) • [15. How to Explain This Lab in an Interview](#15-how-to-explain-this-lab-in-an-interview) • [References](#references) | 

## Conventions Used in This Guide

### Root vs. sudo

Most commands in this lab change the system, so they need administrator rights. There are two ways to get them. Pick one and stay consistent.

| Method | How it looks | When to use it | 
| ----- | ----- | ----- | 
| **`sudo` (used in this guide)** | `sudo dnf install -y httpd` | You are logged in as a normal user with sudo rights. Each privileged command is prefixed with `sudo`, which is auditable and follows least privilege. | 
| **Root shell** | Run `sudo -i` once, then `dnf install -y httpd` | You are logged in as `root`. Run the same commands **without** the `sudo` prefix. | 
| **No prefix** | `curl -I http://localhost` | The command needs no privileges, or it **must not** run as root. All `ngrok` commands belong here. | 

> \[!NOTE\]
> Writing files uses `sudo tee` in this guide instead of `sudo echo "text" > file`. In the second form the **redirection** (`>`) is performed by your unprivileged shell, so it fails with "Permission denied" even though `echo` runs under `sudo`.

### Placeholders

Text in angle brackets is a placeholder that you must replace with your own value, for example `<server-ip>`. Everything else can be copied and pasted as is.

### Callouts

> \[!NOTE\]
> Useful background information.

> \[!TIP\]
> A shortcut or good habit.

> \[!WARNING\]
> Something that commonly breaks or has a security impact.

[↑ Back to Table of Contents](#table-of-contents)

## 1. Introduction

### 1.1 What is Apache HTTP Server?

**Apache HTTP Server** is a free, open-source web server maintained by the Apache Software Foundation. It has been in production since 1995. A web server is a program that listens on a network port, accepts requests from clients such as browsers, and returns web content: HTML pages, stylesheets, scripts, images, or the output of an application.

Apache is **modular**. The core is small, and features such as TLS (`mod_ssl`), URL rewriting (`mod_rewrite`), and HTTP/2 (`mod_http2`) are loaded as modules only when needed.

### 1.2 What is HTTPD?

`httpd` is the name of the Apache **daemon** (the background process) on RHEL-family systems. The same name is used for the package, the binary, and the systemd service.

| Item | Name on RHEL / CentOS Stream / Fedora | Name on Debian / Ubuntu | 
| ----- | ----- | ----- | 
| Package | `httpd` | `apache2` | 
| Service | `httpd.service` | `apache2.service` | 
| Main config | `/etc/httpd/conf/httpd.conf` | `/etc/apache2/apache2.conf` | 
| Default web root | `/var/www/html` | `/var/www/html` | 

### 1.3 How does a web server work?

1. The server starts and **listens** on a TCP port (80 for HTTP, 443 for HTTPS).

2. A client connects and sends an **HTTP request** such as `GET /index.html`.

3. The server maps the URL to a file or to application code, using its configuration.

4. The server sends back an **HTTP response**: a status code (`200 OK`, `404 Not Found`, `403 Forbidden`), headers, and the content.

5. The server records the request in its **access log** and any problem in its **error log**.

### 1.4 Apache HTTP Server vs. Nginx

| Aspect | Apache HTTP Server (`httpd`) | Nginx | 
| ----- | ----- | ----- | 
| Architecture | Multi-Processing Modules (MPMs): `event` (default on RHEL-family), `worker`, `prefork` | Event-driven, asynchronous master/worker model | 
| Configuration | Hierarchical, with optional per-directory overrides through `.htaccess` | Central configuration only, no `.htaccess` | 
| Modules | Loaded at runtime with `LoadModule` | Compiled in, or loaded as dynamic modules | 
| Dynamic content | Handlers and modules, or `mod_proxy_fcgi` to PHP-FPM | Proxies to PHP-FPM or application servers | 
| Typical strengths | Flexibility, mature module ecosystem, easy per-site overrides | Very high concurrency at low memory, reverse proxy and load balancing | 
| Service name | `httpd` | `nginx` | 

Both are excellent. Apache is common in traditional Linux hosting and enterprise environments, and Nginx is common as a reverse proxy in front of applications. Both are available in the RHEL-family repositories.

### 1.5 What is a static website?

A **static website** consists of files that the server sends exactly as they are stored: HTML, CSS, JavaScript, and images. The server does no processing per request. A **dynamic website** builds each page at request time, using PHP, Python, a database, or similar.

| Aspect | Static | Dynamic | 
| ----- | ----- | ----- | 
| Content | Fixed files | Generated per request | 
| Server needs | Just a web server | Web server plus runtime and often a database | 
| Speed and security | Fast, small attack surface | Slower, larger attack surface | 
| Example | Portfolio, documentation, landing page | Online shop, forum, dashboard | 

### 1.6 Client–server request architecture

```
flowchart LR
    A["Browser (client)"] -->|"1. HTTP request: GET /index.html"| B["Apache httpd (listening on TCP 80)"]
    B -->|"2. Map URL to a file under DocumentRoot"| C[("/var/www/html")]
    C -->|"3. File contents"| B
    B -->|"4. HTTP response: 200 OK + HTML"| A

```

### 1.7 How a browser communicates with an HTTPD server

```
sequenceDiagram
    participant B as Browser
    participant D as DNS server
    participant S as Apache httpd
    B->>D: Resolve www.example.com
    D-->>B: 203.0.113.10
    B->>S: TCP three-way handshake (port 80 or 443)
    B->>S: GET /index.html HTTP/1.1
    S-->>B: 200 OK + index.html
    B->>S: GET /style.css, /script.js, /images/logo.svg
    S-->>B: 200 OK + each file
    Note over B: The browser renders the page

```

A single page view is usually **several** requests: the HTML first, then every CSS, JavaScript, and image file that the HTML references. Each request is a line in `access_log`.

[↑ Back to Table of Contents](#table-of-contents)

## 2. Lab Environment and Prerequisites

### 2.1 What you need

| Requirement | Details | 
| ----- | ----- | 
| Linux machine | RHEL 9/10, CentOS Stream 9/10, or Fedora. A VM is ideal. | 
| Privileges | `root`, or a user with `sudo` rights | 
| Internet access | To download packages and to reach ngrok | 
| Static website | The prepared Northstar website files for Section 11. Section 6 demonstrates how to deploy an existing static website archive. | 
| A browser | On the host system or on another machine on the same network | 
| A second network | A phone on mobile data is perfect for testing the public ngrok URL | 
| ngrok account | Free account at <https://ngrok.com/> (created in [Section 10](#10-installing-and-configuring-ngrok)) | 

### 2.2 Check the distribution and version

```
cat /etc/os-release

```

Look at three fields:

| Field | RHEL | CentOS Stream | Fedora | 
| ----- | ----- | ----- | ----- | 
| `NAME` | `"Red Hat Enterprise Linux"` | `"CentOS Stream"` | `"Fedora Linux"` | 
| `ID` | `"rhel"` | `"centos"` | `fedora` | 
| `VERSION_ID` | `"9.x"` or `"10.x"` | `"9"` or `"10"` | `44` or `45` | 

### 2.3 Check the system IP address

```
ip addr
hostname -I

```

* `ip addr` lists every network interface and its addresses. Look for the `inet` line of your main interface, for example `inet 192.168.1.100/24` on `ens160` or `enp0s3`.

* `hostname -I` prints only the assigned IP addresses, separated by spaces.

```
192.168.1.100

```

For a shorter view, use `ip -4 -br addr`.

> \[!TIP\]
> If `hostname -I` prints several addresses (Docker, libvirt, VPN), pick the one on the same network as your client machine.

### 2.4 Confirm sudo rights and internet access

```
sudo id
getent hosts ngrok.com
curl -sI https://ngrok.com

```

`sudo id` should print `uid=0(root)`. `getent hosts` proves that DNS works, and `curl -sI` proves that outbound HTTPS works. The first line of the curl output should look like `HTTP/2 200` or a `3xx` redirect.

### 2.5 Differences between RHEL, CentOS Stream, and Fedora

The Apache commands in this lab are the same on all three distributions. These are the differences that matter to you.

| Area | RHEL | CentOS Stream | Fedora | 
| ----- | ----- | ----- | ----- | 
| Subscription | **Required** to use the official repositories. Free Developer subscription available. Run `sudo subscription-manager register` | None | None | 
| Release model | Stable major versions with long support | Rolling "preview" of the next RHEL minor release | New release roughly every 6 months, each supported about 13 months | 
| `dnf` version | DNF 4 | DNF 4 | DNF 5 (since Fedora 41) | 
| `httpd` package | `httpd` (in AppStream) | `httpd` (in AppStream) | `httpd` | 
| Apache version | 2.4.x, fixed per major release (security fixes are backported) | 2.4.x | 2.4.x, usually the newest | 
| Apache user and group | `apache` / `apache` | `apache` / `apache` | `apache` / `apache` | 
| Default `firewalld` zone | `public` | `public` | `FedoraWorkstation` (Workstation edition) or `FedoraServer` (Server edition) | 
| SELinux | Enforcing | Enforcing | Enforcing | 
| Default test page branding | Red Hat | CentOS | Fedora | 

> \[!NOTE\]
> On **RHEL**, `dnf` cannot see `httpd` until the system is registered. If `sudo dnf install httpd` says "No match for argument", run `sudo subscription-manager register` and try again.

> \[!NOTE\]
> `dnf` is `dnf4` on RHEL and CentOS Stream and `dnf5` on current Fedora. The commands used in this lab (`update`, `install`, `remove`, `list`) work in both. Check which one you have with `dnf --version`.

[↑ Back to Table of Contents](#table-of-contents)

## 3. Installing Apache HTTPD

At the end of this section, Apache is installed, running, enabled at boot, and listening on port 80.

### 3.1 Update the package metadata and installed packages

```
sudo dnf update -y

```

* `dnf update` refreshes repository metadata and upgrades installed packages. On DNF, `update` is an alias of `upgrade`.

* `-y` answers "yes" to the confirmation prompt automatically.

* Starting from a fully updated system avoids installing older versions of dependencies.

> \[!TIP\]
> If a new kernel was installed, reboot with `sudo reboot` before continuing.

### 3.2 Install the httpd package

```
sudo dnf install -y httpd

```

This installs the web server and its dependencies. Confirm it:

```
rpm -q httpd

```

```
httpd-2.4.<minor>-<release>.<dist>.x86_64

```

### 3.3 Check the installed version

```
sudo httpd -v

```

```
Server version: Apache/2.4.<minor> (Red Hat Enterprise Linux)
Server built:   <build date>

```

The text in parentheses shows your distribution: `(Red Hat Enterprise Linux)`, `(CentOS Stream)`, or `(Fedora Linux)`.

### 3.4 Start the HTTPD service

```
sudo systemctl start httpd

```

`systemctl start` starts the service **now**. It does not make it start at boot.

### 3.5 Enable HTTPD at boot

```
sudo systemctl enable httpd

```

`systemctl enable` creates the symlink that makes systemd start `httpd` on every boot.

> \[!TIP\]
> `sudo systemctl enable --now httpd` does both steps in one command.

### 3.6 Check the service status

```
sudo systemctl status httpd

```

```
● httpd.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; preset: disabled)
     Active: active (running) since <date and time>
       Docs: man:httpd.service(8)
   Main PID: <pid> (httpd)
     Status: "Total requests: 0; Idle/Busy workers 100/0;Requests/sec: 0; Bytes served/sec:   0 B/sec"

```

Look for `enabled` (starts at boot) and `active (running)`. Press `q` to leave the status view.

### 3.7 Verify that HTTPD is listening on port 80

```
sudo ss -tulnp | grep httpd

```

| Option | Meaning | 
| ----- | ----- | 
| `-t` | TCP sockets | 
| `-u` | UDP sockets (Apache does not use UDP by default, so none will match) | 
| `-l` | Listening sockets only | 
| `-n` | Show numeric ports instead of service names | 
| `-p` | Show the owning process (needs `sudo` to see processes you do not own) | 

```
tcp   LISTEN 0      511                *:80              *:*    users:(("httpd",pid=1234,fd=4),("httpd",pid=1233,fd=4),("httpd",pid=1232,fd=4),("httpd",pid=1231,fd=4))

```

`*:80` means "port 80 on all network interfaces". `sudo ss -tlnp | grep httpd` gives the same result for TCP only.

### 3.8 First test

```
curl -I http://localhost

```

```
HTTP/1.1 403 Forbidden
Date: <date>
Server: Apache/2.4.<minor> (Red Hat Enterprise Linux)

```

> \[!NOTE\]
> A **403** here is normal on a fresh install. The default `welcome.conf` returns the **Apache Test Page** with a `403` status because `/var/www/html` is empty. It disappears as soon as you add an `index.html`.

> \[!WARNING\]
> Installing and starting Apache does **not** open the firewall. The test above works because it runs on the same machine. Other machines are blocked until you configure `firewalld` in [Section 8](#8-configuring-firewalld).

[↑ Back to Table of Contents](#table-of-contents)

## 4. Understanding HTTPD Configuration Files and Directories

Knowing **where things live** is the most important skill in Apache administration. Almost every problem is solved by finding the right file or log.

### 4.1 Layout of `/etc/httpd/` (abbreviated)

```
/etc/httpd/
├── conf/
│   └── httpd.conf          <- the main configuration file
├── conf.d/                 <- drop-in configuration files (*.conf)
│   ├── autoindex.conf
│   ├── userdir.conf
│   └── welcome.conf        <- produces the "Apache Test Page"
├── conf.modules.d/         <- LoadModule files (*.conf)
│   ├── 00-base.conf
│   ├── 00-mpm.conf
│   └── ...
├── logs    -> /var/log/httpd       (symlink)
├── modules -> /usr/lib64/httpd/modules   (symlink)
└── run     -> /run/httpd           (symlink)

```

The exact file list varies with the installed packages. For example, `mod_ssl` adds `conf.d/ssl.conf`.

### 4.2 What each file and directory does

| Path | Purpose | When an administrator modifies it | 
| ----- | ----- | ----- | 
| `/etc/httpd/` | The **ServerRoot**. Parent of all Apache configuration. Relative paths in the config are relative to it. | Rarely. You navigate through it, but edit files inside it. | 
| `/etc/httpd/conf/httpd.conf` | The **primary** configuration file: global settings such as `Listen`, `ServerName`, `DocumentRoot`, `User`/`Group`, and the include rules. | To change global behavior: port, default document root, server name, logging defaults. | 
| `/etc/httpd/conf.d/` | Extra configuration snippets, loaded automatically. Holds virtual hosts, `ssl.conf`, `welcome.conf`, and per-application settings. | To add a site or an app (create **your own** `.conf` file). Avoid editing files owned by packages. | 
| `/etc/httpd/conf.modules.d/` | Files that load Apache modules with `LoadModule`, and select the MPM. | To enable or disable a module, or to change the MPM. | 
| `/var/www/html/` | The **default DocumentRoot**: the folder that holds the website files. | To publish content in the default location. | 
| `/var/log/httpd/access_log` | One line per request: client IP, time, URL, status code, size. | You **read** it for traffic analysis and to confirm that requests arrive. | 
| `/var/log/httpd/error_log` | Startup messages, warnings, and errors: permission problems, config issues, denied requests. | You **read** it first when something fails. | 
| `/usr/lib/systemd/system/httpd.service` | The systemd unit shipped by the package: how the service starts, stops, and reloads. | Do **not** edit it. Run `sudo systemctl edit httpd` to create an override in `/etc/systemd/system/httpd.service.d/`. | 

### 4.3 Which file holds the primary configuration?

`/etc/httpd/conf/httpd.conf`. It is the only file Apache reads directly. Every other file is loaded because `httpd.conf` says so.

### 4.4 How Apache loads additional configuration files

Near the top and bottom of `httpd.conf` you will find:

```
Include conf.modules.d/*.conf
...
IncludeOptional conf.d/*.conf

```

* Paths are relative to `ServerRoot` (`/etc/httpd`).

* Files are loaded in **alphabetical order**, which is why many files start with numbers such as `00-` or `10-`.

* `Include` fails if the pattern matches nothing. `IncludeOptional` does not, so it is safe for `conf.d/`, which can be empty.

* `conf.d/` is read **last**. A directive in a drop-in file can therefore override a directive in `httpd.conf` (for single-value directives such as `DocumentRoot`).

See the full list of files that Apache actually loads:

```
sudo httpd -t -D DUMP_INCLUDES

```

### 4.5 Why additional configuration files go in `conf.d/`

* **Safe upgrades.** `httpd.conf` is a package-managed file. If you edit it and the package updates, `dnf` saves the new default as `httpd.conf.rpmnew` and you must merge changes by hand. Your own files in `conf.d/` are never touched.

* **Modularity.** One file per site or application is easy to read, copy, disable (rename it to `.conf.disabled`), and keep in version control.

* **Less risk.** A mistake in one small file is easier to find than one in a 600-line file.

### 4.6 What are Apache Virtual Hosts?

A **Virtual Host** lets **one** Apache instance serve **many** websites. Apache chooses the site by the IP address, the port, and the `Host:` header that the browser sends, so `www.site-a.com` and `www.site-b.com` can share one server and one IP address. You will configure one in [Section 5.4](#54-virtual-hosts).

### 4.7 Where are website files, and where are the logs?

| What | Default location | 
| ----- | ----- | 
| Website files | `/var/www/html/` | 
| CGI scripts | `/var/www/cgi-bin/` | 
| Access log | `/var/log/httpd/access_log` | 
| Error log | `/var/log/httpd/error_log` | 
| Service log (systemd) | `sudo journalctl -u httpd` | 

Watch logs live while testing:

```
sudo tail -f /var/log/httpd/access_log /var/log/httpd/error_log

```

Press `Ctrl+C` to stop.

[↑ Back to Table of Contents](#table-of-contents)

## 5. Understanding and Modifying httpd.conf

> \[!NOTE\]
> **How Sections 5 to 9 fit together.** They build on each other on a single machine. Section 5.2 changes the port to **8080** and Section 5.3 changes the DocumentRoot to **/var/www/mywebsite**. Keep these changes for Sections 6 to 9. Section 6 is a separate exercise for deploying an existing static website. [Section 11](#11-complete-end-to-end-practical-lab) is the end-to-end deployment of the prepared Northstar website, using the directory that contains its `index.html` (shown as `/var/www/html` in the example).

> \[!TIP\]
> Before editing any file, make a backup that preserves permissions and the SELinux context:
>
> ```
> sudo cp -p /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
> 
> ```

### 5.1 Server configuration directives

Show the key lines of the default file:

```
grep -E '^(ServerRoot|Listen|Include|ServerAdmin|#ServerName|DocumentRoot|IncludeOptional)' /etc/httpd/conf/httpd.conf

```

```
ServerRoot "/etc/httpd"
Listen 80
Include conf.modules.d/*.conf
ServerAdmin root@localhost
#ServerName www.example.com:80
DocumentRoot "/var/www/html"
IncludeOptional conf.d/*.conf

```

| Directive | Default | Purpose | 
| ----- | ----- | ----- | 
| `ServerRoot` | `"/etc/httpd"` | Base directory for Apache's own files (`conf/`, `logs/`, `modules/`). It is **not** where the website lives. | 
| `Listen` | `80` | The IP address and/or port Apache binds to. No `Listen` means no web server. | 
| `ServerAdmin` | `root@localhost` | The administrator's email shown on some error pages. Set it to a real address in production. | 
| `ServerName` | commented out | The hostname that the server uses to identify itself. It is used for virtual host matching and self-referencing URLs. If it is missing, Apache warns at every check. | 
| `IncludeOptional` | `conf.d/*.conf` | Loads other config files. No error if nothing matches. | 

#### Fix the `AH00558` warning

Without `ServerName`, `httpd -t` prints this warning:

```
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using fe80::a00:27ff:fe4e:66a1. Set the 'ServerName' directive globally to suppress this message
Syntax OK

```

Set a global `ServerName` in your own drop-in file (use your real hostname in production):

```
echo "ServerName localhost" | sudo tee /etc/httpd/conf.d/00-servername.conf > /dev/null
sudo httpd -t

```

```
Syntax OK

```

### 5.2 Changing the default HTTP port from 80 to 8080

**Why change it?** Port 80 may already be used by another service, a policy may require a non-standard port, or you may run several web servers on one host.

**Step 1. Locate the `Listen` directive**

```
grep -n '^Listen' /etc/httpd/conf/httpd.conf

```

```
<line>:Listen 80

```

**Step 2. Modify the configuration**

Edit with `sudo vi /etc/httpd/conf/httpd.conf` (or `sudo nano`) and change the line, or do it with one command:

```
sudo cp -p /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
sudo sed -i 's/^Listen 80$/Listen 8080/' /etc/httpd/conf/httpd.conf
grep -n '^Listen' /etc/httpd/conf/httpd.conf

```

```
<line>:Listen 8080

```

**Step 3. Understand the `Listen` directive**

| Form | Meaning | 
| ----- | ----- | 
| `Listen 8080` | Port 8080 on **all** IPv4 and IPv6 addresses | 
| `Listen 192.168.1.100:8080` | Port 8080 on **one** address only | 
| `Listen 127.0.0.1:8080` | Reachable **only from the server itself** | 
| Several `Listen` lines | Apache listens on every port listed, for example `Listen 80` and `Listen 8080` | 

**Step 4. Validate the configuration**

```
sudo httpd -t

```

```
Syntax OK

```

`httpd -t` parses all configuration files **without** touching the running service. Make this a habit: never restart Apache before you see `Syntax OK`.

**Step 5. Restart HTTPD**

```
sudo systemctl restart httpd

```

| Command | What it does | Use it for | 
| ----- | ----- | ----- | 
| `systemctl reload httpd` | Graceful reload. Apache re-reads the config. Existing requests finish and no downtime occurs. | Content, `DocumentRoot`, virtual host, and most directive changes | 
| `systemctl restart httpd` | Stops and starts the service. Connections drop briefly. | `Listen` (port) changes, module changes, anything unclear | 

**Step 6. Verify the listening port**

```
sudo ss -tulnp | grep httpd

```

```
tcp   LISTEN 0      511                *:8080            *:*    users:(("httpd",pid=2345,fd=4),...)

```

Port 80 is no longer listed. Test locally:

```
curl -I http://localhost:8080

```

**Step 7. What happens when the firewall is not configured for the new port?**

* Apache **is** listening, and `curl http://localhost:8080` works on the server itself.

* From **another machine** the connection fails, because `firewalld` still allows only the ports and services in its rules.

```
curl: (7) Failed to connect to 192.168.1.100 port 8080: No route to host

```

Depending on the zone's target and any network firewall in between, you may see `No route to host` or a timeout. `Connection refused` is different. It means the packet **did** reach the server but nothing was listening on that port. Fix the firewall in [Section 8](#8-configuring-firewalld).

> \[!NOTE\]
> **SELinux and ports.** By default, SELinux lets `httpd` bind to ports 80, 81, 443, 488, 8008, 8009, 8443, 9000, and 8080. If you choose a different port (for example 8888), label it first:
>
> ```
> sudo semanage port -a -t http_port_t -p tcp 8888
> 
> ```
>
> Check the current list with `sudo semanage port -l | grep -E 'http_port_t|http_cache_port_t'`. The `semanage` tool is installed in [Section 7](#7-selinux-configuration).

**Keep port 8080 for the rest of this guide.**

### 5.3 Changing the DocumentRoot

**What is DocumentRoot?** It is the directory on disk that corresponds to the URL `/`. A request for `http://server/about.html` makes Apache look for `<DocumentRoot>/about.html`. Visitors never see the path itself.

**Default:** `/var/www/html` • **New:** `/var/www/mywebsite`

**Step 1. Create the new directory**

```
sudo mkdir -p /var/www/mywebsite
echo "<h1>DocumentRoot test</h1>" | sudo tee /var/www/mywebsite/index.html > /dev/null

```

**Step 2. Edit `httpd.conf`**

Change **two** places: the `DocumentRoot` line and the matching `<Directory>` block. You can edit by hand, or run this command (it is safe to run more than once):

```
sudo sed -i \
  -e 's|^DocumentRoot "/var/www/html"|DocumentRoot "/var/www/mywebsite"|' \
  -e 's|^<Directory "/var/www/html">|<Directory "/var/www/mywebsite">|' \
  /etc/httpd/conf/httpd.conf
grep -nE '^(DocumentRoot|<Directory "/var/www/mywebsite">)' /etc/httpd/conf/httpd.conf

```

```
<line>:DocumentRoot "/var/www/mywebsite"
<line>:<Directory "/var/www/mywebsite">

```

**The complete relevant configuration after the change**

```
# The directory out of which Apache serves your documents.
DocumentRoot "/var/www/mywebsite"

# Relax access to content within /var/www (shipped default).
<Directory "/var/www">
    AllowOverride None
    Require all granted
</Directory>

# Rules for the NEW document root.
<Directory "/var/www/mywebsite">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
    DirectoryIndex index.html
</Directory>

```

> \[!NOTE\]
> The default file has `Options Indexes FollowSymLinks` in this block. The example above uses `-Indexes` to **disable directory listings**. A visitor who requests a folder without an `index.html` then gets `403 Forbidden` instead of a list of your files.

**Step 3. Validate and reload**

```
sudo httpd -t
sudo systemctl reload httpd
curl http://localhost:8080

```

```
<h1>DocumentRoot test</h1>

```

**The directives explained**

| Directive | What it does | Why it matters | 
| ----- | ----- | ----- | 
| `DocumentRoot` | Maps the URL `/` to a directory on disk | The server returns files from here | 
| `<Directory "path">` | Starts a block of rules that apply to that directory and everything below it | Access control and options are attached to **filesystem paths** | 
| `Options` | Enables or disables per-directory features. `Indexes` shows a file list when there is no index file. `FollowSymLinks` follows symbolic links. | `-Indexes` prevents accidental exposure of file lists | 
| `AllowOverride` | Which settings `.htaccess` files may override. `None` ignores `.htaccess` completely. | `None` is faster (no lookup in every directory) and safer. Use it for static sites. | 
| `Require all granted` | Apache 2.4 authorization: allow every client. Alternatives: `Require all denied`, `Require ip 192.168.1.0/24`. | Without a granting rule, the request is denied | 
| `DirectoryIndex` | The file served when the URL names a directory, in order of preference, for example `DirectoryIndex index.html index.htm` | Controls what `/` returns | 

**Why must the `<Directory>` block match the new document root?**

Apache's default configuration starts with a deny-by-default rule:

```
<Directory />
    AllowOverride none
    Require all denied
</Directory>

```

Access is granted only to the directories that you **explicitly** open with `Require all granted`. If `DocumentRoot` points to a folder that no `<Directory>` block covers, Apache denies the request with `403 Forbidden` and logs `AH01630: client denied by server configuration`. That is why the `<Directory>` path must be the new document root, or a parent of it that already grants access.

> \[!NOTE\]
> `/var/www/mywebsite` is **already** covered by the shipped `<Directory "/var/www">` block. Keep a dedicated, explicit block anyway. It documents your intent and keeps working if the default block changes. If you place the site **outside** `/var/www`, for example `/data/mywebsite`, the dedicated block is **mandatory**, and so is an SELinux label ([Section 7](#7-selinux-configuration)).

### 5.4 Virtual Hosts

**What are they and why use them?** A virtual host defines an independent website inside one Apache server, with its own domain name, document root, and logs. One server can therefore host `www.company.com`, `blog.company.com`, and `intranet.company.com`.

**A basic VirtualHost for a static website** (reference example, not required for the lab). Create `/etc/httpd/conf.d/mywebsite.conf`:

```
sudo tee /etc/httpd/conf.d/mywebsite.conf > /dev/null << 'EOF'
<VirtualHost *:8080>
    ServerName www.mywebsite.local
    ServerAlias mywebsite.local
    ServerAdmin webmaster@mywebsite.local
    DocumentRoot "/var/www/mywebsite"

    <Directory "/var/www/mywebsite">
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog  "logs/mywebsite_error.log"
    CustomLog "logs/mywebsite_access.log" combined
</VirtualHost>
EOF
sudo httpd -t
sudo httpd -S
sudo systemctl reload httpd

```

`httpd -S` prints how Apache interpreted your virtual hosts, which is the best way to debug them.

| Directive | Meaning | 
| ----- | ----- | 
| `<VirtualHost *:8080>` | This block applies to requests that arrive on **any** IP, port 8080. The port must match a `Listen` directive. | 
| `ServerName` | The main hostname for this site. Apache compares it with the browser's `Host:` header. | 
| `ServerAlias` | Additional names for the same site | 
| `DocumentRoot` | The folder that holds **this** site's files | 
| `ErrorLog` | Where this site writes its errors. A relative path such as `logs/...` resolves to `/etc/httpd/logs/` which is `/var/log/httpd/`. | 
| `CustomLog ... combined` | Where this site writes its access log, using the `combined` format (client, time, request, status, size, referrer, user agent) | 

**Test a virtual host without DNS** by sending the `Host:` header yourself:

```
curl -H "Host: www.mywebsite.local" http://localhost:8080

```

> \[!WARNING\]
> With name-based virtual hosts, a request whose `Host:` header matches **no** `ServerName` or `ServerAlias` is served by the **first** virtual host that Apache loads. Public tunnel URLs (Section 10) send their own hostname, so make your site's virtual host the first one loaded (for example by naming the file `00-mywebsite.conf`), or add a matching `ServerAlias`.

> \[!TIP\]
> To keep the lab simple, remove the example virtual host before continuing, because the global `DocumentRoot` already serves the site:
>
> ```
> sudo rm -f /etc/httpd/conf.d/mywebsite.conf
> sudo systemctl reload httpd
> 
> ```

**Editing `httpd.conf` directly vs. a separate file in `conf.d/`**

| Aspect | Edit `httpd.conf` | Separate file in `conf.d/` | 
| ----- | ----- | ----- | 
| Best for | Global settings: `Listen`, `ServerName`, default `DocumentRoot` | Per-site and per-application settings | 
| Package upgrades | A changed file produces `httpd.conf.rpmnew` to merge manually | Your files are never overwritten | 
| Enable / disable | Comment out lines | Rename the file (`.conf` to `.conf.disabled`) | 
| Readability and review | One long file | One short file per purpose | 
| Rollback | Restore a backup | Delete or rename the file | 

The rule of thumb for administrators: **global defaults in `httpd.conf`, everything site-specific in `conf.d/`**. (Debian-family systems use `sites-available/` and `sites-enabled/`. RHEL-family systems use `conf.d/`.)

[↑ Back to Table of Contents](#table-of-contents)

## 6. Hosting a Static Website

This section demonstrates how to host an **existing static website** with Apache. You do not need to write a new `index.html`, stylesheet, JavaScript file, or image for this exercise. Use a website archive that already contains its HTML page and supporting assets. The example below deploys the files to `/var/www/mywebsite` on port 8080.

### 6.1 Step 1. Prepare the website directory

```
sudo mkdir -p /var/www/mywebsite

```

`mkdir -p` creates the directory and any missing parent directories. It does not fail if the directory already exists.

### 6.2 Step 2. Place the existing website files in the directory

Download or copy your prepared static website archive to the Linux machine. Install `unzip` if required:

```
sudo dnf install -y unzip

```

Inspect the archive before extracting it:

```
unzip -l <website-archive.zip>

```

Extract it into the website directory:

```
sudo unzip <website-archive.zip> -d /var/www/mywebsite/

```

Replace `<website-archive.zip>` with the actual archive filename.

If the website is already available in another directory on the same machine, you can copy its contents instead:

```
sudo cp -r /path/to/existing-website/. /var/www/mywebsite/

```

**Why.** A static website is a collection of files prepared in advance. Apache does not create those files; it reads and serves them. Copying the existing website keeps the original HTML, CSS, JavaScript, and image assets together.

### 6.3 Step 3. Verify the website directory structure

The main file Apache normally serves for a directory URL is `index.html`. Check where it was extracted:

```
sudo find /var/www/mywebsite -maxdepth 3 -name index.html -print
sudo ls -la /var/www/mywebsite

```

The `index.html` file should be directly inside `/var/www/mywebsite` for the configuration used in this section. If the archive creates a nested folder, either move the website contents up one level or use that nested folder consistently as the `DocumentRoot` and in the matching `<Directory>` block.

A typical static website may contain:

```
/var/www/mywebsite/
├── index.html
├── style.css
├── script.js
└── assets/
    ├── images/
    └── ...

```

The actual filenames and folders depend on the website you are deploying.

### 6.4 Step 4. Understand the files Apache serves

| File type | Purpose | 
| ----- | ----- | 
| `index.html` | Defines the page structure and content | 
| `.css` files | Control the visual appearance and layout | 
| `.js` files | Add browser-side behavior and interactivity | 
| Images, fonts, icons | Provide visual assets referenced by the HTML and CSS | 

You do not need to edit these files just to host the website. However, if the page loads without styling or images, inspect the paths referenced by the HTML and CSS and confirm that the corresponding files exist in the deployed directory. Linux filenames are case-sensitive.

### 6.5 Step 5. Set suitable ownership and permissions

Apache needs permission to enter the directories and read the website files. For a read-only static website, the files do not need to be owned by the `apache` user.

```
sudo find /var/www/mywebsite -type d -exec chmod 755 {} \;
sudo find /var/www/mywebsite -type f -exec chmod 644 {} \;
ls -la /var/www/mywebsite

```

**Permissions in simple language.** Directories need execute (`x`) permission so Apache can enter them. Website files need read (`r`) permission so Apache can serve them.

| Mode | Symbolic | Meaning | Typical use | 
| ----- | ----- | ----- | ----- | 
| `755` | `rwxr-xr-x` | Owner can read, write, and enter; everyone else can read and enter | Directories | 
| `644` | `rw-r--r--` | Owner can read and write; everyone else can read | HTML, CSS, JavaScript, and image files | 
| `600` | `rw-------` | Only the owner can read and write | Private files, not public website assets | 

Check the full directory path if Apache cannot read a file:

```
namei -l /var/www/mywebsite/index.html

```

Every directory in the path must allow the Apache process to traverse it.

> \[!TIP\]
> **Production hardening.** Keep static website files owned by `root` or a deployment user and readable by Apache. The web server should not have write permission to the website unless the application genuinely needs it.

### 6.6 Step 6. Configure Apache to serve the website

If you completed [Section 5.3](#53-changing-the-documentroot), Apache is already configured to use `/var/www/mywebsite`. Verify that the `DocumentRoot` and matching `<Directory>` block refer to the same directory:

```
grep -nE '^(DocumentRoot|<Directory "/var/www/mywebsite">)' /etc/httpd/conf/httpd.conf

```

The relevant configuration should look like this:

```
DocumentRoot "/var/www/mywebsite"

<Directory "/var/www/mywebsite">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
    DirectoryIndex index.html
</Directory>

```

If the website files are in a different directory, update both paths to match the directory containing `index.html`.

### 6.7 Step 7. Apply the SELinux context

Content stored under `/var/www` should normally have the `httpd_sys_content_t` SELinux type. Reapply the expected labels:

```
sudo restorecon -Rv /var/www/mywebsite
ls -Zd /var/www/mywebsite
ls -Z /var/www/mywebsite

```

**Why.** SELinux checks file labels independently of normal Linux permissions. Apache needs an appropriate label to read the website content. See [Section 7](#7-selinux-configuration) for a deeper explanation.

### 6.8 Step 8. Validate the configuration and restart HTTPD

```
sudo httpd -t
sudo systemctl restart httpd
sudo systemctl is-active httpd

```

Expected:

```
Syntax OK
active

```

### 6.9 Step 9. Test the website locally

```
curl -I http://localhost:8080

```

Expected:

```
HTTP/1.1 200 OK
...
Content-Type: text/html; charset=UTF-8

```

Open `http://localhost:8080` in a browser on the Linux machine and confirm that the page, styling, and images load correctly.

You can also check the Apache access log:

```
sudo tail -n 10 /var/log/httpd/access_log

```

> \[!NOTE\]
> If the page returns `403 Forbidden`, check Linux permissions and SELinux labels. If it returns `404 Not Found`, confirm that the `DocumentRoot` contains `index.html`. If the HTML loads but the styling or images do not, inspect the asset paths and the files in the website directory.

[↑ Back to Table of Contents](#table-of-contents)

## 7. SELinux Configuration

### 7.1 What is SELinux?

**SELinux** (Security-Enhanced Linux) is a **mandatory access control** (MAC) system in the Linux kernel. Normal Linux permissions (owner/group/mode, called DAC) answer "is this *user* allowed?". SELinux adds a second, independent question: "is this *process type* allowed to touch this *file type*?". **Both** checks must pass.

Every process and file has a **label** (security context). The `httpd` process runs in the domain `httpd_t`, and it may read files labeled `httpd_sys_content_t`. Everything else is denied by default. Even if Apache is exploited, the attacker is confined to what `httpd_t` is allowed to do.

### 7.2 SELinux modes

| Mode | Behavior | Use | 
| ----- | ----- | ----- | 
| **Enforcing** | Policy is applied. Violations are **blocked and logged**. | Normal, secure operation. Default on RHEL, CentOS Stream, and Fedora. | 
| **Permissive** | Policy is **not** applied. Violations are **only logged**. | Short-term diagnosis | 
| **Disabled** | SELinux is off and nothing is logged. | Not recommended. Re-enabling later requires a full filesystem relabel and a reboot. | 

### 7.3 How to check SELinux status

```
getenforce
sestatus

```

```
Enforcing

```

```
SELinux status:                 enabled
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing

```

See the labels that Apache and your files use:

```
ps -eZ | grep httpd
ls -Zd /var/www/html /var/www/mywebsite

```

```
system_u:system_r:httpd_t:s0    1234 ?        00:00:00 httpd
system_u:object_r:httpd_sys_content_t:s0 /var/www/html
unconfined_u:object_r:httpd_sys_content_t:s0 /var/www/mywebsite

```

### 7.4 Why changing DocumentRoot may require additional SELinux configuration

A file's label depends on **where it was created** and **how it got there**. The default policy labels everything under `/var/www` as `httpd_sys_content_t`.

| Situation | Resulting label | What to do | 
| ----- | ----- | ----- | 
| New files **created or copied (`cp`)** inside `/var/www/...` | Inherited from the parent folder: `httpd_sys_content_t` | Nothing. Run `restorecon` to be sure. | 
| Files **moved (`mv`)** from your home directory or `/tmp` | Keep the old label, such as `user_home_t` or `tmp_t` | `sudo restorecon -Rv <path>` | 
| A DocumentRoot **outside `/var/www`** (for example `/data/mywebsite`) | `default_t` or another wrong label | `semanage fcontext` **and** `restorecon` | 

#### Demonstration: see an SELinux denial and fix it

```
echo "<h1>I was moved</h1>" > ~/moved.html
sudo mv ~/moved.html /var/www/mywebsite/moved.html
ls -Z /var/www/mywebsite/moved.html
curl -I http://localhost:8080/moved.html

```

```
unconfined_u:object_r:user_home_t:s0 /var/www/mywebsite/moved.html
HTTP/1.1 403 Forbidden

```

The Linux permissions are fine (the file is world-readable), but `httpd_t` is not allowed to read `user_home_t`. Fix it:

```
sudo restorecon -v /var/www/mywebsite/moved.html
curl -I http://localhost:8080/moved.html

```

```
Relabeled /var/www/mywebsite/moved.html from unconfined_u:object_r:user_home_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
HTTP/1.1 200 OK

```

Clean up the test file:

```
sudo rm -f /var/www/mywebsite/moved.html

```

#### Configure SELinux for a custom DocumentRoot outside `/var/www`

This is the full procedure when you use a path such as `/data/mywebsite`:

```
# 1. Install the SELinux management tools (provides semanage)
sudo dnf install -y policycoreutils-python-utils

# 2. Create the directory and a test page
sudo mkdir -p /data/mywebsite
echo "<h1>Custom path</h1>" | sudo tee /data/mywebsite/index.html > /dev/null

# 3. Check the current (wrong) label
ls -Zd /data/mywebsite

# 4. Add a PERMANENT rule: this path and everything below it is web content
sudo semanage fcontext -a -t httpd_sys_content_t "/data/mywebsite(/.*)?"

# 5. APPLY the rule to the existing files
sudo restorecon -Rv /data/mywebsite

# 6. Verify
ls -Zd /data/mywebsite
sudo semanage fcontext -lC

```

```
unconfined_u:object_r:default_t:s0 /data/mywebsite
Relabeled /data/mywebsite from unconfined_u:object_r:default_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
Relabeled /data/mywebsite/index.html from unconfined_u:object_r:default_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
unconfined_u:object_r:httpd_sys_content_t:s0 /data/mywebsite
SELinux fcontext                type               Context

/data/mywebsite(/.*)?           all files          system_u:object_r:httpd_sys_content_t:s0

```

Then point Apache at it in `httpd.conf` with a matching `DocumentRoot "/data/mywebsite"` and `<Directory "/data/mywebsite">` block (Section 5.3), run `sudo httpd -t`, and reload.

| Command | What it does | 
| ----- | ----- | 
| `semanage fcontext -a -t TYPE "REGEX"` | **Records** a permanent labeling rule in the SELinux policy store. It changes **no files** yet. | 
| `restorecon -Rv PATH` | **Applies** the recorded rules to files on disk (`-R` recursive, `-v` verbose). | 
| `chcon -R -t TYPE PATH` | Changes the label **temporarily**. It is lost on a filesystem relabel. Do not use it for permanent fixes. | 

The regular expression `"/data/mywebsite(/.*)?"` means "the directory itself, plus anything below it".

### 7.5 Understanding the `httpd_sys_content_t` context

`httpd_sys_content_t` is the SELinux **type** for **read-only web content**. The full context has four fields, `user:role:type:level`:

```
unconfined_u : object_r : httpd_sys_content_t : s0
   user          role            type             level

```

Only the **type** matters for this lab. Other Apache-related types:

| Type | Used for | 
| ----- | ----- | 
| `httpd_sys_content_t` | Read-only static content (your website) | 
| `httpd_sys_rw_content_t` | Content that Apache must **write** (uploads, caches) | 
| `httpd_sys_script_exec_t` | CGI scripts that Apache may execute | 
| `httpd_log_t` | Apache log files | 
| `httpd_config_t` | Apache configuration files | 

### 7.6 Why disabling SELinux is not the recommended solution

* **It removes a safety net.** SELinux limits the damage of a compromised web server. With it off, a flaw in Apache or a web application can expose the whole system.

* **It hides the real problem.** The fix for "403 because of a wrong label" is a one-line `restorecon`.

* **It is hard to undo.** Going from `disabled` back to `enforcing` forces a complete relabel of the filesystem and a reboot.

* **Many standards require it**, including security baselines and audits.

**Diagnose without disabling.** SELinux logs every denial, even in enforcing mode:

```
sudo ausearch -m avc -ts recent

```

```
type=AVC msg=audit(<epoch>:<id>): avc:  denied  { read } for  pid=<pid> comm="httpd" name="moved.html" scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0

```

Read it as: *"`httpd` (`httpd_t`) tried to `read` a file labeled `user_home_t` and was denied."* The fix is to correct the label.

To confirm that SELinux is the cause **without switching the whole system to permissive**, you can make only the Apache domain permissive for a short test, and then remove the exception:

```
sudo semanage permissive -a httpd_t
# ...repeat the failing request and check whether it now works...
sudo semanage permissive -d httpd_t

```

If the request works in permissive mode, SELinux was the cause, so **fix the label** and then remove the exception.

[↑ Back to Table of Contents](#table-of-contents)

## 8. Configuring firewalld

### 8.1 Why opening a port in Apache is not enough

Apache's `Listen 8080` only opens a socket **inside** the server. Before a packet from the network reaches that socket, the kernel's packet filter (managed by `firewalld`) decides whether to accept it. Two separate layers must both allow the traffic.

```
flowchart LR
    C["Client connects to server:8080"] --> F{"firewalld allows 8080/tcp?"}
    F -- "No" --> X["Rejected or dropped by the kernel firewall"]
    F -- "Yes" --> L{"Is httpd listening on 8080?"}
    L -- "No" --> R["Connection refused"]
    L -- "Yes" --> P{"File permissions and SELinux allow access?"}
    P -- "No" --> D["403 Forbidden"]
    P -- "Yes" --> OK["200 OK"]

```

### 8.2 Check firewalld status

```
sudo systemctl status firewalld
sudo firewall-cmd --state

```

```
running

```

If it is not running, start it **and** enable it at boot (do not leave a server without a firewall):

```
sudo systemctl enable --now firewalld

```

### 8.3 Understanding firewall zones

A **zone** is a named set of rules that represents a **trust level**. Each network interface (or source address) belongs to exactly one zone, and rules you add apply to the zone you name (or to the **default** zone when you name none).

| Zone | Trust | Behavior | 
| ----- | ----- | ----- | 
| `drop` | None | Silently discards all incoming traffic | 
| `block` | None | Rejects incoming traffic with a message | 
| `public` | Low | **Default on RHEL and CentOS Stream.** Only selected services are allowed (SSH, Cockpit, DHCPv6 client). | 
| `home`, `work`, `internal` | Medium | More services are allowed because the network is more trusted | 
| `trusted` | Full | Everything is allowed | 

### 8.4 Check the active zone

```
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all

```

```
public

```

```
public
  interfaces: ens160

```

```
public (default, active)
  target: default
  icmp-block-inversion: no
  interfaces: ens160
  sources:
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:

```

* The **default** zone is where new interfaces go.

* The **active** zone is the zone(s) that currently have an interface or source assigned. **Your rule must be added to the active zone of the interface that receives the traffic.**

> \[!NOTE\]
> **Fedora.** Fedora Workstation uses the `FedoraWorkstation` zone, which already allows ports 1025–65535, so port 8080 may work without any rule. Fedora Server uses `FedoraServer`, which behaves like `public`. Still, add explicit rules. They make the lab work identically everywhere and document your intent.

### 8.5 Allow HTTP traffic on port 80

```
sudo firewall-cmd --permanent --add-service=http

```

* `--add-service=http` opens the ports defined by the predefined `http` service. See what that is with `sudo firewall-cmd --info-service=http` (TCP 80).

* `--permanent` stores the rule on disk so that it survives reboots and reloads. It does **not** change the running firewall yet.

### 8.6 Allow the custom TCP port 8080

```
sudo firewall-cmd --permanent --add-port=8080/tcp

```

Use `--add-port` when no predefined service matches your port.

### 8.7 Reload the firewall rules

```
sudo firewall-cmd --reload

```

`--reload` loads the permanent configuration into the running firewall **without dropping existing connections**.

### 8.8 Verify the firewall configuration

```
sudo firewall-cmd --list-all
sudo firewall-cmd --query-port=8080/tcp
sudo firewall-cmd --query-service=http

```

```
public (default, active)
  ...
  services: cockpit dhcpv6-client http ssh
  ports: 8080/tcp
  ...

```

```
yes
yes

```

### 8.9 Runtime vs. permanent rules

| Aspect | Runtime | Permanent | 
| ----- | ----- | ----- | 
| Added with | `firewall-cmd --add-port=8080/tcp` (no `--permanent`) | `firewall-cmd --permanent --add-port=8080/tcp` | 
| Active immediately? | **Yes** | **No**. Needs `firewall-cmd --reload`. | 
| Survives `--reload` or reboot? | **No** | **Yes** | 
| Best for | Quick tests, temporary access | Real configuration | 

```
# Runtime only: expires on the next reload or reboot (here it also expires on its own after 10 minutes)
sudo firewall-cmd --add-port=8080/tcp --timeout=10m

# Save the CURRENT runtime rules as permanent
sudo firewall-cmd --runtime-to-permanent

```

> \[!WARNING\]
> The classic mistake is to add a rule **without** `--permanent`. It works until the next reboot or `--reload`, then the site mysteriously disappears. The opposite mistake is to add `--permanent` and forget `--reload`, so nothing seems to happen.

### 8.10 Remove a previously added port rule

```
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

```

Remove only what you added. Always `--reload` and verify afterwards.

### 8.11 Rules for a specific zone, and tighter rules

If the interface is in a zone other than the default, name the zone explicitly:

```
sudo firewall-cmd --get-zone-of-interface=<interface>
sudo firewall-cmd --zone=<zone> --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

```

Find `<interface>` with `ip -br addr` (for example `ens160`). To allow port 8080 **only from your local subnet** instead of from everywhere:

```
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="8080" protocol="tcp" accept'
sudo firewall-cmd --reload

```

> \[!IMPORTANT\]
> Do **not** stop or disable `firewalld` to "make it work". Open exactly the port you need. **ngrok does not need any inbound firewall rule**, because the ngrok agent makes an **outbound** connection and then talks to Apache over the loopback interface (Section 10).

[↑ Back to Table of Contents](#table-of-contents)

## 9. Accessing the Website Through a Browser

### 9.1 Ways to reach the website

| URL | Works from | Notes | 
| ----- | ----- | ----- | 
| `http://localhost` | The server only | Port 80 is implied. Works only if Apache listens on 80. | 
| `http://127.0.0.1` | The server only | The IPv4 loopback address. Does not use DNS. | 
| `http://192.168.1.100` | Any machine that can reach the server | The server's **private IP**. Port 80 implied. | 
| `http://192.168.1.100:8080` | Any machine that can reach the server | Needed when Apache listens on the custom port 8080 | 
| `http://localhost:8080` | The server only | Custom port on the same machine | 

Because the lab uses port 8080, you must include `:8080` in every URL. A URL without a port means port 80 and gives "connection refused".

> \[!NOTE\]
> `localhost` can resolve to the IPv4 address `127.0.0.1` or the IPv6 address `::1`. A plain `Listen 8080` serves both. If you ever restrict Apache with `Listen 127.0.0.1:8080`, use `http://127.0.0.1:8080` instead of `localhost`.

### 9.2 Find the server IP address

```
hostname -I
ip -4 -br addr
ip route get 1.1.1.1

```

```
192.168.1.100
ens160           UP             192.168.1.100/24
1.1.1.1 via 192.168.1.1 dev ens160 src 192.168.1.100 uid 1000

```

The `src` address in the last command is the IP that the server uses to reach the internet. It is normally the right one to give to clients.

### 9.3 Why the client and the server must have network connectivity

For the browser to reach `http://192.168.1.100:8080`, the packets must be **routable** between the two machines:

* Both machines are on the same LAN or Wi-Fi network, or a router connects their networks.

* **VMs:** a **NAT** network hides the VM from the LAN. Use **bridged** networking (or port forwarding) so other devices can reach it.

* **Wi-Fi guest networks** often enable *client isolation*, which blocks device-to-device traffic.

* **Cloud servers:** the provider's security group or network ACL must also allow the port.

* A **private IP** (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`) is **not reachable from the internet**. For that you need ngrok (Section 10).

### 9.4 Test from another machine

From a Linux or macOS client:

```
curl -I http://<server-ip>:8080

```

From a Windows client (PowerShell):

```
Test-NetConnection <server-ip> -Port 8080

```

`TcpTestSucceeded : True` means the network path and the firewall are open. A browser on a phone connected to the same Wi-Fi is also a valid test.

> \[!WARNING\]
> Testing with `curl http://<server-ip>:8080` **on the server itself** does **not** prove that the firewall is open. Traffic from a machine to its own address uses the loopback interface, which `firewalld` always trusts. Always test the firewall from a **different** machine.

### 9.5 If the website does not open: troubleshoot from the inside out

Work through the layers in this order. Stop at the first failure.

| \# | Check | Command | Healthy result | 
| ----- | ----- | ----- | ----- | 
| 1 | Is the service running? | `sudo systemctl is-active httpd` | `active` | 
| 2 | Is Apache listening on the expected port and address? | `sudo ss -tlnp 'sport = :8080'` | A line with `*:8080` and `httpd` | 
| 3 | Does it work on the server itself? | `curl -I http://localhost:8080` | `HTTP/1.1 200 OK` | 
| 4 | Is the configuration valid? | `sudo httpd -t` | `Syntax OK` | 
| 5 | Are permissions and SELinux labels right? | `namei -l /var/www/mywebsite/index.html` and `ls -Z /var/www/mywebsite` | `x` on every directory, label `httpd_sys_content_t` | 
| 6 | Is the port open in the firewall? | `sudo firewall-cmd --list-all` | `8080/tcp` listed in the active zone | 
| 7 | Can the client reach the server? | `ping <server-ip>`, then `curl -I http://<server-ip>:8080` from the client | Replies and `200 OK` | 
| 8 | What do the logs say? | `sudo tail -n 20 /var/log/httpd/error_log` | No new errors | 

The full table of symptoms, causes, and fixes is in [Section 12](#12-troubleshooting-guide).

[↑ Back to Table of Contents](#table-of-contents)

## 10. Installing and Configuring ngrok

Your website is now reachable on your **private** network. This section makes it reachable from **anywhere on the internet**, without a public IP address, router port forwarding, or a firewall change.

### 10.1 A. What is ngrok?

**ngrok** is a cloud networking service. A small program on your machine, the **ngrok agent**, creates a secure outbound connection (a **tunnel**) to the ngrok cloud. ngrok gives you a public HTTPS URL, and every request to that URL is carried through the tunnel to a port on your local machine.

**What is a tunnel?** A tunnel is an encrypted connection that carries traffic of one network inside another. Here, HTTP requests from the internet travel **inside** a TLS connection that your server opened **outward**.

**How it works:**

1. You run `ngrok http 8080`. The agent opens an outbound TLS connection (HTTPS, port 443) to the ngrok cloud.

2. ngrok assigns a public URL, for example `https://your-dev-domain.ngrok-free.dev`.

3. A visitor opens that URL. Their request reaches the ngrok cloud.

4. ngrok sends the request down the tunnel to the agent.

5. The agent sends it to `localhost:8080`, where Apache answers.

6. The response travels back the same way.

```
flowchart LR
    U["Internet User (browser or phone)"] --> P["Public ngrok URL (https://your-dev-domain.ngrok-free.dev)"]
    P --> C["ngrok Cloud (edge and gateway)"]
    C ---|"outbound TLS tunnel opened by the agent"| A["ngrok Agent (runs on the Linux server)"]
    A --> H["Local Linux HTTPD Server (localhost:8080)"]
    H --> W["Northstar Static Website (/var/www/html)"]

```

**Why it is useful for developers and system administrators:**

* Show a work-in-progress site to a client or colleague without deploying it.

* Test webhooks from external services against a local machine.

* Reach a lab server behind NAT, a corporate firewall, or a home router (CGNAT included).

* Troubleshoot "does it work from the outside?" quickly.

**Private IP access vs. public tunnel access**

| Aspect | Private IP access (Sections 8 and 9) | Public tunnel access (ngrok) | 
| ----- | ----- | ----- | 
| URL | `http://192.168.1.100:8080` | `https://your-dev-domain.ngrok-free.dev` | 
| Who can connect | Only devices on the same network | Anyone on the internet who has the URL | 
| Needs a firewall rule on the server | **Yes** (inbound `8080/tcp`) | **No.** The tunnel is outbound. | 
| Needs router configuration | Depends | **No** | 
| Encryption | None (plain HTTP) | HTTPS between the visitor and ngrok | 
| Depends on third party | No | **Yes** (ngrok service and account) | 

> \[!WARNING\]
> A tunnel makes your server **public**. Read [Section 10.6, Security implications](#106-f-security-implications-of-exposing-a-local-service) before you start one.

### 10.2 B. Creating an ngrok account

1. Open <https://ngrok.com/> in a browser.

2. Select **Sign up** and create an account with an email address or a supported identity provider. Verify your email if asked.

3. Log in to the **ngrok dashboard** at <https://dashboard.ngrok.com/>.

4. Find your **authtoken** on the *Your Authtoken* page (<https://dashboard.ngrok.com/get-started/your-authtoken>).

5. Copy it somewhere safe for the next step. **Do not paste it into chats, screenshots, tickets, or Git repositories.**

**What is the authtoken used for?** It is a secret key that proves to ngrok that the agent on your machine belongs to **your** account. ngrok uses it to link the agent to your plan and limits, to assign your domain, and to show your endpoints in the dashboard. Anyone who has your token can create tunnels as you.

### 10.3 C. Installing ngrok on RHEL, CentOS Stream, and Fedora

> \[!IMPORTANT\]
> **ngrok does not publish an official RPM package or a `dnf`/`yum` repository.** At the time of writing, the official Linux download page offers three methods: an **APT repository** (Debian/Ubuntu), a **Snap package**, and a **standalone binary** (a `.tgz` archive). The binary has **no runtime dependencies**, so it is the recommended official method for RPM-based distributions. There is no RPM to install. Check <https://ngrok.com/downloads/linux> before you start in case this has changed.

**Step 1. Make sure `tar` is installed**

```
sudo dnf install -y tar

```

`tar` unpacks the downloaded archive. It is usually installed already, and `dnf` reports "Nothing to do" in that case.

**Step 2. Download the official agent archive**

```
ARCH=$(uname -m); [ "$ARCH" = "aarch64" ] && NGROK_ARCH=arm64 || NGROK_ARCH=amd64
curl -fsSL -o /tmp/ngrok.tgz "https://bin.ngrok.com/c/bNyj1mQVY4c/ngrok-v3-stable-linux-${NGROK_ARCH}.tgz"
ls -lh /tmp/ngrok.tgz

```

* `uname -m` reports your CPU architecture. `x86_64` uses the `amd64` build and `aarch64` the `arm64` build.

* `curl -fsSL` downloads quietly, follows redirects, and **fails** on HTTP errors instead of saving an error page. `-o` sets the output file.

* This URL comes from ngrok's official download page (`bin.ngrok.com` is ngrok's own distribution host).

**Step 3. Install the binary**

```
sudo tar -xzf /tmp/ngrok.tgz -C /usr/local/bin --no-same-owner ngrok
rm -f /tmp/ngrok.tgz

```

* `-xzf` extracts a gzip-compressed archive, and `-C /usr/local/bin` extracts into that directory, which is already in the `PATH` of normal users.

* `--no-same-owner` makes the extracted file owned by the user running `tar` (root through `sudo`) instead of whatever user ID is stored in the archive.

* `rm` removes the downloaded archive.

**Step 4. Verify the installation**

```
command -v ngrok
ngrok version

```

```
/usr/local/bin/ngrok
ngrok version 3.39.x

```

* `command -v` shows which file runs when you type `ngrok`.

* `ngrok version` proves that the binary works and shows the agent version.

> \[!NOTE\]
> Run `ngrok` as your **normal user**, **not** with `sudo` or as root. The agent stores its configuration in the home directory of the user who runs it, and `sudo` on RHEL-family systems does not search `/usr/local/bin` by default.

**Update and remove**

```
ngrok update                      # update the agent to the latest version
sudo rm -f /usr/local/bin/ngrok   # remove the agent

```

**Other official methods (optional)**

| Method | Command | Notes | 
| ----- | ----- | ----- | 
| Snap | `sudo snap install ngrok` | Requires `snapd` first. On RHEL and CentOS Stream it comes from EPEL, and on Fedora from the Fedora repositories. Check availability for your release. | 
| Docker | `docker run -it -e NGROK_AUTHTOKEN=<token> ngrok/ngrok http host.docker.internal:8080` | Useful when your tooling is container-based | 

### 10.4 D. Authenticating ngrok

```
ngrok config add-authtoken YOUR_AUTH_TOKEN

```

Replace `YOUR_AUTH_TOKEN` with the token from the dashboard. A safer variant keeps the token **out of your shell history**:

```
read -rsp "Paste your ngrok authtoken (input is hidden): " NGROK_TOKEN; echo
ngrok config add-authtoken "$NGROK_TOKEN"
unset NGROK_TOKEN

```

```
Authtoken saved to configuration file: /home/<user>/.config/ngrok/ngrok.yml

```

**What this command does.** It writes your token into the agent's configuration file so that every future `ngrok` command authenticates automatically.

**Where ngrok stores its configuration.** On Linux, in `~/.config/ngrok/ngrok.yml` (or `$XDG_CONFIG_HOME/ngrok/ngrok.yml` if that variable is set). It is a YAML file:

```
version: 3
agent:
  authtoken: <your token is stored here, never share it>

```

**Why authentication is required.** ngrok requires a verified account and token to run an agent. Without one, the agent exits with `ERR_NGROK_4018` (not authenticated), and visitors to HTML endpoints see `ERR_NGROK_6022`.

**Why the token must never be uploaded to GitHub or shared.**

* Anyone with the token can open tunnels **as you**. That includes hosting malicious or phishing content under your account, consuming your quota, and getting your account banned.

* Bots scan public GitHub repositories continuously, and leaked tokens are abused within minutes.

* Deleting the file in a later commit does **not** remove it from the Git history.

If this lab lives in a Git repository, add this to `.gitignore` and **never commit** any ngrok configuration file:

```
ngrok.yml
.config/ngrok/

```

If a token leaks, **reset it immediately** on the *Your Authtoken* page of the dashboard, then run `ngrok config add-authtoken` again with the new value.

**Protect the file and verify the configuration:**

```
chmod 600 ~/.config/ngrok/ngrok.yml
ngrok config check

```

```
Valid configuration file at /home/<user>/.config/ngrok/ngrok.yml

```

`chmod 600` means only your user can read the file. `ngrok config check` validates the file and prints its location. You can also inspect it safely with `ls -l ~/.config/ngrok/`. Do **not** `cat` the file in a screen share.

> \[!TIP\]
> For scripts and containers, the token can come from the environment variable `NGROK_AUTHTOKEN` instead of the file.

### 10.5 E. Starting the ngrok tunnel

Open a **second terminal** (the tunnel occupies its terminal while it runs) and run it as your normal user.

**If Apache listens on port 80:**

```
ngrok http 80

```

**If Apache listens on port 8080** (the setup in this guide):

```
ngrok http 8080

```

`ngrok http 8080` means: "create a public **HTTP/HTTPS** endpoint and forward its traffic to port 8080 on this machine". The port number must be the one Apache actually listens on.

**What happens after you run the command**

1. The agent contacts the ngrok cloud using your authtoken.

2. ngrok registers a public HTTPS endpoint.

3. The terminal turns into a live status screen:

```
ngrok                                                         (Ctrl+C to quit)

Session Status                online
Account                       <your-email> (Plan: Free)
Version                       3.39.x
Region                        <closest region>
Latency                       <ms>
Web Interface                 http://127.0.0.1:4040
Forwarding                    https://your-dev-domain.ngrok-free.dev -> http://localhost:8080

Connections                   ttl     opn     rt1     rt5     p50     p90
                              0       0       0.00    0.00    0.00    0.00

```

The layout varies a little between agent versions.

**Identify the forwarding URL.** Look at the `Forwarding` line. The address on the **left of the arrow** is your **public HTTPS URL**. The address on the right is the local service that receives the traffic. The domain ending may be `ngrok-free.dev` or `ngrok-free.app`, depending on your account.

**Access the website from another network or a mobile device**

1. Turn off Wi-Fi on your phone so that it uses **mobile data**. That is a different network, which proves the site is public.

2. Open the forwarding URL in the phone's browser.

3. On a **free** plan, ngrok first shows an **interstitial warning page** ("You are about to visit..."). Select **Visit Site**. This page is an anti-phishing measure for free accounts, and the choice is remembered for 7 days on that domain. It does not appear for `curl` or API clients.

You can also test from the server itself, or from any computer:

```
curl -I https://your-dev-domain.ngrok-free.dev

```

**Inspect traffic.** Open `http://127.0.0.1:4040` in a browser **on the server** for the agent's local web interface. It lists every request and response that passed through the tunnel. It is useful for debugging, and it is only reachable locally.

**Keep the tunnel running.** The tunnel lives as long as the ngrok process lives. Closing the terminal stops it. Options:

```
# Keep it alive after you disconnect SSH (tmux)
sudo dnf install -y tmux
tmux new -s ngrok
ngrok http 8080
# Detach with Ctrl+b then d. Reattach later with:
tmux attach -t ngrok

```

For a tunnel that starts at boot and restarts after failures, ngrok can run as an operating-system service (`ngrok service install`). See the ngrok documentation for the configuration it needs.

**Stop the tunnel safely**

1. Return to the ngrok terminal (`tmux attach -t ngrok` if you used tmux).

2. Press **`Ctrl+C`**. The agent closes the tunnel cleanly.

3. Confirm it is gone: `pgrep -a ngrok` prints nothing, and the public URL now returns an *endpoint is offline* page (`ERR_NGROK_3200`).

If the process was started in the background, stop it with `pkill ngrok`.

**Will the public URL change?** It **may**, depending on your plan and configuration:

* Current **free** accounts receive one assigned **dev domain** that stays the same across restarts. `ngrok http` uses it automatically.

* **Older accounts and agents**, or endpoints created with random domain assignment, can receive a **new random URL every time** you start the tunnel.

* **Paid** plans can choose custom or reserved domains with `--url`, for example `ngrok http 8080 --url https://app.example.com`.

Always copy the URL from the `Forwarding` line of the **current** session, and check *Domains* in the dashboard if you want to know what your account owns.

### 10.6 F. Security implications of exposing a local service

> \[!WARNING\]
> A tunnel bypasses your router, NAT, and perimeter firewall on purpose. **Everything reachable through the forwarded port becomes reachable from the whole internet.**

| Risk | What to do | 
| ----- | ----- | 
| **Anyone with the URL can connect.** Dev-domain URLs are stable and can be discovered by scanners and crawlers. | Treat the site as **public**. Use it only for content you are happy to publish. | 
| **Wrong port exposed.** `ngrok http 8080` publishes whatever listens on 8080. | Double-check the port. Never tunnel databases, admin panels, or services with default passwords. | 
| **Sensitive files in the web root.** `.git/`, `.env`, backups, and notes become downloadable. | Keep only intended files in the DocumentRoot. Keep `Options -Indexes`. | 
| **ngrok terminates TLS** at its edge and can technically see the traffic. | Do not send passwords, tokens, or personal data through a tunnel you do not trust. | 
| **Authtoken theft** | Never commit or share it. Reset it in the dashboard if it leaks. | 
| **No authentication on the site** | For anything non-public, add authentication at the ngrok layer (OAuth, basic authentication, or IP restrictions through ngrok Traffic Policy, subject to your plan) or at Apache. | 
| **Forgotten tunnels** | Stop the tunnel when you finish, and review active endpoints in the dashboard. | 
| **Real client IPs are hidden.** Apache's `access_log` shows `127.0.0.1` or `::1`, because the local agent makes the connection. | The real address is in the `X-Forwarded-For` request header. Log it with `%{X-Forwarded-For}i` in a `LogFormat` if you need it. | 
| **Policy and compliance** | On a company network, **get permission** first. Tunnels circumvent perimeter controls and are often forbidden. | 

[↑ Back to Table of Contents](#table-of-contents)

## 11. Complete End-to-End Practical Lab

**Scenario.** You are a Linux System Administrator. Starting from a RHEL-family machine, you must deploy the prepared **Northstar – Digital Studio** static website on Apache HTTPD, configure the server to listen on port 8080, apply the required SELinux and firewalld settings, verify local and LAN access, and publish the website to the internet with ngrok.

**You will:**

 1. Install and start Apache HTTPD.

 2. Configure Apache to listen on port 8080.

 3. Download and extract the prepared Northstar static website files into `/var/www/html`.

 4. Configure `DocumentRoot` and the matching `<Directory>` block to point to the website files.

 5. Verify file permissions and SELinux labels.

 6. Open port 8080 in firewalld.

 7. Verify the website locally and from another device on the LAN.

 8. Install and authenticate ngrok.

 9. Start an ngrok tunnel on port 8080.

10. Access the website through its public HTTPS URL from a different network.

> \[!NOTE\]
> This end-to-end deployment uses the **already prepared Northstar website**. You do not need to write a new `index.html`, CSS, JavaScript, or image files for this practical lab. Section 6 contains a separate small sample website exercise for learning how static website files are structured. For this deployment, use the Northstar website files.
>
> Run this lab on a fresh machine, or carefully review any existing changes from Sections 5 to 9 before starting. Every step lists the objective, command, reason, expected result, and what to check if something goes wrong. Steps 0 to 9 run on the server. The later verification steps use another device or network.

### Step 0. Pre-flight checks

**Objective.** Confirm the distribution, privileges, SELinux, firewall, and IP address before making changes.

```
cat /etc/os-release
sudo id
getenforce
sudo firewall-cmd --state
hostname -I

```

**Why.** You must know your distribution (RHEL needs a subscription), whether SELinux and firewalld are active, and which IP address clients will use.

**Expected.** `uid=0(root)` from `sudo id`, `Enforcing` from `getenforce`, `running` from firewalld, and your server IP, for example `192.168.1.100`.

**If something goes wrong.**

* `sudo: user is not in the sudoers file`: log in as root and add the user to the `wheel` group (`usermod -aG wheel <user>`), then log in again.

* `firewalld` is not running: `sudo systemctl enable --now firewalld`. If `firewall-cmd` is missing, install it with `sudo dnf install -y firewalld`.

* `getenforce` prints `Permissive` or `Disabled`: the lab may still serve the site, but use Enforcing mode for a realistic SELinux exercise.

* On RHEL, register the system first: `sudo subscription-manager register`.

### Step 1. Install and start Apache HTTPD

**Objective.** Install the web server and make sure it starts now and at every boot.

```
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo systemctl is-active httpd

```

**Why.** `enable --now` enables the service at boot and starts it immediately.

**Expected.**

```
active

```

Check the service details and confirm that Apache is listening:

```
sudo systemctl status httpd
sudo ss -tlnp | grep httpd

```

**If something goes wrong.** `No match for argument: httpd` means the repositories are unavailable (register RHEL, or check internet access and `dnf repolist`). If the service fails, inspect `sudo journalctl -xeu httpd --no-pager`.

### Step 2. Configure Apache to listen on port 8080

**Objective.** Change the `Listen` directive from port 80 to port 8080 and set a global `ServerName`.

```
sudo cp -p /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
sudo sed -i 's/^Listen 80$/Listen 8080/' /etc/httpd/conf/httpd.conf
echo "ServerName localhost" | sudo tee /etc/httpd/conf.d/00-servername.conf > /dev/null
grep -n '^Listen' /etc/httpd/conf/httpd.conf

```

**Why.** The backup preserves the original configuration and its metadata. `sed` changes the exact `Listen 80` line. The drop-in file sets the server name and removes the `AH00558` warning.

**Expected.**

```
<line>:Listen 8080

```

**If something goes wrong.** If `grep` still shows `Listen 80`, open the file with `sudo vi /etc/httpd/conf/httpd.conf` and edit the directive manually. Make sure there is only one active `Listen` directive for the intended port.

### Step 3. Download and extract the Northstar static website

**Objective.** Place the prepared Northstar website files in Apache's web directory. The website archive should contain the site's HTML, CSS, JavaScript, and asset files.

First, install `unzip` if it is not already available:

```
sudo dnf install -y unzip

```

Download the prepared Northstar website archive to the CentOS/RHEL machine using the download method available to you. Then move to the directory containing the downloaded archive and inspect its contents:

```
unzip -l <northstar-website.zip>

```

Extract the archive into `/var/www/html`:

```
sudo unzip <northstar-website.zip> -d /var/www/html/

```

Replace `<northstar-website.zip>` with the actual archive filename. Do not type the angle brackets.

**Why.** Apache serves static files from its `DocumentRoot`. Extracting the prepared website puts the site files on the Linux server; there is no need to manually create another website or write replacement HTML/CSS/JavaScript files.

**Important directory check.** Apache's `DocumentRoot` must point to the directory that directly contains the website's main `index.html`. Check where the archive extracted it:

```
sudo find /var/www/html -maxdepth 3 -name index.html -print
sudo ls -la /var/www/html

```

If `index.html` is directly inside `/var/www/html`, use `/var/www/html` as the `DocumentRoot` in the next step. If the archive created a nested folder (for example `/var/www/html/Northstar/index.html`), either move the website's contents into `/var/www/html` or use that nested directory consistently as the `DocumentRoot` and in the matching `<Directory>` block. Do not point Apache at a directory that does not contain the site's `index.html`.

**Expected.** The website directory contains `index.html` and the supporting folders/files referenced by it, such as stylesheets, scripts, and images. The exact asset names depend on the prepared website archive.

**If something goes wrong.**

* `unzip: command not found`: install it with `sudo dnf install -y unzip`.

* `cannot find or open`: check the archive filename and current directory with `pwd` and `ls -l`.

* The site files appear in a nested directory: use the `find` command above to locate `index.html` and set `DocumentRoot` to that exact directory.

* Avoid extracting an archive into a directory that already contains unrelated website files unless you have checked for filename conflicts.

### Step 4. Configure the DocumentRoot

**Objective.** Point Apache to the directory containing the Northstar website's `index.html`. In this example, the files are directly under `/var/www/html`.

The original configuration backup was created in Step 2. Open the file:

```
sudo vi /etc/httpd/conf/httpd.conf

```

Update the `DocumentRoot` directive and its matching `<Directory>` block so they use the website directory. For the example path `/var/www/html`, the relevant configuration should look like this:

```
DocumentRoot "/var/www/html"

<Directory "/var/www/html">
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
    DirectoryIndex index.html
</Directory>

```

If your `index.html` is in a nested directory, replace `/var/www/html` in both locations with that exact directory.

Verify the settings:

```
grep -nE '^(DocumentRoot|<Directory)' /etc/httpd/conf/httpd.conf

```

**Why.** `DocumentRoot` maps the website URL `/` to a directory on disk. The matching `<Directory>` block grants Apache access to that directory. `Options -Indexes` prevents visitors from viewing a directory listing when no index file is present.

**Expected.** Both directives refer to the same directory that contains `index.html`.

**If something goes wrong.** Check for duplicate `DocumentRoot` directives in other Apache configuration files:

```
sudo grep -rn 'DocumentRoot' /etc/httpd/

```

Also check that the `<Directory>` block path matches the actual directory. A mismatch or missing access rule can result in `403 Forbidden`.

### Step 5. Verify ownership and file permissions

**Objective.** Ensure Apache can traverse the website directories and read the website files.

For a static website, Apache only needs read access. The files do not have to be owned by the `apache` user. Keep them owned by the administrative account (commonly `root`) and use readable permissions:

```
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
ls -la /var/www/html

```

If you selected a nested DocumentRoot, verify that directory and its contents as well.

**Why.** Directories need execute (`x`) permission so Apache can enter them. Static website files need read (`r`) permission so Apache can serve them. Giving the web server ownership or write access is unnecessary for a read-only static site.

**Expected.** Directories are accessible (typically `755`) and files are readable (typically `644`).

**If something goes wrong.** Inspect every directory in the path:

```
namei -l /var/www/html/index.html

```

Every directory in the path must allow the Apache process to traverse it. Do not solve permission issues by making files world-writable.

### Step 6. Configure and verify the SELinux context

**Objective.** Make sure the website files have the SELinux type Apache is allowed to read.

```
ls -Zd /var/www/html
sudo restorecon -Rv /var/www/html
ls -Zd /var/www/html
ls -Z /var/www/html

```

If you selected a nested DocumentRoot, use that path in the commands instead.

**Why.** The default SELinux policy labels content under `/var/www` as `httpd_sys_content_t`. `restorecon` reapplies the policy's expected labels to the directory and its contents.

**Expected.** The website directory and files show the `httpd_sys_content_t` type. `restorecon` may print relabeling messages if any labels needed correction; no output means no changes were required.

```
unconfined_u:object_r:httpd_sys_content_t:s0 /var/www/html

```

**If something goes wrong.** If Apache returns `403 Forbidden`, check Linux permissions with `namei -l` and SELinux labels with `ls -Z`. For a DocumentRoot outside `/var/www`, follow the permanent labeling procedure in [Section 7.4](#74-why-changing-documentroot-may-require-additional-selinux-configuration).

### Step 7. Validate the configuration and restart Apache

**Objective.** Validate the configuration, apply the port and DocumentRoot changes, and confirm the listener.

```
sudo httpd -t
sudo systemctl restart httpd
sudo systemctl is-active httpd
sudo ss -tlnp | grep httpd

```

**Why.** `httpd -t` catches configuration errors before restarting the service. A restart is required for the listening-port change.

**Expected.**

```
Syntax OK
active
LISTEN 0      511                *:8080            *:*    users:(("httpd",pid=3456,fd=4),...)

```

Apache should be listening on port 8080.

**If something goes wrong.**

* A syntax error names the file and line. Fix it and run `sudo httpd -t` again.

* `AH00072: make_sock: could not bind to address` means another process may already be using port 8080. Run `sudo ss -tlnp 'sport = :8080'`.

* Inspect startup errors with `sudo journalctl -xeu httpd --no-pager`.

### Step 8. Test the Northstar website locally

**Objective.** Confirm that Apache serves the actual Northstar website before testing the firewall or ngrok.

```
curl -I http://localhost:8080
curl -s http://localhost:8080 | head -n 12

```

**Why.** A local request checks Apache, the DocumentRoot, and access to the website files without involving the network.

**Expected.** The response should be `HTTP/1.1 200 OK`, and the HTML output should belong to the Northstar website.

```
HTTP/1.1 200 OK
...
Content-Type: text/html; charset=UTF-8

```

You can also open `http://localhost:8080` in the browser inside the Linux machine and confirm that the Northstar page renders correctly, including its styles and images.

**If something goes wrong.**

| Result | Meaning and first action | 
| ----- | ----- | 
| `403 Forbidden` | Check permissions with `namei -l` and SELinux labels with `ls -Z`; review the Apache error log. | 
| `404 Not Found` | Check that `DocumentRoot` points to the directory containing `index.html`. | 
| Apache Test Page or an unexpected page | Check for an old default page, a wrong DocumentRoot, or a different virtual host. | 
| `Connection refused` | Apache is not listening on port 8080. Recheck Step 7. | 
| HTML loads but styling or images are missing | Check the asset paths in the website files and confirm the referenced files exist under the DocumentRoot. | 

### Step 9. Open port 8080 in firewalld

**Objective.** Allow incoming TCP traffic on port 8080 permanently.

First, identify the active zone:

```
sudo firewall-cmd --get-active-zones

```

Add the rule to the zone used by the server's network interface. For example, if the active zone is `public`:

```
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-port=8080/tcp
sudo firewall-cmd --zone=public --list-all

```

Replace `public` with the actual active zone if it is different.

**Why.** `--permanent` saves the rule across reboots, and `--reload` applies the permanent configuration. Apache listening on port 8080 does not automatically allow incoming network traffic.

**Expected.**

```
success
success
yes

```

The active zone's output should include `8080/tcp` under `ports`.

**If something goes wrong.** If the query returns `no`, check `sudo firewall-cmd --get-active-zones` and make sure the rule was added to the zone attached to the network interface.

### Step 10. Verify the website using the server's IP address

**Objective.** Reach the Northstar website from another device on the same network.

On the server, find its IP address:

```
hostname -I

```

On another computer or phone connected to the same network, open the following address in a browser:

```
http://<server-ip>:8080

```

You can also test from the client:

```
curl -I http://<server-ip>:8080

```

**Why.** This checks the firewall and network path from another device. A request made from the server itself does not prove that incoming LAN traffic is allowed.

**Expected.** The Northstar website loads, or the client receives `HTTP/1.1 200 OK`.

**If something goes wrong.** Check the active firewalld zone, confirm Apache listens on all required interfaces (not only `127.0.0.1`), and check the VM network mode. A VM using NAT may need port forwarding or bridged networking for another LAN device to reach it.

### Step 11. Install ngrok

**Objective.** Install the official ngrok agent binary. Run these commands as your normal user, using `sudo` only where shown.

```
sudo dnf install -y tar
ARCH=$(uname -m); [ "$ARCH" = "aarch64" ] && NGROK_ARCH=arm64 || NGROK_ARCH=amd64
curl -fsSL -o /tmp/ngrok.tgz "https://bin.ngrok.com/c/bNyj1mQVY4c/ngrok-v3-stable-linux-${NGROK_ARCH}.tgz"
sudo tar -xzf /tmp/ngrok.tgz -C /usr/local/bin --no-same-owner ngrok
rm -f /tmp/ngrok.tgz
ngrok version

```

**Why.** ngrok provides a standalone Linux agent binary for this installation method.

**Expected.**

```
ngrok version 3.x

```

**If something goes wrong.** `curl: (6) Could not resolve host` means DNS or internet access is unavailable (`getent hosts ngrok.com`). If `ngrok: command not found`, verify `/usr/local/bin` is in your `PATH` or run `/usr/local/bin/ngrok version`.

### Step 12. Authenticate ngrok

**Objective.** Store your ngrok account's authtoken in the agent configuration.

```
read -rsp "Paste your ngrok authtoken (input is hidden): " NGROK_TOKEN; echo
ngrok config add-authtoken "$NGROK_TOKEN"
unset NGROK_TOKEN
ngrok config check

```

**Why.** The token links the agent to your account. `read -s` hides the token while you enter it. Never put your real token in this document, screenshots, or Git.

**Expected.**

```
Authtoken saved to configuration file: /home/<user>/.config/ngrok/ngrok.yml
Valid configuration file at /home/<user>/.config/ngrok/ngrok.yml

```

**If something goes wrong.** `ERR_NGROK_105` usually means the token was copied incorrectly. Copy it again from the dashboard. If you ran the command with `sudo`, the token may have been saved under `/root`; authenticate again as the same normal user who will run ngrok.

### Step 13. Start the ngrok tunnel on port 8080

**Objective.** Publish the local Apache website at a public HTTPS URL.

Open a second terminal on the Linux server and run:

```
ngrok http 8080

```

**Why.** The ngrok agent creates an outbound encrypted tunnel and forwards requests from its public endpoint to the local Apache service. This tunnel does not require an inbound firewalld rule for the public ngrok connection.

**Expected.** The ngrok status screen shows `Session Status online` and a forwarding address similar to:

```
Forwarding   https://your-dev-domain.ngrok-free.dev -> http://localhost:8080

```

Copy the HTTPS URL shown by your own ngrok session.

**If something goes wrong.**

| Message | Meaning and fix | 
| ----- | ----- | 
| `ERR_NGROK_4018` | The agent is not authenticated. Repeat Step 12 as the same user. | 
| `ERR_NGROK_108` | The account's simultaneous agent session limit has been reached. Stop other agents or end an old session. | 
| `ERR_NGROK_120` | The agent is outdated. Update it using the current official ngrok instructions. | 
| Connection or DNS errors | Check outbound HTTPS with `curl -sI https://ngrok.com` and try `ngrok diagnose`. | 

### Step 14. Access the website from a different network

**Objective.** Prove that the Northstar website is reachable through the public internet.

1. On a phone, turn off Wi-Fi so it uses mobile data.

2. Open the HTTPS URL displayed by ngrok in Step 13.

3. On a free plan, if ngrok displays an interstitial warning page, select **Visit Site**.

4. Confirm that the Northstar website loads correctly.

You can also test the public URL from another computer:

```
curl -I https://your-dev-domain.ngrok-free.dev

```

Replace the example hostname with the URL from your own ngrok session.

**Why.** A phone using mobile data is on a different network and cannot directly reach the server's private LAN IP. If the website loads through the ngrok URL, the tunnel is forwarding requests to Apache.

**Expected.** The Northstar website loads through the public HTTPS URL, and `curl` returns a successful HTTP response (commonly `HTTP/2 200`).

**If something goes wrong.**

| Symptom | Meaning and fix | 
| ----- | ----- | 
| `ERR_NGROK_8012` | The tunnel cannot reach the local service. Confirm Apache is running and `ngrok http 8080` uses the port shown by `ss -tlnp`. | 
| `ERR_NGROK_3200` | The endpoint is offline. The ngrok agent stopped, or the URL is no longer current. | 
| ngrok warning page | Expected on some free-plan visits. Select **Visit Site** to continue. | 
| Wrong or default page | Check the DocumentRoot and virtual-host configuration. | 

### Step 15. Review the logs

**Objective.** Confirm that requests reached Apache through the tunnel.

```
sudo tail -n 10 /var/log/httpd/access_log
sudo tail -n 20 /var/log/httpd/error_log

```

**Why.** The access log records requests and response status codes. The error log helps diagnose Apache problems. Requests forwarded by the local ngrok agent may show `127.0.0.1` or `::1` as the connection address because ngrok connects to Apache locally.

You can also open the ngrok local inspection interface at `http://127.0.0.1:4040` on the server to inspect forwarded requests.

### Step 16. Stop the tunnel and clean up

**Objective.** Stop public access when the demonstration is complete and optionally revert the lab configuration.

1. In the terminal running ngrok, press **`Ctrl+C`**.

2. Confirm the agent has stopped:

```
pgrep -a ngrok

```

If you want to undo the lab changes, first make sure you have no other service relying on port 8080. Then remove the firewall rule from the same active zone where you added it. Replace `<active-zone>` with that zone name:

```
sudo firewall-cmd --permanent --zone=<active-zone> --remove-port=8080/tcp
sudo firewall-cmd --reload

```

Restore the Apache configuration backup if you created it before making these changes:

```
sudo cp -p /etc/httpd/conf/httpd.conf.bak /etc/httpd/conf/httpd.conf
sudo rm -f /etc/httpd/conf.d/00-servername.conf
sudo httpd -t
sudo systemctl restart httpd

```

The Northstar website files in `/var/www/html` can remain there. Remove them only if you no longer need the deployment, and take care not to delete any other content stored in the web root.

### Lab completion checklist

| Check | Command | Expected | 
| ----- | ----- | ----- | 
| Apache is running and enabled | `systemctl is-active httpd` and `systemctl is-enabled httpd` | `active` and `enabled` | 
| Apache listens on port 8080 | `sudo ss -tlnp | grep httpd` | `*:8080` | 
| DocumentRoot contains the site | `grep -n '^DocumentRoot' /etc/httpd/conf/httpd.conf` and `ls <DocumentRoot>` | The configured directory contains `index.html` and website assets | 
| SELinux label is correct | `ls -Zd <DocumentRoot>` | `httpd_sys_content_t` | 
| Firewall port is open | `sudo firewall-cmd --zone=<active-zone> --query-port=8080/tcp` | `yes` | 
| Local access works | `curl -I http://localhost:8080` | `200 OK` | 
| LAN access works | Browser on another device: `http://<server-ip>:8080` | Northstar website | 
| ngrok is authenticated | `ngrok config check` | Valid configuration | 
| Public access works | Phone on mobile data: ngrok HTTPS URL | Northstar website | 

[↑ Back to Table of Contents](#table-of-contents)

## 12. Troubleshooting Guide

> \[!TIP\]
> For extended diagnostic walk-throughs and additional failure scenarios, see the dedicated [**Troubleshooting Guide**](troubleshooting.md).

### 12.1 A method that works every time

Work from the **inside out**, and change **one thing at a time**:

1. **Process.** Is `httpd` running? (`systemctl is-active httpd`)

2. **Socket.** Is it listening on the right port and address? (`ss -tlnp`)

3. **Configuration.** Does `httpd -t` say `Syntax OK`?

4. **Local request.** Does `curl -I http://localhost:<port>` work?

5. **Files.** Are the paths, permissions, and SELinux labels right?

6. **Firewall.** Is the port open in the **active** zone?

7. **Network.** Can another machine reach the server?

8. **Tunnel.** Is ngrok online and pointing at the right port?

Always read the logs first. They usually name the exact problem:

```
sudo tail -n 30 /var/log/httpd/error_log
sudo journalctl -xeu httpd --no-pager -n 30

```

### 12.2 Troubleshooting table

| \# | Issue | Possible cause | Diagnostic command | Solution | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | **HTTPD service fails to start** | Syntax error in a config file, port already in use, a missing module, or an SELinux denial on a non-standard port | `sudo httpd -t` ; `sudo systemctl status httpd` ; `sudo journalctl -xeu httpd` | Fix the file and line that `httpd -t` reports. Free the port or change `Listen`. Run `httpd -t` until it prints `Syntax OK`, then `sudo systemctl start httpd`. | 
| 2 | **Port 80 already in use** | Another web server (`nginx`, a second Apache) or another service holds the port. Log shows `AH00072: make_sock: could not bind to address [::]:80`. | `sudo ss -tlnp 'sport = :80'` | Identify the process in the output. Stop and disable it (`sudo systemctl disable --now nginx`), or change Apache's `Listen` to another port. | 
| 3 | **Port 8080 already in use** | Another application (Tomcat, Jenkins, a development server) uses 8080 | `sudo ss -tlnp 'sport = :8080'` | Stop that service, or pick a different port in `Listen`. For a port outside the SELinux `http_port_t` list, label it: `sudo semanage port -a -t http_port_t -p tcp <port>`. | 
| 4 | **403 Forbidden** | Missing `x` permission on a directory in the path, no `Require all granted` for the directory, no index file with `Options -Indexes`, or a wrong SELinux label | `namei -l /var/www/html/index.html` ; `ls -lZ /var/www/html` ; `sudo tail -n 20 /var/log/httpd/error_log` | Fix permissions (`find ... chmod 755/644`). Add a `<Directory>` block with `Require all granted`. Create `index.html`. Run `sudo restorecon -Rv <path>`. | 
| 5 | **404 Not Found** | The file does not exist at that path, the name or its case is different (Linux is case-sensitive), or `DocumentRoot` points to the wrong folder | `ls -l /var/www/html` ; `grep -n '^DocumentRoot' /etc/httpd/conf/httpd.conf` ; `sudo tail -n 5 /var/log/httpd/error_log` | Correct the URL, file name, or DocumentRoot. Reload Apache after config changes. | 
| 6 | **Website shows the Apache Test Page** | The DocumentRoot has no `index.html`, `DocumentRoot` still points to `/var/www/html`, or the request matched a different virtual host | `ls -l <DocumentRoot>` ; `sudo httpd -S` ; `curl -I http://localhost:8080` | Add `index.html`, fix `DocumentRoot`, or fix the virtual host. Leave `welcome.conf` alone, since the test page is only shown when there is no index file. | 
| 7 | **Works locally but not from another machine** | Firewall blocks the port, Apache listens only on `127.0.0.1`, VM uses NAT, Wi-Fi client isolation, or a cloud security group blocks the port | `sudo ss -tlnp 'sport = :8080'` ; `sudo firewall-cmd --list-all` ; From the client: `curl -v http://<server-ip>:8080` | Make sure `Listen` is not restricted to `127.0.0.1`. Open the port in the active zone. Use bridged networking or open the cloud security group. | 
| 8 | **Firewall blocks incoming traffic** | Port or service missing, rule added to the wrong zone, rule added **without** `--permanent`, or `--permanent` added **without** `--reload` | `sudo firewall-cmd --get-active-zones` ; `sudo firewall-cmd --list-all` ; `sudo firewall-cmd --query-port=8080/tcp` | `sudo firewall-cmd --permanent --add-port=8080/tcp` and `sudo firewall-cmd --reload`. Use `--zone=<zone>` if the interface is in another zone. | 
| 9 | **SELinux denies Apache access** | Wrong file label (moved files, custom path), or a non-standard port | `getenforce` ; `ls -Zd <path>` ; `sudo ausearch -m avc -ts recent` | `sudo restorecon -Rv <path>`. For a custom path: `sudo semanage fcontext -a -t httpd_sys_content_t "<path>(/.*)?"` and then `restorecon`. For a port: `semanage port`. **Do not disable SELinux.** | 
| 10 | **Incorrect DocumentRoot** | Typo in the path, the `<Directory>` block does not match, a second `DocumentRoot` in `conf.d/` overrides it, or the directory is missing | `sudo httpd -t` ; `sudo grep -rn DocumentRoot /etc/httpd/` ; `ls -ld <DocumentRoot>` | Make `DocumentRoot` and `<Directory>` use the same, existing path. Remove duplicate settings. Run `httpd -t` and reload. | 
| 11 | **Incorrect file permissions** | Files owned by another user with mode `600`, a directory without `x`, or a home directory (`700`) in the path | `namei -l /var/www/html/index.html` ; `ls -l /var/www/html` | Ensure Apache can traverse every directory and read the files: directories typically `755`, files `644`. Static content does not need to be owned by `apache`. Never serve content from `/home`. | 
| 12 | **ngrok authentication failure** | The token is missing or mistyped (`ERR_NGROK_105`), not authenticated (`ERR_NGROK_4018`), or you ran `ngrok` as a different user or with `sudo` so it reads another config file | `ngrok config check` ; `ls -l ~/.config/ngrok/` | Copy the token again from the dashboard. Run `ngrok config add-authtoken ...` as the **same user** that runs `ngrok`, without `sudo`. | 
| 13 | **ngrok tunnel fails to connect** | No internet or DNS, outbound HTTPS blocked by a proxy or firewall, an outdated agent (`ERR_NGROK_120`), or the account's session limit reached (`ERR_NGROK_108`) | `getent hosts ngrok.com` ; `curl -sI https://ngrok.com` ; `ngrok diagnose` ; `ngrok version` | Restore connectivity. Update with `ngrok update`. Stop other agents or end old sessions in the dashboard. | 
| 14 | **Public ngrok URL does not load the website** | `ERR_NGROK_8012` (nothing on the local port, wrong port in `ngrok http`), `ERR_NGROK_3200` (agent stopped), the free-plan warning page, or another virtual host answering | `sudo ss -tlnp 'sport = :8080'` ; `curl -I http://localhost:8080` ; Open `http://127.0.0.1:4040` | Use the port Apache really listens on. Keep the ngrok process running and copy the **current** URL. Click **Visit Site** on the warning page. Make your virtual host the first one, or add a matching `ServerAlias`. | 

### 12.3 Reading common Apache log messages

| Message in `error_log` | Meaning | 
| ----- | ----- | 
| `AH00558: Could not reliably determine the server's fully qualified domain name` | `ServerName` is not set. Harmless, but fix it (Section 5.1). | 
| `AH00072: make_sock: could not bind to address` | The port is already in use, or SELinux blocks the port | 
| `AH01630: client denied by server configuration` | No matching `Require all granted`. Check the `<Directory>` block. | 
| `AH00035: access to / denied ... because search permissions are missing on a component of the path` | A directory in the path lacks the `x` permission | 
| `(13)Permission denied` followed by a file path | Linux permissions **or** an SELinux label. Check `namei -l` and `ausearch`. | 
| `AH00112: Warning: DocumentRoot [...] does not exist` | The `DocumentRoot` directory is missing or misspelled | 

[↑ Back to Table of Contents](#table-of-contents)

## 13. Important Linux Commands Cheat Sheet

### Package management

| Task | Command | 
| ----- | ----- | 
| Update all packages | `sudo dnf update -y` | 
| Install Apache | `sudo dnf install -y httpd` | 
| Show the installed package | `rpm -q httpd` | 
| List files installed by a package | `rpm -ql httpd` | 
| Find which package provides a file | `dnf provides /usr/sbin/semanage` | 
| Remove a package | `sudo dnf remove -y httpd` | 
| Check the distribution | `cat /etc/os-release` | 

### Service management

| Task | Command | 
| ----- | ----- | 
| Start / stop / restart | `sudo systemctl start httpd`, `sudo systemctl stop httpd`, `sudo systemctl restart httpd` | 
| Reload configuration without downtime | `sudo systemctl reload httpd` | 
| Enable at boot / disable | `sudo systemctl enable httpd`, `sudo systemctl disable httpd` | 
| Start and enable together | `sudo systemctl enable --now httpd` | 
| Show status | `sudo systemctl status httpd` | 
| Is it running? Is it enabled? | `systemctl is-active httpd`, `systemctl is-enabled httpd` | 
| Service logs | `sudo journalctl -u httpd -n 50 --no-pager` | 

### HTTPD configuration

| Task | Command | 
| ----- | ----- | 
| Check the version | `sudo httpd -v` | 
| **Validate configuration** | `sudo httpd -t` | 
| Show parsed virtual hosts | `sudo httpd -S` | 
| Show loaded modules | `sudo httpd -M` | 
| Show every file that is included | `sudo httpd -t -D DUMP_INCLUDES` | 
| Back up the main config | `sudo cp -p /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak` | 
| Find a directive | `sudo grep -rn DocumentRoot /etc/httpd/` | 

### Network troubleshooting

| Task | Command | 
| ----- | ----- | 
| Show IP addresses | `ip addr`, `hostname -I`, `ip -4 -br addr` | 
| Which IP is used for the internet? | `ip route get 1.1.1.1` | 
| Listening TCP ports and processes | `sudo ss -tlnp` | 
| Who uses port 8080? | `sudo ss -tlnp 'sport = :8080'` | 
| HTTP headers only | `curl -I http://localhost:8080` | 
| Verbose request | `curl -v http://<server-ip>:8080` | 
| Request with another `Host:` header | `curl -H "Host: www.example.com" http://localhost:8080` | 
| Resolve a name | `getent hosts ngrok.com` | 
| Test connectivity | `ping -c 3 <server-ip>` | 

### Firewall management

| Task | Command | 
| ----- | ----- | 
| State of firewalld | `sudo firewall-cmd --state` | 
| Default and active zones | `sudo firewall-cmd --get-default-zone`, `sudo firewall-cmd --get-active-zones` | 
| Show everything in the zone | `sudo firewall-cmd --list-all` | 
| Allow HTTP (port 80) permanently | `sudo firewall-cmd --permanent --add-service=http` | 
| Allow port 8080 permanently | `sudo firewall-cmd --permanent --add-port=8080/tcp` | 
| Apply permanent rules | `sudo firewall-cmd --reload` | 
| Check a rule | `sudo firewall-cmd --query-port=8080/tcp` | 
| Remove a rule | `sudo firewall-cmd --permanent --remove-port=8080/tcp` | 
| Save runtime rules as permanent | `sudo firewall-cmd --runtime-to-permanent` | 
| Start and enable | `sudo systemctl enable --now firewalld` | 

### SELinux management

| Task | Command | 
| ----- | ----- | 
| Current mode | `getenforce` | 
| Detailed status | `sestatus` | 
| Show file labels | `ls -Z <path>`, `ls -Zd <directory>` | 
| Show process labels | `ps -eZ` | 
| Add a permanent label rule | `sudo semanage fcontext -a -t httpd_sys_content_t "<path>(/.*)?"` | 
| Apply labels | `sudo restorecon -Rv <path>` | 
| List local rules | `sudo semanage fcontext -lC` | 
| Label a custom port | `sudo semanage port -a -t http_port_t -p tcp <port>` | 
| Show recent denials | `sudo ausearch -m avc -ts recent` | 
| Install the tools | `sudo dnf install -y policycoreutils-python-utils` | 

### File permissions

| Task | Command | 
| ----- | ----- | 
| Change owner and group | `sudo chown -R apache:apache /var/www/<site>` | 
| Directories to 755 | `sudo find /var/www/<site> -type d -exec chmod 755 {} \;` | 
| Files to 644 | `sudo find /var/www/<site> -type f -exec chmod 644 {} \;` | 
| Long listing | `ls -l <path>` | 
| Check permissions along a path | `namei -l <path>` | 

### Log monitoring

| Task | Command | 
| ----- | ----- | 
| Follow both Apache logs | `sudo tail -f /var/log/httpd/access_log /var/log/httpd/error_log` | 
| Last 20 errors | `sudo tail -n 20 /var/log/httpd/error_log` | 
| Count 404 responses | `sudo grep -c ' 404 ' /var/log/httpd/access_log` | 
| Systemd journal for Apache | `sudo journalctl -u httpd -f` | 
| SELinux denials | `sudo ausearch -m avc -ts recent` | 

### ngrok management

| Task | Command | 
| ----- | ----- | 
| Check the version | `ngrok version` | 
| Save the authtoken | `ngrok config add-authtoken <token>` | 
| Validate configuration and show its location | `ngrok config check` | 
| Tunnel to port 80 | `ngrok http 80` | 
| Tunnel to port 8080 | `ngrok http 8080` | 
| Local inspection interface | `http://127.0.0.1:4040` | 
| Diagnose connection problems | `ngrok diagnose` | 
| Update the agent | `ngrok update` | 
| Stop the tunnel | `Ctrl+C`, or `pkill ngrok` | 

[↑ Back to Table of Contents](#table-of-contents)

## 14. Interview Questions and Answers

Short, spoken-style answers. Practice saying them aloud.

### 1. What is HTTPD?

HTTPD is the Apache HTTP Server daemon on RHEL-family Linux. It listens on a port, receives HTTP requests, and returns web content such as HTML, CSS, images, or application output. The package, binary, and service are all called `httpd`.

### 2. What is the difference between Apache and Nginx?

Apache uses multi-processing modules, loads modules dynamically, and supports per-directory `.htaccess` overrides, so it is very flexible. Nginx has an event-driven architecture that handles many concurrent connections with low memory, so it is often used as a reverse proxy or load balancer. Both serve static sites well.

### 3. What is DocumentRoot?

It is the directory on disk that maps to the URL `/`. The default is `/var/www/html`. A request for `/about.html` makes Apache look for `about.html` inside the DocumentRoot.

### 4. What is the purpose of `httpd.conf`?

It is the main Apache configuration file at `/etc/httpd/conf/httpd.conf`. It holds global settings such as `Listen`, `ServerName`, `DocumentRoot`, the user and group, and the directives that include the files in `conf.d/` and `conf.modules.d/`.

### 5. What is a VirtualHost?

It lets one Apache server host several websites. Apache picks the right site by IP address, port, and the `Host` header, and each VirtualHost can have its own `DocumentRoot` and logs.

### 6. What is the `Listen` directive?

It tells Apache which IP address and port to bind to. For example, `Listen 8080` makes Apache accept connections on port 8080. Without a `Listen` directive, Apache does not serve anything.

### 7. How do you change Apache's default port?

I back up `httpd.conf` and change `Listen 80` to `Listen 8080`. Then I run `httpd -t` to validate the syntax and restart the service. I confirm the port with `ss -tlnp`, open it in firewalld, and check SELinux allows the port.

### 8. How do you troubleshoot an HTTPD service failure?

I run `systemctl status httpd` and `journalctl -xeu httpd`, then check `/var/log/httpd/error_log`. I run `httpd -t` to find syntax errors, and `ss -tlnp` for port conflicts. If those are clean, I check SELinux with `ausearch`, and make sure that the DocumentRoot exists.

### 9. What is the difference between `access_log` and `error_log`?

`access_log` records every request: client IP, time, URL, status code, and size. `error_log` records startup messages, warnings, and errors such as permission problems and denied access. I read `access_log` for traffic and `error_log` for faults.

### 10. Why is SELinux important for Apache?

SELinux confines the `httpd` process to a specific domain, `httpd_t`, so it can only read files labeled for web content. If Apache or a web application is compromised, the damage is limited. It is a second layer of access control on top of file permissions.

### 11. What is firewalld?

It is the default firewall management service on RHEL-family systems. It organizes rules into zones with different trust levels and manages the kernel's packet filter through the `firewall-cmd` tool, with services and ports that I can open or close.

### 12. What is the difference between runtime and permanent firewall rules?

Runtime rules apply immediately but disappear on reload or reboot. Permanent rules, added with `--permanent`, are saved on disk but only become active after `firewall-cmd --reload`. In practice I add permanent rules and reload.

### 13. How do you expose a website on a private server to the internet?

The traditional way is a public IP address, port forwarding on the router, DNS, and firewall rules. For a lab or a demo I use a tunnel service such as ngrok. The agent makes an outbound connection and gives me a public HTTPS URL, with no inbound firewall change.

### 14. What is ngrok?

ngrok is a tunneling service. A small agent on my machine connects outward to the ngrok cloud, and ngrok forwards traffic from a public URL through that tunnel to a local port. It is useful for demos, webhooks, and testing from outside the network.

### 15. What is a tunnel?

A tunnel is an encrypted connection that carries one network's traffic inside another connection. In this lab, internet HTTP requests travel inside a TLS connection that my server opened toward ngrok.

### 16. What happens when you execute `ngrok http 8080`?

The agent reads my authtoken and opens an outbound TLS connection to ngrok. ngrok creates a public HTTPS endpoint, and the agent forwards every request it receives to `localhost:8080`, where Apache answers. The terminal shows the public URL on the `Forwarding` line, and a local inspector runs on port 4040.

### 17. What does `httpd -t` do?

It checks the configuration syntax without touching the running service. I always run it before reloading or restarting, and I only continue when it prints `Syntax OK`.

### 18. What is the difference between reload and restart?

Reload re-reads the configuration gracefully with no downtime. Restart stops and starts the service, which drops connections for a moment. I use reload for most changes and restart when I change the listening port or modules.

### 19. Why may a custom DocumentRoot need extra SELinux configuration?

Files take their SELinux label from their location. Under `/var/www` the policy already labels them `httpd_sys_content_t`, but files moved in from a home directory keep the wrong label, and a path outside `/var/www` has no web label. I fix it with `semanage fcontext` for a permanent rule and `restorecon` to apply it.

### 20. What is the difference between `semanage fcontext` and `restorecon`?

`semanage fcontext` records a permanent labeling rule in the policy but does not change any file. `restorecon` applies the rules to the files on disk. I need both for a custom path.

### 21. Why not just disable SELinux when you get a 403?

Disabling removes an important security layer and hides the real problem. The fix is usually a label correction with `restorecon`. SELinux logs show exactly what was denied, so I diagnose with `ausearch` instead of switching it off.

### 22. A site works on the server but not from another machine. What do you check?

First that Apache listens on all interfaces with `ss -tlnp`, not only on `127.0.0.1`. Then the firewalld rule in the active zone, then the network path: VM networking mode, a cloud security group, or Wi-Fi isolation. I test from the other machine with `curl` or `Test-NetConnection`.

### 23. What does the `Require all granted` directive do?

It is the Apache 2.4 authorization rule that allows all clients to access a directory. Without a granting rule, Apache's default deny applies and the client gets `403 Forbidden`.

### 24. What are the correct permissions for web content?

Directories need `755` so that Apache can enter them, and files `644` so that it can read them. Apache needs execute permission on every directory in the path. Content should not be writable by the web server user unless the application needs it.

### 25. What are the security risks of using ngrok?

It makes a local service public, so anyone with the URL can reach it. The ngrok edge can see unencrypted traffic after it terminates TLS, and a leaked authtoken lets others create tunnels as me. I expose only the intended port, keep secrets out of the web root, protect the token, stop tunnels when I finish, and ask for permission on a corporate network.

### 26. How do you find which process uses a port?

I run `sudo ss -tlnp 'sport = :8080'`. It shows the listening socket and the process name and PID that own it.

[↑ Back to Table of Contents](#table-of-contents)

## 15. How to Explain This Lab in an Interview

### 15.1 The two-minute version

> "In my lab I set up an Apache web server on a RHEL-based Linux machine, hosted a static website on it, and then made it reachable from the internet using ngrok.
>
> I started by installing `httpd` with `dnf`, enabling it at boot, and checking with `systemctl` and `ss` that it was listening. Then I studied the layout: the main configuration in `/etc/httpd/conf/httpd.conf`, extra files in `conf.d`, the web root in `/var/www/html`, and the logs in `/var/log/httpd`.
>
> Next, I customized the server. I changed the `Listen` directive from 80 to 8080, deployed the prepared Northstar static website files under `/var/www/html`, and configured the `DocumentRoot` and matching `<Directory>` block to point to the directory containing `index.html`. I validated the configuration with `httpd -t` before restarting the service.
>
> I checked that Apache could read the website files, used 755 permissions on directories and 644 on files, and verified the SELinux labels with `restorecon`. I did not need to create a second website or manually write the HTML, CSS, JavaScript, and image files for this deployment.
>
> After that, I dealt with the two security layers that a real administrator can't skip. For SELinux, I checked that the files had the `httpd_sys_content_t` label, and I used `restorecon`, and `semanage fcontext` for paths outside `/var/www`, instead of disabling SELinux. For the firewall, I opened port 8080 permanently in `firewalld` and reloaded it. I tested from another device on my network using the server's IP address.
>
> Finally, to make the site public, I installed ngrok. ngrok doesn't ship an RPM, so I used the official binary, added my authtoken, and ran `ngrok http 8080`. ngrok gave me a public HTTPS URL, and I opened it from my phone on mobile data to confirm that it worked from a different network. I was careful not to commit the authtoken, and I stopped the tunnel afterwards, because exposing a local service publicly has security risks.
>
> I also practiced troubleshooting: 403 errors from permissions and SELinux labels, ports already in use, blocked firewalls, and ngrok errors, using the logs and commands such as `ss`, `namei`, `ausearch`, and `firewall-cmd --list-all`."

### 15.2 The 30-second version

> "I deployed a static website on Apache HTTPD on RHEL. I changed the port and the document root, fixed the SELinux labels and firewalld rules instead of disabling them, tested it over the LAN, and then used ngrok to publish it on a public HTTPS URL, which I verified from a mobile network. I also documented the troubleshooting steps for the common failures."

### 15.3 Follow-up questions to expect

| Question | Where to look in this guide | 
| ----- | ----- | 
| "Walk me through what happens when someone opens the ngrok URL." | [Section 10.1](#101-a-what-is-ngrok) | 
| "You get a 403. What do you check?" | [Section 12](#12-troubleshooting-guide), rows 4, 9, and 11 | 
| "Why didn't you disable SELinux?" | [Section 7.6](#76-why-disabling-selinux-is-not-the-recommended-solution) | 
| "What is the difference between a runtime and a permanent firewall rule?" | [Section 8.9](#89-runtime-vs-permanent-rules) | 
| "What would you do differently in production?" | HTTPS with a real certificate (`mod_ssl`), a real DNS name, root-owned content, log rotation, and no ngrok. Use a reverse proxy or a load balancer instead. | 

> \[!TIP\]
> Say what **you** did and **why**. Interviewers care more about your reasoning ("I used `restorecon` because the file had the wrong label") than about memorized commands.

[↑ Back to Table of Contents](#table-of-contents)

## References

**Apache HTTP Server**

* Apache HTTP Server 2.4 documentation: <https://httpd.apache.org/docs/2.4/>

* Core directives (`Listen`, `DocumentRoot`, `Directory`, `Options`, `AllowOverride`): <https://httpd.apache.org/docs/2.4/mod/core.html>

* Virtual hosts: <https://httpd.apache.org/docs/2.4/vhosts/>

**Red Hat and Fedora**

* Red Hat Enterprise Linux documentation (web servers, SELinux, firewalls): <https://docs.redhat.com/>

* Fedora documentation: <https://docs.fedoraproject.org/>

* CentOS Stream: <https://www.centos.org/centos-stream/>

**firewalld**

* firewalld documentation: <https://firewalld.org/documentation/>

**ngrok**

* Getting started: <https://ngrok.com/docs/getting-started/>

* Download and install: <https://ngrok.com/downloads/linux> and <https://download.ngrok.com>

* Agent configuration file: <https://ngrok.com/docs/agent/config>

* Free plan limits (dev domain, interstitial page): <https://ngrok.com/docs/pricing-limits/free-plan-limits>

* Error code reference: <https://ngrok.com/docs/errors>

> \[!NOTE\]
> Tools evolve. ngrok's installation methods, plan limits, and domain behavior change from time to time, so check the official ngrok documentation before relying on the details in Section 10. Test all commands on a lab machine before you use them in production.

> **Navigation:** [← Back to README](../README.md) • [Troubleshooting Guide](troubleshooting.md) • [↑ Back to Top](#apache-httpd-static-website-lab-install-secure-and-publish-with-ngrok)
