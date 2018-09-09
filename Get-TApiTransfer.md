## SYNOPSIS
Gets a list of transfers

## SYNTAX

### Set 1
```
Get-TApiTransfer [[-hash] <String>] [[-block] <Int64>] [[-destination] <String>] [[-source] <String>] [[-address] <String>] [[-token] <String>] [<CommonParameters>]
```

## DESCRIPTION
Queries the blockchain and returns a list of transfers by hash, block number, inbound to address, outbound from address, both inbound and outbound for an address, or token

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Get-TApiTransfer -Hash 2270c80d241932126ac8f9d955da7fb6a6f784d1354853224ca2634e049becc4
```

Gets a list of transfers with the supplied hash


### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
C:\PS> Get-TApiTransfer -Token HATE
```

Returns a list of transfers for the HATE token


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

### destination
Query by destination address

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: 
Pipeline Input: false
```

### source
Query by source address

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 3
Default Value: 
Pipeline Input: false
```

### address
Query by both source destination address

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 4
Default Value: 
Pipeline Input: false
```

### token
Query by a specific token

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 5
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
