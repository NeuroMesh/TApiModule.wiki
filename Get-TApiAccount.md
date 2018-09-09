## SYNOPSIS
Gets the specified account

## SYNTAX

### address (Default)
```
Get-TApiAccount [-address <String>] [<CommonParameters>]
```

### name
```
Get-TApiAccount [-name <String>] [<CommonParameters>]
```

## DESCRIPTION
Queries the blockchain and returns an account by adress or name

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Get-TApiAccount -address TNv9VoBUyzu1fMitzffJpTStT3s26Eseop
```

Gets the account designated by wallet address TNv9VoBUyzu1fMitzffJpTStT3s26Eseop

## PARAMETERS

### address


```yaml
Type: String
Parameter Sets: address
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### name


```yaml
Type: String
Parameter Sets: name
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).