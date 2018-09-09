## SYNOPSIS
Gets a list of unique addresses

## SYNTAX

### Set 1
```
Get-TApiLatestUniqueTransfers [[-number] <Int32>] [[-asset] <String>] [<CommonParameters>]
```

## DESCRIPTION
Gathers the last X number of unique addresses to have sent a transaction.  You can specify the number of addresses  to be returned and scope it to a particular asset.
This can take quite a while if there are many airdrops happening and you've specified a large number of unique addresses to find.
That's why I was nice enough to provide you with a progress counter :)

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
C:\PS> Get-TApiLatestUniqueTransfers -number 10
```

 Gets the last unique 10 addresses to send any asset

### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
C:\PS> Get-TApiLatestUniqueTransfers -asset TERC
```

Gets the last 100 unique addresses to have sent the TronEuropeRewardCoin

## PARAMETERS

### number


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: false
```

### asset


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
