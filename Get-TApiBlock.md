## SYNOPSIS
Gets the latest block value

## SYNTAX

### hash
```
Get-TApiBlock [-hash <String>] [<CommonParameters>]
```

### phash
```
Get-TApiBlock [-parentHash <String>] [<CommonParameters>]
```

### num
```
Get-TApiBlock [-number <Int64>] [<CommonParameters>]
```

### prod
```
Get-TApiBlock [-producer <String>] [<CommonParameters>]
```

## DESCRIPTION
Queries the blockchain and returns the current block height

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
C:\PS> Get-TApiBlock -number 200345
```

Gets the block by its block height 

## PARAMETERS

### hash


```yaml
Type: String
Parameter Sets: hash
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### parentHash


```yaml
Type: String
Parameter Sets: phash
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### number


```yaml
Type: Int64
Parameter Sets: num
Aliases: 

Required: false
Position: named
Default Value: 0
Pipeline Input: false
```

### producer


```yaml
Type: String
Parameter Sets: prod
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).