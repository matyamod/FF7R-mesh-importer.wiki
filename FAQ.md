
### Is the .exe file malware? My antivirus reports it as containing virus.
No, it is a false positive caused by pyinstaller.<br>
<br>
[AVG (and other antiviruses) reports exe file as containing virus · Issue #603 · pyinstaller/pyinstaller](https://github.com/pyinstaller/pyinstaller/issues/603)<br>
<br>
I recompiled the bootloader of pyinstaller to reduce false positives, but it will not completely solve the issue.<br>
<br>