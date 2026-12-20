# Ticket 3 — The intern cannot see the shared folder

- **Course:** IFT 103 · Operating System Architecture (Week 10)
- **Author:** Aisulu Serikbayeva (`CYB26-6`) — solo
- **Environment:** VirtualBox `NatNetwork` (`10.0.2.0/24`, gateway `10.0.2.1`), guests `lab01-ubuntu` and `lab02-windows`
- **Files:** [transcript-linux.md](transcript-linux.md) · [transcript-windows.md](transcript-windows.md) · [explanation.md](explanation.md) · [evidence/](evidence/)

## 1. What was asked
> From: Madina S. (Accounts) · Subject: internet not working on the new machines
> “The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting.”

## 2. What was actually needed
The message provides two key clues: "it was working on Friday" means something *changed*, and "I checked on my machine and everything is fine" means the office network itself works, so the fault is inside the two new computers. What it gets wrong is lumping link, address, routing, firewall, and name lookup together as "the internet is broken" — the two machines turned out to fail in **different** ways. On Windows, DHCP was turned off so the adapter had no usable address or gateway (fallback `169.254.61.163/16`); on Linux, addressing and internet reachability by IP worked, but DNS pointed to a dead hard-coded server (`10.255.255.53`). Because "nothing opens" looks the same to the user, I initially assumed both VMs would share the same fault — that assumption was wrong. The "shared folder" has no server name or share path in the message, so I treated it as a stand-in for any network resource and verified connectivity and name resolution end to end; I would have asked Madina which server and which path she means. What was required: command-line-only diagnosis, fixes at the source that survive a reboot (not just a working ping), raw `.txt` evidence, and honest transcripts including dead ends.

## 3. What I did
- **Linux (`lab01-ubuntu`):** Worked bottom-up through `ip link`, `ip addr`, `ip route`, `ip neigh`, and `ping -c 4 8.8.8.8`. All layer 1–3 and IP reachability checks passed (`10.0.2.15/24`, `default via 10.0.2.1`, `8.8.8.8` reachable), isolating the fault to DNS. `resolvectl status` showed `10.255.255.53`, and `timeout 8 getent hosts google.com` timed out (`exit=124`). Checking `/etc/resolv.conf` (local `systemd-resolved` stub `127.0.0.53`) and `/etc/hosts` (default content) were dead ends. **Root cause:** `/etc/netplan/00-installer-config.yaml` contained `dhcp4-overrides: use-dns: false` and `nameservers: [10.255.255.53]`, ignoring DHCP-provided DNS. A temporary DNS change (`sudo resolvectl dns enp0s3 8.8.8.8`) made `getent hosts google.com` succeed (`exit=0`), confirming the cause. I then removed both override blocks (keeping `dhcp4: true`) and ran `sudo netplan apply`. `ufw` was already `inactive`, so the firewall was ruled out. After reboot, DNS returned from DHCP as `192.168.0.1` (replacing the temporary `8.8.8.8`), and gateway, `8.8.8.8`, and `google.com` all passed (`0%` packet loss, `exit=0`). Transcript: [transcript-linux.md](transcript-linux.md).
- **Windows (`lab02-windows`):** `netsh interface show interface` showed `Ethernet` enabled and connected, while `ipconfig /all` and `netsh interface ipv4 show config` showed `DHCP Enabled: No` and fallback address `169.254.61.163/16` with no gateway. `ping 8.8.8.8` returned `General failure` and `ping google.com` returned `could not find host`. Checking `sc query Dhcp` was a dead end — the service was `RUNNING`. **Root cause:** DHCP was disabled on the `Ethernet` adapter. I enabled DHCP (`netsh interface ip set address name="Ethernet" dhcp`) and ran `ipconfig /renew`, obtaining `10.0.2.3`, gateway `10.0.2.1`, and DNS `192.168.0.1` (lease from `10.0.2.2`). `hosts` contained comments only. After reboot, DHCP stayed enabled with `10.0.2.3` and DNS `192.168.0.1`, and `10.0.2.1`, `8.8.8.8`, `nslookup google.com`, and `ping google.com` all passed (`0%` loss). The firewall remained ON with `AllowOutbound` on all profiles, and `route print` confirmed `0.0.0.0 → 10.0.2.1`. Transcript: [transcript-windows.md](transcript-windows.md).
- **Not used as a "fix":** I did not disable the firewall, change the VirtualBox network mode, or restore a snapshot to hide either fault.
- **Which shell made the fault easier to find:** `bash` on Ubuntu. `ip route`, `resolvectl status`, `getent hosts`, and `/etc/netplan/00-installer-config.yaml` each checked one clear layer and saved cleanly into `.txt` files with `| tee`, and the entire Linux fault lived in one readable YAML file. On Windows, `ipconfig /all` revealed `DHCP Enabled: No` quickly, but confirming and ruling out settings required switching across `ipconfig`, `netsh`, `sc`, `route`, and `type`. Windows was the quicker spot; Linux was the cleaner investigation.

