## SYNOPSIS
Gets the top 1000 wallets with the highest TRX holdings in SUN

## SYNTAX

### Set 1
```
Get-TApiTopWallets [<CommonParameters>]
```

## DESCRIPTION
Returns a list of the highest holding wallets on Tronscan by Trx value

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Get-TApiTopWallets | Out-GridView
```

Returns the list of wallets to a spreadsheet for viewing, sorting and filtering

## PARAMETERS

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).