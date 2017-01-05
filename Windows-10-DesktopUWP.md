* Join Microsoft Developer program and fill the form https://developer.microsoft.com/en-us/windows/projects/campaigns/desktop-bridge
* Download from Windows Store "Desktop App Converter"
* Download latest release https://github.com/open-eid/qdigidoc/releases/
* Create metadata

    DesktopAppConverter.exe -Installer .\Digidoc3_Client-3.12.4.1468BETA.x64.en-US.qt.msi -Destination ".\DigiDoc" -PackageName "DigiDoc" -Publisher "CN=Publisher" -PublisherDisplayName "Publisher" -Version 3.12.4.0 -Verbose

* Create signing certificate

    "C:\Program Files (x86)\Windows Kits\10\bin\x64\MakeCert.exe" /n "CN=Provider" /r /h 0 /eku "1.3.6.1.5.5.7.3.3,1.3.6.1.4.1.311.10.3.13" /e "01/01/2020" /sv Provider.pvk Provider.cer
    "C:\Program Files (x86)\Windows Kits\10\bin\x64\Pvk2Pfx.exe" /pvk Provider.pvk /spc Provider.cer /pfx Provider.pfx

* Adjust AppxManifest.xml and \Assets icons
* Package and sign appx

    "C:\Program Files (x86)\Windows Kits\10\bin\x64\makeappx.exe" pack -d DigiDoc -p DigiDoc.appx
    "C:\Program Files (x86)\Windows Kits\10\bin\x64\signtool.exe" sign -f Provider.pfx -fd SHA256 -v Provider.appx

* Upload to Microsoft Developer Dashboard

### Links:
* https://developer.microsoft.com/en-us/windows/bridges/desktop
* https://msdn.microsoft.com/en-us/windows/uwp/porting/desktop-to-uwp-root
* https://msdn.microsoft.com/en-us/windows/uwp/porting/desktop-to-uwp-run-desktop-app-converter