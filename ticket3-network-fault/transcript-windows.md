# Windows Transcript (`lab02-windows`)

| Command | Expected | Got | Concluded |
| :--- | :--- | :--- | :--- |
| `netsh interface show interface` | Connected adapter | Saved in `evidence/windows/win-*.txt` | Layer 1 checked |
| `ipconfig /all` | IP, mask, gateway, DNS | Saved in `evidence/windows/win-*.txt` | Check routing and gateway |
| `ping 10.0.2.1` | Gateway reply | Saved in `evidence/windows/win-*.txt` | Local path status captured |
| `ping 8.8.8.8` | Internet IP reply | Saved in `evidence/windows/win-*.txt` | Check DNS next |
| `nslookup google.com` | Resolved address | Saved in `evidence/windows/win-*.txt` | Name resolution status captured |
| `netsh advfirewall show allprofiles` | Profiles inspected, not disabled | Saved in `evidence/windows/win-*.txt` | Firewall kept on; re-check after reboot |
