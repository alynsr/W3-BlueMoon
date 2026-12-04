# BlueMoon 2021 — VulnHub Walkthrough

**Name:** NUR ALYA INSYIRAH BINTI KAMARULZAMAN

**Class:** L01-B03

**Course:** IKB21403 Vulnerability Analysis

**Submission Date:** 6 December 2026

--- 

*⭐ Documented for academic research and controlled penetration testing environments.*

**Target:** [BlueMoon 2021 (VulnHub)](https://www.vulnhub.com/entry/bluemoon-2021,679/)
**Goal:** Gain root access and capture the flags.
**Environment:** BlueMoon imported into VirtualBox, attached to the Host-Only network (`VirtualBox Host-Only Ethernet Adapter`, `192.168.56.0/24`) alongside a Kali Linux attacker VM on the same network.

---

## 1. Reconnaissance

With both VMs on the same host-only network, an ARP scan was run to identify the target's IP address among the hosts on the subnet.

Known hosts on the network: `192.168.56.1` (gateway), `192.168.56.100` (DHCP server). A third host, `192.168.56.103`, was identified as the BlueMoon target.

<img src="screenshots/01-arp-scan-target-identification.png" width="650">

---

## 2. Scanning

A full service and version scan was run against the target to enumerate open ports and identify running services:

```
nmap -sC -sV -Pn -vv 192.168.56.103
```

**Result:** Three open ports were found:

| Port | Service | Version |
|------|---------|---------|
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 7.9p1 (Debian) |
| 80/tcp | HTTP | Apache 2.4.38 (Debian), title "BlueMoon:2021" |

<img src="screenshots/02-nmap-service-scan.png" width="650">

---

## 3. Enumeration

### 3.1 FTP

Anonymous FTP login was attempted first, since it is a common misconfiguration, but was explicitly denied — ruling out that path early.

```
ftp 192.168.56.103
```

<img src="screenshots/03-ftp-anonymous-denied.png" width="500">

### 3.2 Web Server — Page Source

The homepage was inspected directly for clues before brute-forcing directories. The HTML source referenced two hidden, dot-prefixed image files — `.blue.jpg` and `.starts.jpeg` — which are not listed by default directory scans and suggested something was deliberately hidden.

```
curl http://192.168.56.103/index.html
```

<img src="screenshots/04-page-source-hints.png" width="650">

### 3.3 Web Server — Directory Brute Force

A directory scan with the DirBuster **small** wordlist returned nothing beyond what was already known:

```
gobuster dir -u http://192.168.56.103 --wordlist /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt
```

<img src="screenshots/05-gobuster-small-wordlist.png" width="650">

Adding common file extensions (`php,html,txt`) to the same small wordlist only surfaced the default `index.html`:

```
gobuster dir -u http://192.168.56.103 --wordlist /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt -x php,html,txt
```

<img src="screenshots/06-gobuster-small-wordlist-ext.png" width="650">

Since the small list was insufficient, the scan was repeated with the larger DirBuster **medium** wordlist. This uncovered a hidden path, `/hidden_text`, that the smaller list had missed:

```
gobuster dir -u http://192.168.56.103 -x php,txt,html --wordlist /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

<img src="screenshots/07-gobuster-medium-wordlist-hidden_text.png" width="650">

### 3.4 Steganography Check (Dead End)

Before pursuing `/hidden_text`, the two dot-prefixed images referenced in the page source (`.blue.jpg`, `.starts.jpeg`) were investigated as a possible steganography lead, since `steghide` reported embedded-data capacity for both files. `stegseek` was run against `.blue.jpg` using the `rockyou.txt` wordlist, and `steghide` was tried directly against `.starts.jpeg`; neither produced a valid passphrase. This path was ruled out as a decoy, and investigation continued through `/hidden_text` instead.

```
stegseek .blue.jpg /usr/share/wordlists/rockyou.txt
steghide info .starts.jpeg
```

<img src="screenshots/09-steganography-dead-end.png" width="650">

### 3.5 Hidden Page and QR Code

Visiting `/hidden_text` returned a "Maintenance" page linking to an image, `.QR_C0d3.png`:

```
curl http://192.168.56.103/hidden_text
```

<img src="screenshots/08a-hidden_text-page-source.png" width="650">
<img src="screenshots/08b-hidden_text-page-source.png" width="500">

The image was downloaded and decoded as a QR code:

```
curl http://192.168.56.103/.QR_C0d3.png -O
sudo apt install zbar-tools -y
zbarimg .QR_C0d3.png
```

**Result:** The QR code decoded to a shell script embedding FTP credentials:

```
USER: userftp
PASSWORD: ftpp@ssword
```

<img src="screenshots/10-qr-decode-credentials.png" width="500">

---

## 4. Gaining Access

### 4.1 FTP Login

Logging into FTP with the decoded credentials gave access to two files, which were downloaded and read:

```
ftp 192.168.56.103
# user: userftp / pass: ftpp@ssword
get p_lists.txt
get information.txt
```

`p_lists.txt` is a password wordlist:

<img src="screenshots/11-ftp-password-list.png" width="400">

`information.txt` is a message addressed to a user named **robin**, confirming that one of the passwords in the list belongs to that account:

<img src="screenshots/12-ftp-information-txt.png" width="650">

### 4.2 SSH Brute Force

With a confirmed username (`robin`) and a small, targeted password list, Hydra was used to brute-force the SSH service rather than a generic wordlist — a much faster and more targeted approach given the information gathered:

```
hydra -l robin -P p_lists.txt 192.168.56.103 ssh
```

**Result:** Valid credentials were found:

```
user: robin
pass: k4rv3ndh4nh4ck3r
```

<img src="screenshots/13-hydra-ssh-crack.png" width="650">

Logging in via SSH as robin confirmed access and retrieved the first flag:

```
ssh robin@192.168.56.103
cat user1.txt
```

<img src="screenshots/14-user-flag-access.png" width="500">

---

## 5. Privilege Escalation

Robin's sudo permissions were checked for any misconfigured privileges:

```
sudo -l
```

**Result:** Robin can run `/home/robin/project/feedback.sh` as the user **jerry**, with no password required:

```
(jerry) NOPASSWD: /home/robin/project/feedback.sh
```

<img src="screenshots/15-sudo-l-privilege.png" width="650">

Running the script revealed an interactive "feedback" prompt that takes unsanitized user input:

```
sudo -u jerry ./feedback.sh
```

<img src="screenshots/16-feedback-sh-exploit.png" width="500">

Supplying `/bin/bash` as input broke out of the script's intended flow, since the script passes its input straight to an execution function without validation — a classic OS command injection flaw. This spawned an interactive shell running as **jerry**:

```
whoami
python3 -c 'import pty; pty.spawn("/bin/bash")'
cat user2.txt
```

Enumerating jerry's group memberships showed membership in the **docker** group — functionally equivalent to root, since a container launched with the host filesystem mounted can be used to escape to the host as root. ([Reference: GTFOBins – docker](https://gtfobins.github.io/gtfobins/docker/))

```
id
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

This mounted the host's root filesystem into a container and chrooted into it, granting a root shell on the host itself.

---

## 6. Root Access

With root access confirmed via the Docker group escalation, the final flag was retrieved:

```
cd /root
cat root.txt
```

🏆 **Root Flag:** `Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`

---

## Mitigations

- **Remove Sensitive Data:** Never store QR codes, password lists, or configuration hints (`information.txt`) on publicly accessible or low-security FTP servers.
- **Input Sanitization:** Custom scripts (`feedback.sh`) must validate and sanitize all user input before passing it to system execution functions to prevent OS Command Injection.
- **Principle of Least Privilege:** Standard users must be removed from the `docker` group, as it is functionally equivalent to granting passwordless root access via volume mounting.

---

*⭐ Documented for academic research and controlled penetration testing environments.*
