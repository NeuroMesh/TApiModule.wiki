## SYNOPSIS
Sets the desired TApi settings

## SYNTAX

### Set 1
```
Set-TApiSettings [[-ownerAddress] <String>] [[-tronscanApiUri] <String>] [[-logPath] <String>] [[-operationsLog] <String>] [[-transactionsLog] <String>] [-clear] [-privateKey] [<CommonParameters>]
```

## DESCRIPTION
This function is used to store and update TApi settings in the registry.
If no parameters are specified it will check to see if the registry key exists, and populate it for first use if not.
It will store the private key as a secure string inthe registry and it can only be decrypted by the account that created it.

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Set-TApiSecureSetting
```

Checks for the existance of the setting store and if it doesn't exist it will create a new instance specific for your account

### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
PS C:\>Set-TApiSecureSetting -privateKey
```

Prompts you to set a new private key.  If one already exists it will prompt you to overwrite it

### 
-------------------------- EXAMPLE 3 --------------------------
```powershell
PS C:\>Set-TApiSecureSetting -ownerAddress TNv9VoBUyzu1fMitzffJpTStT3s26Eseop
```

Sets a new owner address.  If one already exists it will prompt you to overwrite it

### 
-------------------------- EXAMPLE 4 --------------------------
```powershell
PS C:\>Set-TApiSecureSetting -ownerAddress TNv9VoBUyzu1fMitzffJpTStT3s26Eseop -privateKey
```

Strings the above two operations together.  You can specify multiple commands at the same time

## PARAMETERS

### clear
Clear is a switch parameter that will prompt you to authorize the deletion of the private key from the registry

```yaml
Type: SwitchParameter
Parameter Sets: Set 1
Aliases: 

Required: false
Position: named
Default Value: False
Pipeline Input: false
```

### privateKey
privateKey is a switch parameter that will prompt you to enter a private key.  It is 'starred' out so you cannot see it, and it will store this as a secure string in the registry.
This can only be decrypted by the account that created it.  If it exists it will prompt you to overwrite it.

```yaml
Type: SwitchParameter
Parameter Sets: Set 1
Aliases: 

Required: false
Position: named
Default Value: False
Pipeline Input: false
```

### ownerAddress
ownerAddress will take a string value and set it as the Owner Address in the registry.  This is you public key and where the asset's you send will come from
If it exists you will be prompted to overwrite it.

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: false
```

### tronscanApiUri
the tronscanApiUri is the base address that will be used used by the module to form queries to submit.  This should end in /api
This should never be set to the public tronscan API if you are performing send actions.  Only ever set this to you own local instance or risk having your private key intercepted

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: https://api.tronscan.org/api
Pipeline Input: false
```

### logPath
This is the base path used for all logs.  By default logs are saved in the users local appData directory

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: "$env:LOCALAPPDATA\NeuroMesh\TApi"
Pipeline Input: false
```

### operationsLog
This is the name of the log file that will show you all of your actions performed when using the TApi Module

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 3
Default Value: Operations.log
Pipeline Input: false
```

### transactionsLog
This is the name of the log file that will record the transactions you create from sending assets

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 4
Default Value: Transactions.csv
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
