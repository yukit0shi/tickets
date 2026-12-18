# Linux Transcript (`lab01-ubuntu`)

| Command | Expected | Got | Concluded |
| :--- | :--- | :--- | :--- |
| `ip link` | `enp0s3` UP | Saved in `evidence/linux/linux-01-link.txt` | Layer 1 baseline checked; move to addressing |
| `ip addr` | Valid IPv4 lease and mask | Saved in `evidence/linux/linux-02-*.txt` | Check routing and gateway reachability |
| `ip route` | Default via `10.0.2.1` | Saved in `evidence/linux/` | Verify DNS config and netplan overrides |
| `ping -c 8.8.8.8 2>&1 \| tee ~/evidence/linux-12e-reboot-ping-ip.txt` | Two replies | `ping: invalid argument: '8.8.8.8'` | Dead end (typo): missing `2` after `-c`; re-run |
| `ping -c 2 8.8.8.8 2>&1 \| tee ~/evidence/linux-12e-reboot-ping-ip.txt` | 0% loss | 2/2 received, `0% packet loss`, avg `105.342 ms` | IP reachability verified post-reboot |
| `resolvectl status` (post-reboot) | DHCP DNS server | `192.168.0.1` on `enp0s3` (`evidence/linux/linux-12c-reboot-resolvectl.txt`) | Netplan fix survived reboot |
| `getent hosts google.com` (post-reboot) | Addresses, `exit=0` | IPv6 records returned, `exit=0` (`evidence/linux/linux-12f-reboot-dns.txt`) | Name resolution works post-reboot |
| `ping -c 2 google.com` (post-reboot) | Replies from `google.com` | 2/2 from `173.194.220.101`, `0% loss` (`evidence/linux/linux-12g-reboot-ping-dns.txt`) | Linux target verified |
