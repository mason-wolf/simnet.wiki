* whoami
* net user
* query user
* systeminfo
* reg query HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce
* reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
* reg query HKLM\System\CurrentControlSet\Services
* ipconfig
* arp -a
* Get-WinEvent -LogName System -MaxEvents 20
* Get-WinEvent -LogName Security -MaxEvents 20
* Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} -MaxEvents 1
* Get-CimInstance -ClassName Win32_UserAccount -Filter "LocalAccount='True'"