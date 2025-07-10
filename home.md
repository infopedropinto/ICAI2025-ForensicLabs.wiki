# ICAI2025-ForensicLabs
ICAI 2025 - Digital Forensics and IR


## Volatility

* **Install Volatility v2** - https://bit.ly/44LiACv

* **Volatility 3** - https://github.com/volatilityfoundation/volatility3

* **Documentation** - https://github.com/volatilityfoundation/volatility?tab=readme-ov-file

* **Volatility Workbench** - https://bit.ly/3Tx3sna

* **Get RAM Image** - https://bit.ly/4lK0E1P

### Create RAM image

```vol.py -f cridex.vmem imageinfo
vol.py -f cridex.vmem --profile=WinXPSP2x86 pslist
vol.py -f cridex.vmem --profile=WinXPSP2x86 pstree
vol.py -f cridex.vmem --profile=WinXPSP2x86 pstree

vol.py -f cridex.vmem --profile=WinXPSP2x86 connscan
vol.py -f cridex.vmem --profile=WinXPSP2x86 sockets
vol.py -f cridex.vmem --profile=WinXPSP2x86 cmdline

vol.py -f cridex.vmem --profile=WinXPSP2x86 procdump -p 1640 --dump-dir .
vol.py -f cridex.vmem --profile=WinXPSP2x86 meedump -p 1640 --dump-dir .
strings 1640.dmp | grep -Fi "41.168.5.140" -C 5 
strings 1640.dmp | less

strings 1640.dmp | grep -Fi "/zb/v_01_a/in/"
volatility -f cridex.vmem --profile=WinXPSP2x86 hivelist
volatility -f cridex.vmem --profile=WinXPSP2x86 printkey -K "Software\Microsoft\Windows\CurrentVersion\Run"
strings 1640.dmp | grep -Fi "KB00207877.exe"
```
<h3>Wireshark</h3>

**Download** - https://www.wireshark.org/
