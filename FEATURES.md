# installation du Net Framework 3.5,l'option /LimitAccess permet d'interdire la vérif et l'install du composants depuis windows update
```plaintext
DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:D:\\Sources\\SxS
```
# Installation de IIS6 compatibility pour la console d'admin Exchange 2010,l'option /LimitAccess permet d'interdire la vérif et l'install du composants depuis windows update
```plaintext
dism /online /Enable-Feature /FeatureName:IIS-IIS6ManagementCompatibility /all /LimitAccess /Source:D:\\Sources\\SxS 
```
# pour avoir la liste des features présents sur l'image local du PC
```plaintext
Dism /online /Get-Features
```
# commande de base pour activer un composants windows, l'option /LimitAccess permet d'interdire la vérif et l'install du composants depuis windows update
```plaintext
Dism /online /enable-feature /FeatureName:\[yourfeaturehere\] 
```
# MODULE IMPORT-EXCEL POWERSHELL :
```plaintext
Install-Module -Name ImportExcel
```
Exemples :

Verification si le compute et les disques d'une vm sont bien au même DCS:
```plaintext
Import-Excel 'C:\\Users\\A09\\Absys Cyborg\\Teams DSI - Infra - DSI - Infra\\Réseaux\\List\_VM\_PROD.xlsx' -worksheetname LIST -importcolumns @(1) -noheader -startrow 2 | foreach ("p1") | Get-VM -computername SDCSCHV01 | ForEach-Object {Get-VHD -ComputerName $\_.ComputerName -VMId $\_.VMId} | Select -Property path,computername,vhdtype,@{label='Size(GB)';expression={$\_.filesize/1gb -as \[int\]}} | Export-Excel 'C:\\Users\\A09\\Absys Cyborg\\Teams DSI - Infra - DSI - Infra\\Réseaux\\List\_VM\_PROD.xlsx' -WorksheetName VHD
```
# INTERFACE GRAPHIQUE SUR SERVER CORE

## Installer l'interface graphique sur un serveur core
```plaintext
Dism /online /enable-feature /featurename:NetFx3 /All /Source:X:\\sources\\sxs /LimitAccess => permet d'intaller net framework 3.5 qui nécessaire pour la suite
```
```plaintext
copy d:\\sources\\install.wim c:\\sources\\install.wim
```
```plaintext
attrib.exe -r c:\\sources\\install.wim (=>enlève la lecture seule sur le fichier)
```
```plaintext
Dism /get-wiminfo /wimfile:c:\\sources\\install.wim => pour connaitre le numéro d'index de fichier wim
```plaintext
Install-WindowsFeature Server-Gui-Mgmt-Infra,Server-Gui-Shell –Source wim:c:\\sources\\install.wim:2 (est le numéro de l'index voulu)
```
## Installer l'interface graphique sur un serveur core (sans licence volume): (les roles sont présents mais pas activer))
```plaintext
Add-WindowsFeature Server-Gui-Shell, Server-Gui-Mgmt-Infra
```
# LISTE FEATURES
```plaintext
Get-WindowsFeature
```
```plaintext
Get-WindowsFeature | Where-Object {$\_.InstallState -eq "Removed"}
```
```plaintext
Get-WindowsFeature | Where-Object {$\_.InstallState -eq "Available"}
```
```plaintext
Get-WindowsFeature | Where-Object {$\_.InstallState -eq "Installed"}
```