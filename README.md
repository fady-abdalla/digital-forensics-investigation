# Digital Forensics Investigation of an Infected Windows 10 Machine

A full forensic investigation my team and I carried out for the Introduction to Security and Forensic Technologies (ISFT) module at Asia Pacific University (APU). We were given a Windows 10 virtual machine that had been infected on purpose, and our job was to find out what happened to it, the way a real investigator would.

## How we worked
We split the case into three phases: acquisition, analysis and reporting.

1. **Getting in:** the user account was locked, so we used OSINT research to find a likely password pattern and gain access.
2. **Acquisition:** we captured the RAM with Magnet RAM Capture and imaged the disk with FTK Imager, and hashed every image so the evidence could be shown to be unchanged.
3. **Chain of custody:** we documented how each piece of evidence was handled, in an isolated virtual lab.
4. **Memory analysis:** with Volatility we looked at running processes (pslist, pstree), network connections (netscan) and loaded DLLs.
5. **Disk analysis:** with Autopsy and The Sleuth Kit we went through the file system, suspicious folders, event logs, browser history and a timeline of activity. We checked file hashes with HashMyFiles, Malwarebytes and Hybrid Analysis.
6. **Correlation:** we matched what we saw in memory against what we found on disk to rebuild the attack.

## What we found
- Malicious executables hidden in ProgramData, AppData and Temp folders, which showed up both in memory and on disk.
- Persistence through Run and RunOnce registry entries.
- Connections to unknown outside IP addresses.
- Overwritten Windows Error Reporting files and logs, an attempt to cover its tracks.
- The likely entry point was an unsafe download.

We wrote these up as indicators of compromise and a step-by-step timeline of the attack: download, execution, persistence, outside communication and cover-up.

## Tools
Magnet RAM Capture, FTK Imager, Volatility, Autopsy, The Sleuth Kit, HashMyFiles, Malwarebytes, Hybrid Analysis.

## Team
Group project with seven classmates; the work was shared equally across the team. The full report is not included here because it lists my classmates' names and student IDs.

Fady Mohamed, BSc Computer Science (Cyber Security), APU.
