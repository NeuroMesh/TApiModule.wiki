## SYNOPSIS
Gets a list of transactions

## SYNTAX

### Set 1
```
Get-TApiTransaction [[-hash] <String>] [[-block] <Int64>] [<CommonParameters>]
```

## DESCRIPTION
Queries the blockchain and returns a list of transactions by hash or block number

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Get-TApiTransaction -hash 2270c80d241932126ac8f9d955da7fb6a6f784d1354853224ca2634e049becc4
```

Get a single transaction by suplying the hash


## PARAMETERS

### hash
Query by hash

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: false
```

### block
Query by block number

```yaml
Type: Int64
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: 0
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
