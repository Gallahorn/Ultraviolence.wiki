**TLDR**; Many third party antivirus applications are incompatible with Wabbajack modlists and Mod Organizer 2 virtual file System. Use Windows' built in AV (Windows Defender) instead.

If experiencing problems running Wabbajack such as the exe being deleted or no progress during the installation phase, first try adding the Wabbajack exe location, the modlist install path, and the modlist downloads path to the exclusions in your antivirus of choice.

[Click here for a guide on how to do this for Windows Defender](https://support.microsoft.com/en-gb/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26#:~:text=Go%20to%20Start%20%3E%20Settings%20%3E%20Update,%2C%20file%20types%2C%20or%20process.)

Note: If you're using Webroot or any other free 3rd party antivirus it's likely that adding the folders to exclusions will not be enough and you'll need to disable or uninstall your 3rd party AV as they can incorrectly mark usvfs_proxy_x86.exe, among other files, as a virus, a file needed for Mod Organizer 2 to work. We recommend doing so anyway in case it's a free one, as Windows Defender is likely much better at stopping threats than that is (according to data from av-test.org https://www.av-test.org/en/antivirus/home-windows/).

If you still think a file is a virus, you can upload it to virustotal and get it scanned by multiple antiviruses. Here is a scan of the file mentioned above, of which 2 antiviruses report a false positive:
https://www.virustotal.com/gui/file/356c029b7bf0bed41460ceacf2c756560101b9b0977c349925d81d76392dd0c4/detection