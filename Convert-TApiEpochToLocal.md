## SYNOPSIS
Converts from Epoch time to local time

## SYNTAX

### Set 1
```
Convert-TApiEpochToLocal [[-eTime] <Int64>] [<CommonParameters>]
```

## DESCRIPTION
This takes the Epoch time that the API uses and converts it in to your local timezone.  
It will strip any leading zeros to make it a valid Epoch time

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>1536057417000 | Get-TApiEpochToLocal
```

Returns the Epoch value as the local time

## PARAMETERS

### eTime


```yaml
Type: Int64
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

### System.Int64
