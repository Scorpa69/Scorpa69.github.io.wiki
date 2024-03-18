PROBLEME APPLICATION : pour repérer le cache de l'appli et le vider

```plaintext
dir *nom du fichier* /s
```

```plaintext
dir *firefox* /s
```

```plaintext
dir *autodesk* /s
```

```plaintext
dir *outlook* /s
```

```plaintext
dir *azure* /s
```

SUITE MAJ OU ARRET BRUSQUE DE LA MACHINE :

```plaintext
sfc /scannow
```

Si erreur non réparé : 

```plaintext
Dism /Online /Cleanup-Image /RestoreHealth
```

PROBLEME DISQUE: (A faire une fois par mois)

```plaintext
chkdsk C: /f
```

Problème de droit user ou autre : A faire quand problème sur machine user

```plaintext
gpupdate /force
```

redemarrage machine

Pour lancer les outil diag microsoft : voir [https://docs.microsoft.com/fr-fr/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ee424379(v=ws.11)#available-troubleshooting-packs](https://docs.microsoft.com/fr-fr/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ee424379(v=ws.11)#available-troubleshooting-packs)

```plaintext
msdt.exe /id PerformanceDiagnostic
```

Voir l'état de  l'image Windows :

```plaintext
 DISM.exe /Online /Cleanup-image /Scanhealth
```

Réparer l'image Windows :

```plaintext
DISM.exe /Online /Cleanup-image /Restorehealth
```

Réparation démarrage WS2008r2 (ou Win7) :

Faire un 

```plaintext
chkdsk c: /f
```

Utiliser la commande 

```plaintext
bootrec /set nointegritycheck
```

Réparation WMI:

Etat WMI: 

```plaintext
winmgmt /verifyrepository
```

Correction des erreurs: 

```plaintext
winmgmt /salvagerepository
```

Repository: 

```plaintext
winmgmt /resetrepository
```

(ce qui implique qu’il faudra réimporter les classes que les différentes applications ont pu installés sur la machine)

CLASSIC MAINTENANCE: a tester !!

```plaintext
fsutil resource setautoreset true c:\&fsutil usn deletejournal /d /n c:&Dism.exe /online /Cleanup-Image /StartComponentCleanup&sfc /scannow&Dism.exe /Online /Cleanup-Image /RestoreHealth&sfc /scannow&Dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase&pause
```