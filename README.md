# AveMaria-RAT-WARZONE.v2---Full-Behavioral-Analysis
Performed malware analysis of AveMariaRAT using SentinelOne. Sample sourced from MalwareBazaar. Observed anti-forensics behavior—attempts to remove Mark-of-the-Web (Zone.Identifier) to hide internet origin. Successfully detected and mitigated.

WARZONE.v2 (also known as AveMaria / Ave Maria RAT) is a commercially available backdoor targeting Windows systems. It provides adversaries with keylogging, password theft from browsers and mail clients, VNC/hidden RDP access, reverse proxy, and remote shell capabilities. This sample was confirmed by Google Threat Intelligence with a risk score of 80 (High) and classified under the WARZONE malware family.
Indicators of compromise
SHA-256 (file)
c3105cdaac7f7886aedf30ba4da177472786d9bca22f4a787eff…
SHA-1 (parent)
057ae750c8022111e3466189184ea3039f50201d
Executable
tdimages.exe
C2 ip:port
196.251.100.20:5210
C2 ASN
AS214967 — OPTIBOUNCE (US)
ThreatFox IOC ID
1693286
ThreatFox UUID
c2e3cf64-ec8d-11f0-9957-42010aa4000a
First seen
2026-01-08 12:30:05 UTC
Confidence
100% (ThreatFox)
Malware aliases
AVE_MARIA, AveMariaRAT, Warzone RAT, WarzoneRAT, avemaria, Avemaria (Internet), HeartCrypt (Palo Alto Networks)


**Behavioral signatures**
Evasion & Anti-analysis
SetUnhandledExceptionFilter detected — possible anti-debug mechanism
Guard pages detected — possible anti-debugging
Possible date expiration check — exits early after querying local time
Checks for mouse movement — sandbox/VM detection heuristic
Checks BIOS version — possible anti-virtualization
Checks disk drive presence in registry — possible anti-virtualization
Detects VirtualBox via file presence check
Detects VMware via file presence check
Process injection & memory manipulation
Resumed a thread in another process
Writes to the memory of another process
Writes an executable to another process's memory
Creates RWX (Read-Write-Execute) memory region
Reads data out of its own binary image (self-injection / reflective loading)
Persistence & payload
Installs itself for autorun at Windows startup
Accesses or creates Warzone RAT directories and/or files
Attempts to remove evidence of file being downloaded from the internet (Zone.Identifier)
Queries keyboard layout — reconnaissance / language targeting
Checks available memory
Detection intelligence
At least one IP, domain, or filename found in a crypto call — C2 communication obfuscation
Binary likely contains encrypted or compressed data
Binary triggered multiple YARA rules
YARA detections observed in process dumps, payloads, and dropped files


**Malware capabilities (WARZONE.v2)**
Keylogging
Browser password recovery — Chrome, Firefox, Internet Explorer
Mail client password recovery — Outlook, Thunderbird
Remote desktop access (VNC + Hidden RDP)
Webcam control
Remote shell
Reverse proxy
File management
C2 communication via TCP protocol


**Threat intelligence context**
Malware family
WARZONE.v2
Category
Backdoor / Remote Access Trojan (RAT)
Target OS
Windows
Associated threat actor
APT44
Associated malware
AGENTTESLA, ASYNCRAT, BEAST, BLACKSHADESRAT (+9 more)
Intel source
Google Threat Intelligence, ThreatFox (abuse.ch)
