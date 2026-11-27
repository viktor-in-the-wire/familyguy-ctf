# Family Guy — Official Writeup

![Family Guy](assets/family-guy.webp)

> **Room created by Viktor Grozdev.** [Family Guy](https://tryhackme.com/room/familyguy) is a CTF designed, built and published on TryHackMe by Viktor Grozdev. This is the official walkthrough of the intended solution path.

**Difficulty:** Medium
**Estimated time:** 60 minutes
**Created by:** Viktor Grozdev

Hello guys! Today I am going to walk you through the steps you need to take to root the Family Guy machine on TryHackMe.

> ⚠️ **Spoilers ahead.** If you haven't tried the room yet, [give it a go first](https://tryhackme.com/room/familyguy).

## Table of Contents
- [Setup](#setup)
- [1. Web App](#1-web-app)
- [2. SMB Client](#2-smb-client)
- [3. FTP](#3-ftp)
- [4. Machine](#4-machine)

## Setup

First let's add the machine to our `/etc/hosts` and then enable our OpenVPN connection (as root):

```bash
echo '<ip> familyguy' >> /etc/hosts
openvpn /path/to/ovpn
```

## 1. Web App

We should first scan the machine's IP for any open ports.

```bash
nmap -Pn -sC -sV -p- familyguy
```

- `-Pn` — don't ping the machine, start the scan immediately
- `-sC` — default script scan, runs Nmap's default scripts against the target to grab banners, check SMB shares, etc.
- `-sV` — version detection, tells us the version of the service running instead of just saying "port 80 is open"
- `-p-` — scan all ports, since by default Nmap only scans the top 1000

And from the scan we get this:

```
nmap -Pn -sC -sV -p- familyguy
Starting Nmap 7.95 ( https://nmap.org ) at 2026-07-08 18:54 EEST
Nmap scan report for familyguy (10.113.164.219)
Host is up (0.051s latency).
Other addresses for familyguy (not scanned): 10.113.164.219
Not shown: 65530 closed tcp ports (reset)
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 3.0.5
22/tcp  open  ssh         OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 8f:1d:43:cf:7c:9a:92:8c:e1:ae:f7:bd:27:3d:26:11 (ECDSA)
|_  256 03:88:b1:21:df:87:68:4e:e0:b8:3e:f9:a8:86:9b:88 (ED25519)
80/tcp  open  http        nginx 1.18.0 (Ubuntu)
|_http-server-header: nginx/1.18.0 (Ubuntu)
| http-robots.txt: 1 disallowed entry
|_/4dm1n_b4ck7ps
|_http-title: Griffin Family Network - Home
139/tcp open  netbios-ssn Samba smbd 4
445/tcp open  netbios-ssn Samba smbd 4
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Host script results:
| smb2-time:
|   date: 2026-07-08T15:55:48
|_  start_date: N/A
|_clock-skew: -1s
|_nbstat: NetBIOS name: , NetBIOS user: <unknown>, NetBIOS MAC: <unknown> (unknown)
| smb2-security-mode:
|   3:1:1:
|_    Message signing enabled but not required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 62.17 seconds
```

We can see that we have FTP open, but anonymous login is not allowed.

For the web server, the interesting part is:

```
80/tcp  open  http        nginx 1.18.0 (Ubuntu)
|_http-server-header: nginx/1.18.0 (Ubuntu)
| http-robots.txt: 1 disallowed entry
|_/4dm1n_b4ck7ps
|_http-title: Griffin Family Network - Home
```

`robots.txt` is disallowing `/4dm1n_b4ck7ps`. In case you didn't catch it in this Nmap scan, you could also find it by manually checking `robots.txt` or by doing directory enumeration.

Now let's go ahead and look at the web page.

![Web page](assets/web_page.png)

Reading through the contents of the page, it's just story info about why Peter created the site.

Let's check out the hidden directory we found from the Nmap scan earlier.

![Admin login page](assets/admin_login.png)

We see an admin login page.

So far we haven't collected any information that gives us ready credentials to use, and SQL injection doesn't seem to work either. Though after skimming through the blog posts, it becomes obvious that Peter is the owner of the website, meaning the username is most likely `peter`. We don't have anything else to go on, so let's try Hydra.

```bash
hydra -l peter -P /usr/share/wordlists/rockyou.txt familyguy http-post-form '/4dm1n_b4ck7ps:username=^USER^&password=^PASS^:Invalid Credentials!' -I -V
```

And we get that the credentials are `peter:<REDACTED>`.

![Admin dashboard](assets/admin_dashboard.png)

Moving on, we see a dashboard with a shopping list lookup. Trying numbers like 1, 2, 3, etc. works and shows some products — I'm assuming these are being pulled from a database. Inspecting the page reveals the parameter name the backend is looking for when receiving requests: `item_id`.

Great, let's load up sqlmap.

```bash
sqlmap -u "http://familyguy/4dm1n_d4shb04rd" --data="item_id=1" --cookie="session=<paste_your_cookie_here>" --dump
```

With this command we manage to dump the whole database! After looking carefully, I found the number for the clock.

## 2. SMB Client

After reading through the dumped data, I found something very interesting.

![Password policy](assets/passwordpolicy.png)

With this we understand what kind of password Lois has for her SMB shares. But where do we get the actual information to build it? From the site's blog page — the year they got married, and her favorite tea. For the final character, you can either work it out manually or just throw the candidates at a tool like Hashcat or John the Ripper.

Running `smbclient -L //familyguy -N` we find her `secret_files` share.

Logging in with `lois:<REDACTED>`, inside we find `brian_novel_backup.zip`.

Running `unzip brian_novel_backup.zip` asks us for a password, so:

```bash
zip2john brian_novel_backup.zip > zip.hash
john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash
```

We crack it and get the password. With it, we unzip `brian_novel_backup.zip` and get:

- `lois_and_brian.jpg`
- `love_note.txt`
- `ftp_access.zip`

Reading the note doesn't give us anything useful, leaving us with an image and another password-protected zip file.

Running `steghide extract -sf lois_and_brian.jpg` with no passphrase gives us `hidden_note.txt`. Inside this note we find the password for the zip file. Unzipping it, we find the credentials for `brianftp`.

## 3. FTP

Now that we're logged in as `brianftp`, we see two folders in the root directory: `my_files/` and `scripts/`.

`my_files` is writeable but empty, while `scripts/` contains a text file and a `.sh` file.

Reading the text file, it hints that there's a cron job executing this script every minute, moving files from `my_files/` into Brian's real account folder. Let's read `organize.sh` for clarity, and to understand what's happening under the hood.

```bash
if [[ "$filename" =~ \.sh ]]; then
    /usr/bin/chmod +x "$dest_file"
    /usr/bin/nohup "$dest_file" >/dev/null 2>&1 &
```

This part here is a big hint for what's coming next: if there's a `.sh` file inside `my_files/`, it gets moved into Brian's directory, made executable, and then executed.

Realizing that, we quickly generate our own `revshell.sh` and `put revshell.sh` inside `my_files/`. In a second terminal we set up our listener:

```bash
nc -lvnp <port>
```

Waiting up to a minute, we get a reverse shell as `brian`.

## 4. Machine

First, you should upgrade your shell so it's easier to move around and read files.

After checking for any misconfigured SUID files with:

```bash
find / -type f -perm -4000 2>/dev/null
```

nothing interesting shows up. I also checked `cat /etc/crontab` but there was nothing there either.

Let's check the usual world-writeable folders — `/tmp`, `/opt`, `/dev/shm`, `/var/tmp`... `/opt`? At first it looked empty, but running `ls -la` revealed a hidden folder: `.stewie_gear`.

Inside, there are two files: `mainframe` and `session_shell.sh`.

Running `file mainframe` shows the file is a socket, and `session_shell.sh` just spins up a shell session. I also noticed that `mainframe` is owned by user `stewie` and group `brian` — a group we're part of.

`file` telling us this wasn't a regular file but a socket is the key detail that points toward tmux specifically, and here's why. A socket, in Linux terms, is a mechanism processes use to communicate — but the ones you find sitting on disk like this (as opposed to network sockets) are usually just endpoints a running background process has left behind so something else can reach in and talk to it. So once `file` told us this was a socket, the real question became: what kind of process leaves a socket file sitting in the filesystem for us to interact with?

That's where the naming and context help rule things in. tmux specifically works by creating a Unix domain socket to represent each session — normally that socket lives in `/tmp/tmux-<uid>/`, invisible unless you're the same user. But tmux also lets you specify a custom socket location with `-S`, meaning a session doesn't have to live in the default spot at all — it can be dropped anywhere, under any name, including something like `mainframe` sitting inside `/opt/.stewie_gear`.

Combine that with the second file, `session_shell.sh`, which turns out to just be an infinite loop spawning `/bin/bash` — a classic way of keeping a shell "alive" indefinitely inside a tmux pane, so a session never dies even if the shell inside it exits. Put those two files together — a socket plus a script whose only job is to keep a shell running forever — and it stops looking like a coincidence. It looks like someone deliberately created a persistent tmux session on a custom socket, most likely for their own convenience so they could reconnect to their work later, and forgot to lock down access to it.

Running:

```bash
tmux -S ./mainframe list-sessions
```

gives us:

```
weapons_control: 1 windows (created Wed Jul  8 15:41:05 2026)
```

We see a live session sitting inside this socket. Let's attach to it:

```bash
tmux -S ./mainframe attach
```

And we are Stewie!

---

Thank you for playing the room and reading this writeup! Hope you enjoyed it and learned something new. More rooms by Viktor Grozdev for all difficulty levels are coming soon :)
