Welcome to the onegetpoc wiki!

* open powershell as admin 
* need to configure your default proxy settings in your powershell profile. Start powershell and run the following

notepad $PROFILE

This will start notepad and open your powershell profile. If the file doesn’t exist, Notepad will prompt you to create it.

Add these lines to the profile script:

[system.net.webrequest]::defaultwebproxy = new-object system.net.webproxy('http://YourProxyHostNameGoesHere:ProxyPortGoesHere')

[system.net.webrequest]::defaultwebproxy.credentials = [System.Net.CredentialCache]::DefaultNetworkCredentials

[system.net.webrequest]::defaultwebproxy.BypassProxyOnLocal = $true

Save, close and restart powershell (or execute the profile script with iex $PROFILE).

Now, you can register the default PsRepository with this command:

Register-PSRepository -Default
If you query the registered repositories, you will now see the default PsRepository:

Get-PSRepository

 
Name                      InstallationPolicy   SourceLocation
----                      ------------------   --------------
PSGallery                 Untrusted            https://www.powershellgallery.com/api/v2/

*  find package - to check whether package is available

find-package -name jquery -provider Nuget -Source https://www.nuget.org/api/v2

* save package - with the path  

save-package -name jquery -provider Nuget -Source https://www.nuget.org/api/v2 -path D:\oneget

* Save package works for nuget, however it isn't working for chocolatey


* install-package -source D:\oneget\installables\dotnet-runtime-2.0.0-win-x64.exe  - not working

*  Register-PackageSource -Name "LocalRepo" -Location "D:\oneget\installables" -  ProviderName must be specified. Available Providers

* install-package mongodb -verbose -debug -- not working

* find-package -source D:\oneget\installables 

WARNING: The file extension 'D:\oneget\installables\dotnet-runtime-2.0.0-win-x64.exe' is not valid. The required file
extension is '.nupkg'.

* install-package -source D:\oneget\installables

cmdlet Install-Package at command pipeline position 1
Supply values for the following parameters:
Name[0]: dotnet-runtime-2.0.0-win-x64
Name[1]:
install-package : No match was found for the specified search criteria and package name
'dotnet-runtime-2.0.0-win-x64'. Try Get-PackageSource to see all available registered package sources.

* reference - https://github.com/chocolatey/choco/issues/108  

