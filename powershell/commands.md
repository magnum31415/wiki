# Powershell commands

## 
- **Comprobar que el archivo a instalar es el original**
  
````
 Get-AuthenticodeSignature .\Obsidian-1.15.1.exe | Format-List Status, SignerCertificate


Status            : Valid
SignerCertificate : [Subject]
                      CN=Dynalist Inc, O=Dynalist Inc, L=Oakville, S=Ontario, C=CA

                    [Issuer]
                      CN=Microsoft ID Verified CS EOC CA 03, O=Microsoft Corporation, C=US

                    [Serial Number]
                      330009BAB6CEB020641316650600000009BAB6

                    [Not Before]
                      11/11/2026 6:56:17 AM

                    [Not After]
                      11/14/2026 6:56:17 AM

                    [Thumbprint]
                      AE5E634FCE9DF44D7378BD536EB59DFFAD136841

````

- **Sacar la huella**
````
Get-FileHash .\Obsidian-1.15.1.exe -Algorithm SHA256

Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          218C7D30ACC065355CE94719DD996D5E2A2347CDE3811EA5DC29380583F02B58       C:\Users\123412341\Downloads\O...
````

- **Control de instalación de aplicaciones - AIC son las siglas de App Install Control**
 - **Desactivar AicEnabled (como administrador)**
   ````
     Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled" -Value "Anywhere"

     Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled"
     Anywhere
   ````
 - **Activar AicEnabled (como administrador)**
   ````
   Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled" -Value "StoreOnly"
   
   Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled"
   StoreOnly
   ````
- **Instalar obsidian (como user)**
  ````
  cd $env:USERPROFILE\Downloads
  #quitarle al archivo la marca de «descargado de internet».
  Unblock-File .\Obsidian-1.15.1.exe
  #lanzar instlacion
  Start-Process .\Obsidian-1.15.1.exe
  ````
- **Borrar ficheros**
  ````
  Remove-Item "$env:USERPROFILE\Downloads\Obsidian-1.15.1*.exe"
  ````