## 4. Evidence
All files are raw text command outputs (except the transcribed Linux baseline noted below). Per-row links are inside both transcripts.

| File(s) | What it proves |
|---|---|
| `evidence/windows-before-fault.txt`, `evidence/linux-before-fault.txt` | pre-fault baseline ("it was working on Friday"): Windows (`Thu 12/17/2026 22:12:14.64`) passes `ping 8.8.8.8` (4/4, `0%` loss, avg `92 ms`) and `ping google.com` (`173.194.220.113`, 4/4, `0%` loss, avg `130 ms`); Linux (`Fri Dec 18 09:55:28 AM UTC 2026`) shows `enp0s3` at `10.0.2.15`, DNS `192.168.0.1`, `ping -c 2 8.8.8.8` (2/2, `0%` loss, avg `116.392 ms`), and `getent hosts google.com` (`exit=0`) |
| `evidence/linux/linux-01` … `linux-04` | link UP, `10.0.2.15/24`, default route via `10.0.2.1`, `10.0.2.1` reachable, `ping -c 4 8.8.8.8` passes (layers 1–3 fine) |
| `evidence/linux/linux-05` … `linux-07` | DNS server `10.255.255.53`; `/etc/resolv.conf` stub `127.0.0.53`; `getent` times out (`exit=124`) |
| `evidence/linux/linux-08` | `/etc/hosts` is default/clean (dead end) |
| `evidence/linux/linux-09`, `linux-09b` | netplan file holds the root cause (`dhcp4-overrides: use-dns: false`, `nameservers: [10.255.255.53]`) |
| `evidence/linux/linux-10`, `linux-10b` | temporary DNS change makes `getent hosts google.com` succeed (`exit=0`) |
| `evidence/linux/linux-11` … `linux-11e` | permanent netplan fix, `sudo netplan apply`, `ufw` inactive |
| `evidence/linux/linux-12` … `linux-12g` | after reboot: DHCP DNS `192.168.0.1`, gateway, `8.8.8.8`, and `google.com` all work |
| `evidence/windows/win-01` … `win-05` | `Ethernet` up, `DHCP Enabled: No`, `169.254.61.163/16`, no gateway/connectivity; `Dhcp` service `RUNNING` (dead end) |
| `evidence/windows/win-06` … `win-11` | DHCP enabled, lease `10.0.2.3`, gateway/IP/DNS work, `hosts` clean |
| `evidence/windows/win-12-reboot-ipconfig.txt`, `evidence/windows/win-12-reboot-tests.txt` | after reboot: DHCP stays enabled, lease `10.0.2.3`, DNS `192.168.0.1`, all tests pass |
| `evidence/windows/win-13-firewall.txt`, `evidence/windows/win-13-route-after.txt` | firewall left ON (`AllowOutbound`); default route `0.0.0.0 → 10.0.2.1` |

**Note on `before-fault` logs:** `windows-before-fault.txt` is raw CMD output saved in `C:\Windows\System32\windows-before-fault.txt`. `linux-before-fault.txt` was captured as a terminal screenshot from the `before-ticket3` Ubuntu state and transcribed verbatim to text (it ran `getent hosts google.com` instead of `ping google.com`, and `cat /etc/netplan/00-installer-config.yaml` returned `Permission denied` without `sudo`). Both `before-ticket3` and `after-ticket3-fixed` snapshots were kept in VirtualBox.

## 5. What I would do differently
Several dead ends and typos cost extra time: checking `/etc/hosts` on Linux and `sc query Dhcp` on Windows, looking at `/etc/resolv.conf` before `resolvectl status` (with `systemd-resolved`, `/etc/resolv.conf` only shows the local stub `127.0.0.53`), running Windows commands from `C:\Windows\System32` so `> evidence\...` failed (`path not found`), typing `<gateway>` literally into `ping`, and Linux typos such as `ping -c 8.8.8.8` (missing count `2`), `tee~/evidence/...`, and naming the export archive `linux-evidence.gz` before renaming it to `.tar.gz`. Next time I would save both `*-before-fault.txt` files directly by redirection before running the fault scripts, `cd` into a working folder before redirecting output, and go straight to `resolvectl status` and `/etc/netplan/*.yaml` on Ubuntu once IP ping passes.

**AI use:** An AI assistant was used to explain diagnostics, help troubleshoot file exports, and structure/edit this documentation; all VM commands, fixes, reboot checks, and raw outputs are my own.
