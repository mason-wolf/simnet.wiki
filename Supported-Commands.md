* whoami
* hostname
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
* schtasks /create /tn "MyTask" /tr "C:\Windows\System32\cmd.exe /c calc.exe" /sc onstart
* Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4698} -MaxEvents 20
* schtasks /run /tn "MyTask"
* Get-Service
* sc create badservice binPath="C:\Windows\System32\cmd.exe /c calc.exe" start=auto DisplayName="badService"
* sc query
* net start
* dir /s /b calc.exe
* Get-ChildItem -Recurse -Filter calc.exe