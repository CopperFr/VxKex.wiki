If you find an application works with VxKex that is not on this list, please open an issue and it will be added. If you find an application that does not work, you may also open an issue to request support.

In general, if an application offers installer and portable versions, the portable versions have a higher chance of working. Prefer portable applications (.zip/.7z) if possible.

Supported Applications
======================

If you are running Windows 7 SP1 with no updates, some programs on this list will not work. The <ins>KB2533623</ins> (DllDirectories security update) and <ins>KB2670838</ins> (Platform Update) updates are required for many of the programs on the list to function, most notably all the web browsers and Electron applications as well as many of the Qt6 applications.

* **Android Studio Meerkat 2024.3.2 Patch 1**  
Main studio64.exe requires VxKex enabled and version spoof to Windows 10.  
adb.exe in sdk\platform-tools (v35.0.2) requires VxKex enabled without any version spoofing.  
qemu-system-i386.exe and qemu-system-x86_64.exe in sdk\emulator (v35.5.10) requires VxKex enabled and version spoof to Windows 10.

* **Antigravity 1.20.4**  
Installer requires version spoof to Windows 10.  
Main Antigravity.exe requires VxKex enabled.  

* **Blender 4.5.11**  
Installer does not work. Use the portable version.  
Main blender-launcher.exe requires VxKex enabled you can also enable it on blender.exe if you start it directly.  
CUDA Cycles needs **kernel_sm_XX.cubin.zst** files replacement compiled with Cuda 11.8. OptiX needs also blender.exe replacement. Files to replace are available in [BlenderVxKex](https://github.com/CopperFr/BlenderVxKex).  

* **Blender 5.1.2**  
Installer does not work. Use the portable version.  
Main blender-launcher.exe requires VxKex enabled you can also enable it on blender.exe if you start it directly.  
CUDA Cycles needs **kernel_sm_XX.cubin.zst** files replacement compiled with Cuda 11.8. OptiX needs also blender.exe replacement. Files to replace are available in [BlenderVxKex](https://github.com/CopperFr/BlenderVxKex).  

* **Chrome 141.0.7390.123**  
141.0.7390.123_chrome_installer.exe installer can be extracted from offline installer (using 7zip for example) it requires VxKex enabled and version spoof to Windows 10.  
Main chrome.exe requires VxKex enabled.  
SysWOW64 needs flag –no-sandbox to run (not recommended for security).  

* **Firefox 128.9.0esr**  
Installer requires version spoof to Windows 10.  
Main firefox.exe requires VxKex enabled you can also activate it on private_browsing.exe if you use it.  

* **Firefox 130.1**  
Installer requires version spoof to Windows 10.  
Main firefox.exe requires VxKex enabled you can also activate it on private_browsing.exe if you use it.  
You should disable automatic update for example by setting 1 to a DWORD value DisableAppUpdate on the registry Software\Policies\Mozilla\Firefox\DisableAppUpdate key.  

* **GitHub CLI 2.78.0**  
Main gh.exe requires VxKex enabled.  

* **GitHub Desktop 3.5.3**  
Installer requires version spoof to Windows 10.  
Main GitHubDesktop.exe requires VxKex enabled.  

* **GIMP 3.2.4**  
Installer requires version spoof to Windows 10.  
Main gimp.exe requires VxKex enabled to avoid error messages and broken Python features.  
You might see some Python-related error messages in the console. These are network related and do not represent a real issue.  

* **Godot 4.6.3.stable**  
Main Godot_v4.6.3-stable_win64.exe requires VxKex enabled.  

* **GoLang 1.26.2**  
Installer does not work. Use the portable version or remove launch condition of msi with InstEd.  
Main bin\go.exe requires VxKex enabled you can also activate it on bin\gofmt.exe if you use it.  
Executables compiled with go needs VxKex enabled to run on Windows 7.  

* **Inkscape 1.4.4**  
Main inkscape.exe requires VxKex enabled you can also activate it on inkview.exe if you use it.  

* **Opera 123.0.5669.47**  
Installer requires VxKex enabled.  
Main opera.exe and browser_assistant.exe requires VxKex enabled.  
Videos platforms like tiktok, kick, twitch don't work but youtube is ok.  

* **PowerShell 7.6.2**  
Installer does not work. Use the portable version or remove launch condition of msi with InstEd.  
Main pwsh.exe requires VxKex enabled.
If you have some freeze you can add DOTNET_EnableWriteXorExecute=0 env variable.  

* **Python 3.14.6**  
Installer works with version spoof to Windows 10.  
In order to run Python, you must enable VxKex for python.exe and pythonw.exe, which are located in the Python installation folder. The default installation folder is %LOCALAPPDATA%\\Programs\Python. No version spoof is required. You can also enable VxKex for py.exe and pyw.exe, which are located in the Windows folder.  
pyrepl can start with version spoof to Windows 10 but ansi is not displayed correctly and VxKex is not compatible with ansi plugins for Windows 7.  
In order to be able to uninstall Python, you need to enable VxKex and version spoof to Windows 10 for the uninstaller. The uninstaller is located at "%LOCALAPPDATA%\\Package Cache" inside one of the folders. It is usually the only EXE file present.  

* **Rust 1.94.0**  
rustup-init.exe requires VxKex enabled.  
You need to enable VxKex on executable you want to use.  
For symlink in %USERPROFILE%\\.cargo\bin like cargo.exe you need to add them with KexCfg.exe.  

* **Spotify 1.2.61.443**  
Installer requires version spoof to Windows 10.  
After installation, enable VxKex for Spotify.exe in %AppData%\\Spotify. No version spoof is required.  

* **Vivaldi 7.6.3797.63**  
Installer requires version spoof to Windows 10.  
After installation, enable VxKex for Vivaldi.exe. No version spoof is required.  

* **VSCode 1.108.2 / 1.126***  
Installer requires version spoof to Windows 10.  
Main Code.exe requires VxKex enabled.  
*Winpty has been removed since 1.109 but it can be can be reinjected if needed. 1.112-126 have some weird issues with GitHub Copilot Chat extension that can be fixed in extension.js.  

* **VSCodium 1.108.20787 / 1.126.04524***  
Main VSCodium.exe requires VxKex enabled.  
*Winpty has been removed since 1.109 but it can be reinjected if needed.  

* **WinDbg Classic 10.0.2600.1**  
From Windows SDK for Windows 11 22H2. This version of WinDbg supports PDB files >4GB.  
It is recommended to select the “Disable VxKex for child processes” option, otherwise the applications you are debugging may inadvertently have VxKex enabled as well. And you need to select “Disable all application-specific workarounds” because windbg.exe use minimal kex by default.  
