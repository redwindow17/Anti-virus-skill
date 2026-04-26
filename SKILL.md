# Anti-Virus Agent Skill

This skill allows the agent to perform security checks on a Windows system to identify potential threats, suspicious processes, and unauthorized remote access tools.

## Instructions

When the user asks to check for viruses, hacking, or suspicious activity:

1.  **Process Analysis**:
    *   List top CPU and memory-consuming processes.
    *   Check for known remote access tools (e.g., AnyDesk, TeamViewer, VNC).
    *   Inspect process command lines for suspicious scripts or hidden executions.
    *   `Get-Process | Select-Object Id, Name, Path, Company, CommandLine | Sort-Object CPU -Descending | Select-Object -First 20`

2.  **Network Activity**:
    *   Check for established network connections, especially those originating from suspicious processes.
    *   `Get-NetTCPConnection -State Established | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess`

3.  **Persistence & Startup**:
    *   Check startup folders and registry keys for suspicious entries.
    *   Inspect Scheduled Tasks for recently created or unusual tasks.
    *   `Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User`
    *   `Get-ScheduledTask | Where-Object { $_.State -ne 'Disabled' } | Select-Object TaskName, TaskPath, Actions`

4.  **User & System Integrity**:
    *   List local user accounts and check for recently added or enabled Guest/Administrator accounts.
    *   Check the `hosts` file for unauthorized redirects.
    *   `Get-LocalUser | Select-Object Name, Enabled, LastLogon`
    *   `Get-Content C:\Windows\System32\drivers\etc\hosts`

5.  **File System Triage**:
    *   Scan `Downloads` and `Temp` folders for recent executables, zip files, or scripts.
    *   `Get-ChildItem -Path $env:TEMP, "$env:USERPROFILE\Downloads" -Recurse -Include *.exe, *.ps1, *.bat, *.zip, *.rar, *.pdf -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 20`

## Tools to use

*   `run_in_terminal`: Use PowerShell commands for deep system inspection.
*   `read_file`: To inspect suspicious scripts or the hosts file.
*   `list_dir`: To browse directories for unusual files.

## Reporting Format

Provide a summary grouped by:
1.  **High Risk**: Immediate threats or unauthorized remote access.
2.  **Suspicious**: Items that need user verification.
3.  **Informational**: General system state and legitimate tools.
4.  **Recommended Actions**: Specific steps to mitigate findings.
