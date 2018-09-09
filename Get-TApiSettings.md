## SYNOPSIS
Gets the current TApi Module settings

## SYNTAX

### Set 1
```
Get-TApiSettings [<CommonParameters>]
```

## DESCRIPTION
Gets the current TApi Module settings from the registry and returns a hashtable

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>$s = Get-TApiSettings
```

Returns an object of settings that can be access by $s.TronScanAPI...

## PARAMETERS

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).