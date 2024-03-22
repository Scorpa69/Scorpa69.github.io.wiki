# Installer les module nécessaire à PS :

```plaintext
Install-Module PowershellGet -Force
```

```plaintext
Install-Module MSOnline
```

# Connexion à Azure AD :

```plaintext
Connect-MsolService
```

# Connexion Azure :

```plaintext
Connect-AzAccount -Tenant xxxx
```

# Deconnexion :

```plaintext
disConnect-AzAccount
```

# Copy a azure SQL DB between azure sql pool server :

```plaintext
New-AzSqlDatabaseCopy -ResourceGroupName "<resourceGroup>" -ServerName $sourceserver -DatabaseName "<databaseName>" -CopyResourceGroupName "myResourceGroup" -CopyServerName $targetserver -CopyDatabaseName "CopyOfMySampleDatabase"
```