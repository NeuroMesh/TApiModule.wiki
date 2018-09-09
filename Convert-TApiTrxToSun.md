## SYNOPSIS
Converts Trx to Sun

## SYNTAX

### Set 1
```
Convert-TApiTrxToSun [[-trx] <Int64>] [<CommonParameters>]
```

## DESCRIPTION
By default, Tronscan uses Sun or Drop when referencing an amount of Trx.  1,000,000SUN = 1Trx
This will convert Trx to Sun.  This is useful when creating contracts.

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>3 | Convert-TApiTrxToSun
```

Returns a value of 3000000 Sun

## PARAMETERS

### trx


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
