```bat

Integrate Drivers into Windows 10/11 ISO

Command :

1.Export Drivers from current OS :
dism /online /export-driver /destination:"path"

eg : dism /online /export-driver /destination:D:\drivers

2.Check WIM Information :
dism /Get-WimInfo /WimFile:"wimpath"

eg :  dism /Get-WimInfo /WimFile:E:\sources\install.wim

3.Export specific Image :
dism /Export-Image /SourceImageFile:"wimpath" /SourceIndex: /DestinationImageFile:"wimpath" /Compress:max /CheckIntegrity

eg :  dism /Export-Image /SourceImageFile:E:\sources.install.wim /SourceIndex:6 /DestinationImageFile:D:\install.wim /Compress:max /CheckIntegrity

4. Mount the Image :
dism /Mount-Image /ImageFile:"wimpath" /Index:1 /MountDir:"mountpath"

eg : dism /Mount-Image /ImageFile:D:\install.wim /Index:1 /MountDir:D:\mount

5.Add Drivers to the Mounted Image :
dism /Image:"mountpath" /Add-Driver /Driver:"driverpath" /Recurse

eg : dism /Image:D:\mount /Add-Driver /Driver:D:\drivers /Recurse

6.Unmount and Commit Changes :
dism /Unmount-Image /MountDir:"mountpath" /Commit

eg : dism /Unmount-Image /MountDir:D:\mount /Commit

⬇Download :

Windows 11 ISO : https://www.microsoft.com/en-us/software-download/windows11

AnyBurn : https://www.anyburn.com/download.php
```

