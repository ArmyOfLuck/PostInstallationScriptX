**What’s wrong with this project (and why it’s risky)**

This is **r33int/Windows10-Postinstall** (the pasted README matches it exactly). It’s a classic aggressive debloat/optimize collection aimed at performance + privacy. The author is transparent about risks, but the design still has several real problems:

### Major safety / design issues

1. **Disables Windows Defender (via LGPO + dControl)**  
   This is the biggest red flag. It improves performance but leaves the system with no real-time protection. Modern malware loves this exact scenario. Windows 11 also fights harder against permanent Defender disablement, so the included tools are workarounds that can break later.

2. **Removes or breaks important components**  
   - OneDrive complete removal  
   - All Xbox services + Game Bar leftovers  
   - Many UWP apps (including Camera, Maps, Sound Recorder, Paint 3D, etc.)  
   - Cortana / Search web features  
   Some of these are fine for a pure gaming/minimal box; many break expected Windows behavior or Microsoft account features.

3. **Services & scheduled tasks are disabled too aggressively**  
   - DiagTrack, Error Reporting, Geolocation, MapsBroker, etc.  
   - Some of these are used by legitimate troubleshooting, Store, or Windows Update related components. Disabling them can cause subtle breakage that is hard to diagnose later.

4. **Group Policy (LGPO) is personal and not modular**  
   The included policy turns off automatic driver installation, Defender, telemetry, Spotlight, etc. It’s not a “safe defaults” policy — it’s the author’s personal setup. Applying it wholesale is the opposite of MVP-safe.

5. **Tools that trade security for performance**  
   - InSpectre (can disable Spectre/Meltdown mitigations)  
   - dgreadiness (VBS / Credential Guard)  
   - MSI mode utility (can break older devices)  
   All of these are optional but are presented as part of the “toolbox.”

6. **No safety rails**  
   - Almost every script elevates itself automatically.  
   - No dry-run / what-if mode.  
   - No logging of what was changed.  
   - `removeApps.ps1` uses a hard-coded `packages.txt` with wildcards and removes for all users — easy to over-remove.  
   - Scripts assume you read the README carefully; most people don’t.

7. **Age / maintenance**  
   Scripts still work on Windows 10/11 but some task names, service names, and package names have changed over time. Parts are already slightly outdated.

**Bottom line**: This is a power-user / enthusiast debloat kit, **not** a safe “just clean my Windows” tool. Running the whole thing is the opposite of MVP-safe.

---

### Most MVP-Safe Script (minimal, reversible, low-risk)

Here is a single, conservative PowerShell script that only does the safest, highest-value privacy/performance actions that almost never cause real breakage:

```powershell
# MVP-Safe Windows Post-Install Tweaks
# Only low-risk privacy + bloat reductions. No Defender, no OneDrive, no services that break features.
# Run as Administrator.

# 1. Stop Windows from auto-installing sponsored apps
$cdm = "HKCU:\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager"
if (!(Test-Path $cdm)) { New-Item -Path $cdm -Force | Out-Null }
$names = @(
    "ContentDeliveryAllowed",
    "OemPreInstalledAppsEnabled",
    "PreInstalledAppsEnabled",
    "PreInstalledAppsEverEnabled",
    "SilentInstalledAppsEnabled",
    "SystemPaneSuggestionsEnabled",
    "SubscribedContent-338387Enabled",
    "SubscribedContent-338388Enabled",
    "SubscribedContent-338389Enabled",
    "SubscribedContent-338393Enabled",
    "SubscribedContent-353694Enabled",
    "SubscribedContent-353696Enabled"
)
foreach ($n in $names) {
    Set-ItemProperty -Path $cdm -Name $n -Value 0 -Type DWord -Force -ErrorAction SilentlyContinue
}

# 2. Disable web search suggestions in Start / Search (Windows 10 2004+)
$explorer = "HKCU:\Software\Policies\Microsoft\Windows\Explorer"
if (!(Test-Path $explorer)) { New-Item -Path $explorer -Force | Out-Null }
Set-ItemProperty -Path $explorer -Name "DisableSearchBoxSuggestions" -Value 1 -Type DWord -Force

# 3. Disable a few purely telemetry scheduled tasks (safe ones)
$tasks = @(
    "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
    "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
    "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
    "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip",
    "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector"
)
foreach ($t in $tasks) {
    schtasks /Change /TN $t /Disable 2>$null
}

# 4. Disable only the most obviously useless services (very conservative list)
$services = @("RetailDemo", "RemoteRegistry", "MapsBroker")
foreach ($s in $services) {
    Set-Service -Name $s -StartupType Disabled -ErrorAction SilentlyContinue
}

Write-Host "`nDone. Changes are mild and mostly reversible." -ForegroundColor Green
Write-Host "Reboot recommended." -ForegroundColor Yellow
```

**What this does (and does NOT do)**  
- Stops sponsored app push  
- Turns off web search suggestions  
- Disables a few pure telemetry tasks  
- Disables only 3 low-impact services  

It does **not**:
- Touch Windows Defender  
- Remove OneDrive  
- Remove any apps  
- Disable Xbox / Game Bar  
- Touch VBS, mitigations, or drivers  
- Apply any Group Policy  

This is the closest thing to a true “MVP safe” version of the project’s intent. Everything else in the original repo should be treated as optional advanced tweaks that you enable only after understanding the trade-offs.