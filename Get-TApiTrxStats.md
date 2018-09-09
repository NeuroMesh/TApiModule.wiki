## SYNOPSIS
Gets the current stats for TRX from coinmarketcap.com

## SYNTAX

### Set 1
```
Get-TApiTrxStats [[-currency] <String>] [<CommonParameters>]
```

## DESCRIPTION
Gets name, symbol, rank, price in currency of your choosing, prince in BTC, 24h volume in USD, 24h volume in BTC, market cap, available supply, total supply max supply,%change in last hour, %change in last 24 hours, %change in last 7 days
       

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
C:\PS> Get-TApiTrxStats -currency AUD
```

Returns the current price of Trx in $AUD

## PARAMETERS

### currency


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Accepted Values: ETH
                 EUR
                 AUD
                 USD
                 CAD
                 CNY
                 GBP
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### System.Object