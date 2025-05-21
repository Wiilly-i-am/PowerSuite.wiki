### So, ADK or .PS1?
**ADK** is a "Windows Assessment and Deployment Kit" Configured to AutoRun PowerShell and the PowerSuite Script. This allows us to run Payloads & Exploits that require Administrator Access or TrustedInstaller Access.

**.PS1** is a "PowerShell Script", its alot like Running a [cmdlet¹](https://en.wikipedia.org/wiki/PowerShell). This is to be Executed in the Windows Desktop Enviroment.


ADK:
-

- Can run Exploits and Payloads that Require TrustedInstaller

- Requires a USB Storage Devce with atleest 4GB

.PS1:
-

- Run in Windows Desktop Enviroment

- Finish Some Payloads and Exploits

- Run Scripts

- Requires ```Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process```