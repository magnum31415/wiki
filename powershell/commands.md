---
tags:
  - powershell
  - windows
  - obsidian
fecha: 2026-12-16
---

# Powershell commands

## Comprobar que el archivo a instalar es el original

```powershell
Get-AuthenticodeSignature .\Obsidian-1.15.1.exe | Format-List Status, SignerCertificate
```

```text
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
```

> [!success] Resultado esperado
> `Status : Valid` y firmante **Dynalist Inc** (la empresa que desarrolla Obsidian).

## Sacar la huella

```powershell
Get-FileHash .\Obsidian-1.15.1.exe -Algorithm SHA256
```

```text
Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          218C7D30ACC065355CE94719DD996D5E2A2347CDE3811EA5DC29380583F02B58       C:\Users\123412341\Downloads\O...
```

## Control de instalación de aplicaciones

> [!info] AIC = App Install Control
> Forma parte de Windows Defender SmartScreen. En Configuración aparece como «Elegir dónde obtener aplicaciones». El cambio solo afecta a este PC, no al dominio.

### Desactivar AicEnabled (como administrador)

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled" -Value "Anywhere"

Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled"
```

```text
Anywhere
```

### Activar AicEnabled (como administrador)

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled" -Value "StoreOnly"

Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" -Name "AicEnabled"
```

```text
StoreOnly
```

## Instalar Obsidian (como usuario)

```powershell
cd $env:USERPROFILE\Downloads
# Quitarle al archivo la marca de «descargado de internet»
Unblock-File .\Obsidian-1.15.1.exe
# Lanzar instalación
Start-Process .\Obsidian-1.15.1.exe
```

> [!warning] Sin administrador
> Ejecutar como usuario normal para que Obsidian se instale en tu perfil y no en el de la cuenta de admin.

## Borrar ficheros

```powershell
Remove-Item "$env:USERPROFILE\Downloads\Obsidian-1.15.1*.exe"
```
