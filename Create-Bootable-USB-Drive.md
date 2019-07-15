1. Insert the USB drive on a running OS X system
2. Open <code>/Applications/Utilities/Disk Utility</code> or <code>Launchpad/Other/Disk Utility</code>
3. <code>View</code> -> Tick <code>Show All Devices</code>
4. Highlight the USB drive in left column
![Create USB](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/CreateUSB.png)
5. Click <code>Erase</code>
8. Under Name: type "install_osx"
9. Under Format: choose <code>Mac OS Extended (Journaled)</code>
10. Under Scheme: choose <code>GUID Partition Map</code>
11. Click <code>Erase</code> and wait a moment.
![EraseUSB](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/EraseUSB.png)
12. Open <code>/Applications/Utilities/Terminal</code> or <code>Launchpad/Other/Terminal</code>
13. Type <code>sudo "/Applications/Install macOS Mojave.app/Contents/Resources/createinstallmedia" --volume  /Volumes/install_osx --nointeraction</code> and Enter

![createinstallmedia](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/createinstallmedia.png)

14. Waiting a 10-20 minutes, it will done and auto rename USB to "Install macOS Mojave"
15. Open Clover Clover_v2.4k_rxxxx.pkg (xxxx with version. With me version is 4961)
16. Choose <code>Continue</code> -> <code>Continue</code> -> <code>Continue</code> 
17. Click <code>Change Install Location</code> -> Choose USB with name "Install macOS Mojave"  -> <code>Continue</code>
![ChangeInstallLocation](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/ChangeInstallLocation.png)
18. Click <code>Customize</code> and choose the following options:
![Customize1](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/Customize1.png)
![Customize1](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/Customize2.png)
![Customize1](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/Customize3.png)
![Customize1](https://raw.githubusercontent.com/ngdanghau/DELL-latitude-E6540-macOS/master/screenshots/Customize4.png)
18. Click <code>Install</code>.
19. Add other part from post of me.
20. Done.