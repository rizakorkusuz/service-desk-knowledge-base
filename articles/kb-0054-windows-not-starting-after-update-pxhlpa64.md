# KB-0054: Windows not starting after update (PxHlpa64.sys boot loop / Automatic Repair)

| Field | Value |
| --- | --- |
| Applies to | Windows 11 versions 24H2, 25H2, 26H1, 26H2 with PxHlpa64.sys version 3.1.16 or earlier and VBS enabled, after Windows updates released from late October 2026 (KB5127936 / KB5132061) |
| Audience | Service desk (fleet images, old software removal: desktop / endpoint team) |
| Last reviewed | 2026-12-08 |

## Symptom
- After a Windows update and restart, the PC restarts repeatedly, stops responding at the Windows logo, or opens Automatic Repair or the Windows recovery screen.
- Microsoft known issue title: "Windows might not start on devices with old versions of the PxHlpa64.sys driver" (Confirmed, opened 2 Dec 2026).
- WinRE may ask for the BitLocker recovery key when you open Command Prompt.

## Cause
- Old PxHlpa64.sys driver (3.1.16 or earlier) installed by Adobe Photoshop Elements 9 and older Roxio, Corel or Sonic disc-burning software. Version 3.1.17 and later are not affected.
- When virtualization-based security (VBS) is enabled, Windows cannot load the affected driver during startup.
- Starting update differs by Microsoft page: 25H2/26H2 release health = on or after 28 Oct 2026 (KB5127936); 24H2 release health = on or after 10 Nov 2026 (KB5132061); both KB articles say check before updates on or after 28 Oct 2026.

## Resolution
1. If Windows still starts: check `C:\Windows\System32\drivers` for PxHlpa64.sys; right-click > Properties > Details tab for the version. Not present or 3.1.17+ = this issue does not apply.
2. If 3.1.16 or earlier: update the software that installed it, or uninstall it (Settings > Apps > Installed apps) and restart; then Settings > Windows Update > Check for updates.
3. If Windows won't start: open WinRE (Automatic Repair often opens by itself; WinRE also starts after two consecutive failed starts). Select Troubleshoot > Advanced options > Command Prompt. Have the BitLocker recovery key ready.
4. Find the Windows drive (the command only displays a rename command; it changes nothing):
   `for %d in (C D E F G H I J K L M N O P Q R S T U V W Y Z) do @if exist %d:\Windows\System32\drivers\PxHlpa64.sys echo ren %d:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old`
5. Run the displayed command, e.g. `ren D:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old`. Type `exit`, press Enter, select Continue.
6. In Windows, check the version of PxHlpa64.sys.old; if 3.1.16 or earlier, update or uninstall the old software (step 2).

Optional read-only VBS check (elevated PowerShell): `Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard` (VirtualizationBasedSecurityStatus: 0 not enabled, 1 enabled not running, 2 enabled and running).

Do not: reset/rebuild the PC, uninstall the Windows update, or turn off VBS as the first step for this issue (not Microsoft's workaround for it).

## How to verify
- Windows starts to the sign-in screen after the rename.
- In `C:\Windows\System32\drivers` there is no PxHlpa64.sys, or only PxHlpa64.sys.old, and any reinstalled driver is 3.1.17 or later.

## If this does not work
- Search command prints nothing: PxHlpa64.sys is not installed; this workaround does not apply. Escalate if restarts continue (Microsoft: contact Microsoft Support).
- Escalate with: device name, Windows version/build, last update installed (KB), screen shown (photo), WinRE search-command output, BitLocker key ID (never the key), file version of PxHlpa64.sys(.old), old software found in Installed apps.
- Many PCs affected: route to desktop / endpoint team for image cleanup. Check the Windows release health page for a Microsoft resolution.

## References
- Windows 11, version 24H2 known issues and notifications: https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-24h2
- Windows 11, version 25H2 known issues and notifications: https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-25h2
- October 28, 2026 — KB5127936: https://support.microsoft.com/help/5127936
- November 10, 2026 — KB5132061: https://support.microsoft.com/help/5132061
- Recovery options in Windows: https://support.microsoft.com/en-us/windows/recovery-options-in-windows-31ce2444-7de3-818c-d626-e3b5a3024da5
- Windows RE technical reference: https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-recovery-environment--windows-re--technical-reference
- Find your BitLocker recovery key: https://support.microsoft.com/en-us/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-ea08-f143-056f5ab347d6
- Full guide: https://rizakorkusuz.com/articles/windows-not-starting-after-update-pxhlpa64-service-desk/ (published 8 Dec 2026)
