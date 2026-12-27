# Week 9 - Lab 8: Doomsday: 1 (VulnHub Writeup)

Repo: `week9-lab8-doomsday`

| | |
|---|---|
| **Name** | Muhammad Aiman Asnawi Bin Azman |
| **Student ID** | 52215226183 |
| **Course** | IKB21403 - Vulnerability Analysis |
| **University** | Universiti Kuala Lumpur (UniKL) |
| **Machine** | Doomsday: 1 (VulnHub, by c0rruptedb1t) |

Full step-by-step writeup with screenshots: [WRITEUP.md](WRITEUP.md)

## Objective

The challenge states: "Stop the doomsday from occurring by disabling the doomsday devices."

This box has two separate machines on one network. The end goal is not just to get root - it's to sabotage the ICBM firmware so the missiles fail (overheat and self-destruct) instead of hitting their target, then capture the flag.

## Network

| Machine | IP | Role |
|---|---|---|
| Kali (attacker) | 192.168.56.104 | My machine |
| Control Server (stheno) | 192.168.56.105 | Web server, control server, flag location |
| Doomsday Server (HereBeICBMs) | 192.168.56.107 | ICBM firmware and launch interface |

Note: the Doomsday Server has a ~12 hour countdown timer. If left running too long, the ICBMs auto-launch and the VM needs to be re-imported.

## Attack Path Summary

1. Found a SQL injection in the login form on .105. Used it to bypass login and to read files on the server (LOAD_FILE), which exposed the admin password as an MD5 hash.
2. Cracked the MD5 hash using John the Ripper.
3. Used the cracked password to log into POP3 (mail) and found an email referencing a dev tool called SthenoDev.zip.
4. Reverse engineered the dev tool and found a login bypass, plus a restricted "DEV SHELL" with a small list of allowed commands.
5. One of the allowed commands, `find`, can run arbitrary commands with `-exec`. Used this to get a full reverse shell as user developer.
6. Found a SUID binary called codesigner that calls `date` without a full path. Hijacked PATH with a fake `date` binary to get a root shell.
7. Found the real firmware source code (hidden inside an image, encrypted). Decrypted it, then modified only the temperature-check function so it always reports overheating - the rest of the firmware is untouched so it still passes the flight test.
8. Encrypted the modified firmware, uploaded it over FTP, deployed it through the ICBM control interface, and triggered the launch. All 10 missiles launched, then overheated and self-destructed mid-flight.
9. Retrieved the flag.

## Flag

```
Congrats on finishing Doomsday!
~c0rruptedb1t
```

## Tools Used

- nmap, gobuster - recon
- Manual SQL injection (UNION-based)
- hashcat, John the Ripper (rockyou.txt) - hash cracking
- netcat, POP3 (manual) - mail access
- radare2 - reverse engineering the SthenoDevTool binary
- GNU GPG - decrypting/signing the firmware
- ftp - firmware upload
- VirtualBox host-only network - lab setup

## Notes / Lessons Learned

- SQL injection was the entry point for the whole chain - proper input validation would have stopped it at step 1.
- Weak/reused passwords are still the easiest pivot - only 1 of 8 cracked hashes was needed to move forward.
- A command whitelist isn't safe if one of the allowed tools (find) can itself run other commands.
- SUID binaries should always call other programs using a full/absolute path.
- A code-testing pipeline that only checks signatures isn't enough - it accepted firmware that flew correctly but was secretly sabotaged.
- Signature/verification systems are only as strong as the clock they trust - faking the system time let an expired signing key pass.

---

This writeup is for academic purposes (IKB21403, UniKL). All testing was done on a VulnHub machine inside an isolated VirtualBox lab network.
