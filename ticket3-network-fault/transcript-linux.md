# Transcript — Linux (`lab01-ubuntu`, Ubuntu, bash)

Raw outputs are in `evidence/linux/`. Every row is a command I actually ran, in order.

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `ip link` | interface UP | `enp0s3` UP, LOWER_UP ([01](evidence/linux/linux-01-link.txt)) | physical layer fine |
| `ip addr` | address in `10.0.2.x` | `10.0.2.15/24`, dynamic ([02](evidence/linux/linux-02-addr.txt)) | DHCP gave an address |
| `ip route`, `ip neigh` | default route, gateway visible | `default via 10.0.2.1`; `10.0.2.1` REACHABLE ([03](evidence/linux/linux-03-route.txt), [03b](evidence/linux/linux-03b-neigh.txt)) | layers 1–3 fine, routing is not the fault |
| `ping -c 4 8.8.8.8` | replies | 4/4, avg ~93 ms ([04](evidence/linux/linux-04-ping-ip.txt)) | internet works by IP, so the problem is names (DNS) |
| `resolvectl status` | DNS server from DHCP | DNS server `10.255.255.53` ([05](evidence/linux/linux-05-resolvectl.txt)) | suspicious: not an address the network hands out |
| `cat /etc/resolv.conf` | real DNS server | `nameserver 127.0.0.53` ([06](evidence/linux/linux-06-resolvconf.txt)) | **dead end:** shows only the local `systemd-resolved` stub; the real DNS server is in `resolvectl`, not here |
| `timeout 8 getent hosts google.com` | addresses | nothing, `exit=124` ([07](evidence/linux/linux-07-dns.txt)) | name lookup times out: the DNS server does not answer |
| `cat /etc/hosts` | no overrides | default content ([08](evidence/linux/linux-08-hosts.txt)) | **dead end:** hosts file is clean, not the cause |
| `ls -l /etc/netplan`, `sudo cat /etc/netplan/00-installer-config.yaml` | find where DNS is set | `dhcp4-overrides: use-dns: false` + `nameservers: [10.255.255.53]` ([09](evidence/linux/linux-09-netplan-ls.txt), [09b](evidence/linux/linux-09b-netplan.txt)) | **root cause:** DHCP DNS ignored, a dead DNS server hard-coded |
| `sudo resolvectl dns enp0s3 8.8.8.8` | lookups start working | no output ([10](evidence/linux/linux-10-temp-dns.txt)) | temporary fix applied |
| `getent hosts google.com` | address | `2a00:1450:400f:802::200e`, `exit=0` ([10b](evidence/linux/linux-10b-dns-temp-test.txt)) | hypothesis confirmed: DNS server was the problem; will not survive reboot |
| edit yaml: remove `dhcp4-overrides` and `nameservers`, keep `dhcp4: true` | clean config | updated file ([11](evidence/linux/linux-11-netplan-after.txt)) | permanent fix, at the source |
| `sudo netplan apply` | no errors | no output ([11b](evidence/linux/linux-11b-netplan-apply.txt)) | applied |
| `resolvectl status`, `getent hosts google.com` | DNS from DHCP | DNS shows `8.8.8.8`, `exit=0` ([11c](evidence/linux/linux-11c-resolvectl-after.txt), [11d](evidence/linux/linux-11d-dns-after-apply.txt)) | works, but `8.8.8.8` is left over from my temporary change, so this proves nothing yet — the reboot decides |
| `sudo ufw status` | not blocking | `inactive` ([11e](evidence/linux/linux-11e-ufw.txt)) | firewall ruled out |
| **after reboot:** `ip addr`, `ip route`, `resolvectl status` | everything persisted | `10.0.2.15/24`, `default via 10.0.2.1`, DNS `192.168.0.1` from DHCP ([12](evidence/linux/linux-12-reboot-addr.txt), [12b](evidence/linux/linux-12b-reboot-route.txt), [12c](evidence/linux/linux-12c-reboot-resolvectl.txt)) | DNS now comes from DHCP again, the temporary `8.8.8.8` is gone: the fix is permanent |
| **after reboot:** `ping` gateway, `ping -c 2 8.8.8.8`, `getent hosts google.com`, `ping -c 2 google.com` | all work | 0% loss; name resolves, `exit=0` ([12d](evidence/linux/linux-12d-reboot-ping-gw.txt), [12e](evidence/linux/linux-12e-reboot-ping-ip.txt), [12f](evidence/linux/linux-12f-reboot-dns.txt), [12g](evidence/linux/linux-12g-reboot-ping-dns.txt)) | **fixed and survives reboot** |
