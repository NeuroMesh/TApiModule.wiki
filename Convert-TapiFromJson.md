## SYNOPSIS
Use when ConvertFrom-Json Cmdlet fails.

## SYNTAX

### Set 1
```
Convert-TapiFromJson [[-json] <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Powershells inbuilt ConvertFrom-Json Cmdlet fails when it detects a duplicate property such BitTorrent and bittorrent.
This is a gross work around that was required as there are duplicate tokens but in different case.  This usues .NET Serialization  to create a case insensitive dictionary object

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>$jsonObject | Confert-TApiFromJson
```

Takes an input object containing a json string and converts it in to a dictionary object

## PARAMETERS

### json


```yaml
Type: String[]
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: True (ByValue)
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String[]
