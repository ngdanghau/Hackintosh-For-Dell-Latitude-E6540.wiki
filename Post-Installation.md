1. Download "EFI For Post-Installation" with lasted version in [here](https://github.com/ngdanghau/DELL-latitude-E6540-macOS/releases)
2. Download Clover Bootloader in [here](https://sourceforge.net/projects/cloverefiboot/)
3. Open Clover Clover_v2.4k_rxxxx.pkg (xxxx with version. With me version is 4961)
4. Choose <code>Continue</code> -> <code>Continue</code> -> <code>Continue</code> 
5. Click <code>Change Install Location</code> -> Choose Drive with name that you set while install macOS  -> <code>Continue</code>
6. Click <code>Install</code>.
7. After install, one Disk with name EFI is show in desktop, open it and remove anything in this.
8. Exact the EFI.zip above and copy <code>EFI</code> to <code>EFI drive</code>
9. Open EFI/CLOVER/kexts/Other/CopyToLE
10. Copy all kexts in <code>EFI/CLOVER/kexts/Other/CopyToLE</code> to <code>Lirary/Extensions</code> in OS System
11. Shutdown and open again (You can use Restart but sometime Restart don't work for first time). Even you must press the Power Button and Press again to open.