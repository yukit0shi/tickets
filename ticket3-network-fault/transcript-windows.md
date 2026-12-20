# Transcript — Windows (`lab02-windows`, CMD)

Raw outputs are in `evidence/windows/`. Every row is a command I actually ran, in order.

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `netsh interface show interface` | adapter Connected | `Ethernet`: Enabled, Connected ([win-01](evidence/windows/win-01-iface.txt)) | adapter is on, cable/link fine |
| `ipconfig /all` | `10.0.2.x`, gateway, DNS | `169.254.61.163/16`, **DHCP Enabled: No**, no gateway ([win-02](evidence/windows/win-02-ipconfig.txt)) | `169.254.x.x` is the "I found no address" fallback: the adapter is not asking DHCP |
| `netsh interface ipv4 show config` | static address or DHCP | `DHCP enabled: No`, no static DNS ([win-03](evidence/windows/win-03-ipv4config.txt)) | nobody set a manual address; DHCP is simply switched off |
| `ping 8.8.8.8` | replies | `General failure`, 100% loss ([win-04](evidence/windows/win-04-ping-ip-before.txt)) | no gateway, nothing can leave; no point pinging a gateway that is not there |
| `ping google.com` | — | `could not find host` ([win-04b](evidence/windows/win-04b-ping-dns-before.txt)) | consequence of no network, not a separate DNS fault |
| `sc query Dhcp` | service running | `RUNNING` ([win-05](evidence/windows/win-05-dhcp-svc.txt)) | **dead end:** the DHCP service is fine; the setting on the adapter is what is off |
| `netsh interface ip set address name="Ethernet" dhcp` | DHCP on | no output ([win-06](evidence/windows/win-06-enable-dhcp.txt)) | **root cause fixed at its source** (an adapter setting, so this is also the permanent fix) |
| `ipconfig /renew` | lease | `10.0.2.3`, gateway `10.0.2.1` ([win-07](evidence/windows/win-07-renew.txt)) | lease obtained |
| `ipconfig /all` | DHCP Yes, DNS | DHCP Yes, DNS `192.168.0.1`, lease from `10.0.2.2` ([win-08](evidence/windows/win-08-ipconfig-after.txt)) | configuration correct |
| `ping 10.0.2.1` | replies | 2/2, 1 ms ([win-09](evidence/windows/win-09-ping-gw.txt)) | gateway reachable |
| `ping 8.8.8.8` | replies | 2/2, ~90 ms ([win-09b](evidence/windows/win-09b-ping-ip-after.txt)) | internet works by IP |
| `nslookup google.com`, `ping google.com` | address, replies | addresses; 2/2 ([win-10](evidence/windows/win-10-nslookup.txt), [win-10b](evidence/windows/win-10b-ping-dns-after.txt)) | names resolve |
| `type C:\Windows\System32\drivers\etc\hosts` | no overrides | comments only ([win-11](evidence/windows/win-11-hosts.txt)) | hosts file ruled out (checked after the fix) |
| **reboot**, then `ipconfig /all` | still DHCP | DHCP Yes, new lease, `10.0.2.3`, DNS `192.168.0.1` ([win-12-reboot-ipconfig](evidence/windows/win-12-reboot-ipconfig.txt)) | the setting persisted |
| **after reboot:** `ping 10.0.2.1`, `ping 8.8.8.8`, `nslookup google.com`, `ping google.com` | all work | 0% loss, name resolves ([win-12-reboot-tests](evidence/windows/win-12-reboot-tests.txt)) | **fixed and survives reboot** |
| `netsh advfirewall show allprofiles`, `route print` | outbound allowed, default route | `AllowOutbound` on all profiles; `0.0.0.0 → 10.0.2.1` ([win-13-firewall](evidence/windows/win-13-firewall.txt), [win-13-route-after](evidence/windows/win-13-route-after.txt)) | firewall and routing are fine; firewall was left ON |
| `net use` | list of shares | empty (output not saved) | no shared-folder server was given in the task, so there was nothing to connect to; "shared folder" is treated as any network resource |
