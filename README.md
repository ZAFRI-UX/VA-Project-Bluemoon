# BlueMoon: 2021 - System Hacking Report

**Week 3 Task - Perform System Hacking & Report/Walkthrough**

| | |
|---|---|
| **Prepared by** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Student ID** | 52215226113 |
| **Class** | L01-B03 |

---

## 1. Objective

The goal here is to get **root access** on the BlueMoon: 2021 VulnHub machine and write up the whole attack chain, following the system hacking steps from the Week 3 lecture:

**Reconnaissance -> Scanning -> Gaining Access -> Escalate Privileges -> Maintain Access -> Clear Tracks**

## 2. Target Information

| Field | Value |
|---|---|
| Machine | BlueMoon: 2021 |
| Source | [vulnhub.com/entry/bluemoon-2021,679](https://www.vulnhub.com/entry/bluemoon-2021,679/) |
| Author | Kirthik - Karvendhan |
| Difficulty | Easy |
| Attacker IP | 192.168.56.104 (Kali, Host-only network) |
| Target IP | 192.168.56.103 (discovered via recon) |
| Target OS | Linux (Debian), Apache/2.4.38 |

## 3. Reconnaissance

After importing the VM and putting both Kali and BlueMoon on a Host-only network, I checked my own IP with `ifconfig`.

![Figure 1: ifconfig showing attacker IP 192.168.56.104](evidence/fig01-ifconfig-attacker-ip.png)
*Figure 1: `ifconfig` showing attacker IP 192.168.56.104*

Then I used `netdiscover` to find other live hosts on the subnet. Two unfamiliar hosts showed up: `192.168.56.100` and `192.168.56.103`.

![Figure 2: netdiscover results showing candidate hosts](evidence/fig02-netdiscover-hosts.png)
*Figure 2: `netdiscover` results showing candidate hosts*

## 4. Scanning

I ran a version/service scan on `192.168.56.103`, which confirmed it as the BlueMoon:2021 target - Apache/2.4.38 (Debian) on port 80, with the HTTP title even showing the box name directly.

```
nmap -sC -sV -Pn -vv -n 192.168.56.103
```

![Figure 3: nmap scan confirming BlueMoon:2021 on port 80](evidence/fig03-nmap-sCsV-confirm-target.png)
*Figure 3: nmap scan confirming BlueMoon:2021 on port 80*

A full port scan (`nmap -p-`) also showed two more open services: port 21 (FTP) and port 22 (SSH), alongside port 80 (HTTP).

Running `gobuster` with a medium wordlist and image file extensions turned up a hidden path:

```
gobuster dir -u http://192.168.56.103 \
 --wordlist /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
 -x php,txt,html,png,jpg -t 40
```

![Figure 4: gobuster finding the hidden /hidden_text path](evidence/fig04-gobuster-hidden-path.png)
*Figure 4: gobuster finding the hidden `/hidden_text` path*

## 5. Gaining Access

Opening `/hidden_text` showed a maintenance page that referenced a hidden image, `.QR_C0d3.png`:

![Figure 5: curl output of /hidden_text revealing the hidden QR image reference](evidence/fig05-curl-hidden-text-qr-ref.png)
*Figure 5: curl output of `/hidden_text` revealing the hidden QR image reference*

I downloaded the QR image and decoded it with `zbarimg`, which revealed a shell script containing FTP login details:

- **Username:** `userftp`
- **Password:** `ftpp@ssword`

![Figure 6: zbarimg decoding the QR code to reveal FTP credentials](evidence/fig06-zbarimg-qr-ftp-creds.png)
*Figure 6: zbarimg decoding the QR code to reveal FTP credentials*

Logging into FTP with those credentials worked right away:

![Figure 7: successful FTP login as userftp](evidence/fig07-ftp-login-success.png)
*Figure 7: successful FTP login as userftp*

The FTP folder had two text files:

![Figure 8: FTP directory listing - information.txt and p_lists.txt](evidence/fig08-ftp-dir-listing.png)
*Figure 8: FTP directory listing - information.txt and p_lists.txt*

`information.txt` mentioned a user called **robin** and pointed to a password list, `p_lists.txt`, with about 30 candidate passwords:

![Figure 9: contents of information.txt and p_lists.txt](evidence/fig09-information-pwlist-contents.png)
*Figure 9: contents of information.txt and p_lists.txt*

I used that password list to brute-force robin's SSH login with Hydra:

```
hydra -l robin -P p_lists.txt 192.168.56.103 ssh
```

![Figure 10: Hydra finding robin's valid SSH password](evidence/fig10-hydra-ssh-bruteforce.png)
*Figure 10: Hydra finding robin's valid SSH password*

The password `k4rv3ndh4nh4ck3r` worked, and SSH login as `robin` succeeded:

![Figure 11: SSH login as robin, confirmed with whoami / id / ls -la](evidence/fig11-ssh-login-robin.png)
*Figure 11: SSH login as robin, confirmed with whoami / id / ls -la*

The first flag was sitting right in robin's home folder:

![Figure 12: User-1 flag](evidence/fig12-user1-flag.png)
*Figure 12: User-1 flag - `Fl4g{u5er1r34ch3d5ucc355fully}`*

## 6. Privilege Escalation - robin -> jerry

Inside robin's project folder, `sudo -l` showed robin could run a script, `feedback.sh`, as user **jerry** with no password. Reading the script revealed it passed user input straight into an unsanitised shell command (`$feedback`) - a classic **command injection** bug:

![Figure 13: feedback.sh source code and sudo -l showing NOPASSWD access as jerry](evidence/fig13-feedbacksh-sudo-l.png)
*Figure 13: feedback.sh source code and sudo -l showing NOPASSWD access as jerry*

Running the script as jerry via `sudo` and typing `/bin/bash` as the "feedback" input spawned a shell running as jerry instead of just printing text:

```
sudo -u jerry ./feedback.sh
Enter Your Name : test
Enter You FeedBack About This Target Machine : /bin/bash
```

![Figure 14: whoami confirming the shell now runs as jerry](evidence/fig14-shell-as-jerry.png)
*Figure 14: whoami confirming the shell now runs as jerry*

## 7. Privilege Escalation - jerry -> root

Checking jerry's groups with `id` showed jerry was in the **docker** group - a well-known way to escalate privileges, since Docker containers run as root by default. The second flag was also here, in jerry's home folder:

![Figure 15: id showing jerry is in the docker group](evidence/fig15-jerry-docker-group.png)
*Figure 15: id showing jerry is in the docker group*

![Figure 16: User-2 flag](evidence/fig16-user2-flag.png)
*Figure 16: User-2 flag - `Fl4g{Y0ur34ch3du53r25uc355ful1y}`*

I abused the docker group membership by mounting the host's root filesystem into a minimal alpine container and chrooting into it, which gave me a root shell on the host itself:

```
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

`whoami` and `id` confirmed root, and the final flag came from `/root`:

![Figure 17: root shell obtained via docker group abuse](evidence/fig17-docker-root-shell.png)
*Figure 17: root shell obtained via docker group abuse - whoami/id confirm uid=0(root)*

![Figure 18: Root flag](evidence/fig18-root-flag.png)
*Figure 18: Root flag - `Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`*

## 8. Flags Summary

| Flag | Value |
|---|---|
| User-1 | `Fl4g{u5er1r34ch3d5ucc355fully}` |
| User-2 | `Fl4g{Y0ur34ch3du53r25uc355ful1y}` |
| **Root** | `Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}` |

## 9. Conclusion

I fully compromised the BlueMoon: 2021 machine, from first recon all the way to root. The chain started with a hidden web path leaking a QR-coded FTP login, which led to a password list that cracked robin's SSH password. From there, a sudo-permitted script with unsafe input (command injection) got me into jerry's account, and jerry's docker group membership gave a direct path to root by mounting the host filesystem inside a privileged container.

**Key takeaways:**
- Never hide credentials in files a client can reach, even behind a QR code.
- Don't pass raw user input into shell commands, especially in sudo-permitted scripts.
- Treat docker group membership as basically the same as root when deciding who gets it.
