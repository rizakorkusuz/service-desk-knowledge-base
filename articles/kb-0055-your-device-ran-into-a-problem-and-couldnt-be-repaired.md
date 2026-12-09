# KB-0055: "Your device ran into a problem and couldn't be repaired" / "Couldn't connect to the network" (quick machine recovery)

| Field | Value |
| --- | --- |
| Applies to | Windows 11 version 24H2 and later (quick machine recovery); KB5143112 = 26H2, 25H2 (all editions) and 24H2 Enterprise/Education; KB5143091 = 26H1 |
| Audience | Service desk (QMR policy, Autopatch approvals, reimaging: desktop / endpoint team) |
| Last reviewed | 2026-12-09 |

## Symptom
- Windows doesn't start. A blue WinRE screen says "Your device ran into a problem and couldn't be repaired", "Click or press Enter to see other recovery options", often "Couldn't connect to the network", and "Log file: <drive>:\WINDOWS\System32\Logfiles\Srt\SrtTrail.txt".
- "More recovery options" lists Continue, Quick machine recovery, Troubleshoot, Turn off your PC.
- WinRE may ask for the BitLocker recovery key.

## Cause
- Windows failed to start (WinRE opens after two consecutive failed starts) and Startup Repair couldn't fix it. The real cause is in SrtTrail.txt.
- "Couldn't connect to the network" (own reading, not Microsoft wording): quick machine recovery (QMR) tried to search Windows Update for a fix and had no supported network. WinRE supports unauthenticated Ethernet, WPA-Personal Wi-Fi, and certain machine-certificate WPA-Enterprise profiles; TPM-backed certificate Wi-Fi is not supported.
- QMR defaults: on (one-time scan) for Home and unmanaged Pro; off for Enterprise, Education and domain-joined/managed Pro; on automatically for Windows Autopatch devices.
- December 2026: PxHlpa64.sys (3.1.16 or earlier, VBS on) boot issue resolved 8 Dec 2026 by KB5135566 (prevention); KB5143112 / KB5143091 recover devices that already can't start, delivered only through QMR.

## Resolution
1. Record the exact screen text and log path (photo). Have the BitLocker recovery key ready (aka.ms/aadrecoverykey or aka.ms/myrecoverykey; record only the key ID).
2. Connect wired Ethernet. Press Enter, select Quick machine recovery (or Troubleshoot > Advanced options > Quick machine recovery). If a Microsoft remediation exists, it installs and the PC restarts.
3. If no solution is found: Troubleshoot > Advanced options > Command Prompt; read SrtTrail.txt (read-only, untested helper):
   `for %d in (C D E F G) do @if exist %d:\Windows\System32\LogFiles\Srt\SrtTrail.txt echo Log found on %d:`
   then `notepad D:\Windows\System32\LogFiles\Srt\SrtTrail.txt` (use the letter found). Copy the root cause line into the ticket.
4. Low-risk options in order: Troubleshoot > Point-in-time restore (24H2+; restore points kept up to 3 days; whole PC incl. files rolls back), Troubleshoot > Advanced options > Uninstall updates (files and apps kept), System Restore, Startup Settings > Safe Mode.
5. Offline repair only per Microsoft guidance and after warning the user: `SFC /Scannow /OffBootDir=C:\ /OffWinDir=C:\Windows`, `chkdsk /f /r` (adjust letters; chkdsk /r can take hours).

Do not: Reset this PC or Cloud rebuild (removes files, apps, settings) before escalation; treat the network line as the root cause; put the BitLocker key in the ticket.

Prevention (study notes, not configured by me): Settings > System > Recovery > Quick machine recovery = On, Automatically check for solutions = On. Check with `reagentc.exe /getrecoverysettings`. MDM: Recovery CSP `./Vendor/MSFT/Recovery/QuickMachineRecovery/EnableQuickMachineRecovery` (+ AutoRemediationSettings/EnableAutoRemediation, SetRetryInterval 0-4320, SetTimeToReboot 1-4320), Windows 11 24H2 26100.8737 / 25H2 26200.8737 and later. Autopatch: approve QMR updates in the Windows quality update policy (manual approval is the default).

## How to verify
- Windows starts to the sign-in screen.
- After a QMR fix: Settings > Windows Update > Update history > Quality updates lists the remediation.

## If this does not work
- QMR finds nothing, Uninstall updates fails, no restore point: escalate.
- Escalate with: device name, Windows version, screen photo, log path, SrtTrail.txt root cause line, QMR result (network used: Ethernet/Wi-Fi), options tried and results, BitLocker key ID (never the key), data location (OneDrive synced or not).
- Several PCs with the same screen the same day: check Windows release health; endpoint team to review QMR / Autopatch approvals.
- 24H2 Home/Pro with the PxHlpa64.sys issue: KB5143112 does not list these editions; see KB-0054 rename workaround.

## References
- Quick machine recovery (Microsoft Learn): https://learn.microsoft.com/en-us/windows/configuration/quick-machine-recovery/
- Quick Machine Recovery in Windows (Microsoft Support): https://support.microsoft.com/en-us/windows/experience/backup-recovery/quick-machine-recovery-in-windows
- KB5143112 Quick machine recovery update: https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5143112-windows-11-25h2-24h2-26h2-bcu
- Windows 11, version 26H2 known issues: https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-26H2
- Windows 11, version 26H1 known issues: https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-26h1
- Recovery options in Windows: https://support.microsoft.com/en-us/windows/experience/backup-recovery/recovery-options-in-windows
- Windows RE technical reference: https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-recovery-environment--windows-re--technical-reference
- Windows startup issues troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/windows-boot-issues-troubleshooting
- Recovery CSP: https://learn.microsoft.com/en-us/windows/client-management/mdm/recovery-csp
- Quick machine recovery updates in Windows Autopatch: https://learn.microsoft.com/en-us/windows/deployment/windows-autopatch/manage/windows-autopatch-quick-machine-recovery-updates
- Find your BitLocker recovery key: https://support.microsoft.com/en-us/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-ea08-f143-056f5ab347d6
- Full guide: https://rizakorkusuz.com/articles/your-device-ran-into-a-problem-and-couldnt-be-repaired-service-desk/ (published 9 Dec 2026)
