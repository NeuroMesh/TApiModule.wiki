## SYNOPSIS
Gets the last round of voters

## SYNTAX

### Set 1
```
Get-TApiVoters [[-address] <String>] [[-start] <Int32>] [[-limit] <Int32>] [<CommonParameters>]
```

## DESCRIPTION
Gets the last voting round and returns a list of voters for the specified candidate address


## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
C:\PS> Get-TApiVoters -address TMEQ4hu7DtLTHPn6qPsYktk1QGdTbAyTEK -start 500 -limit 50
```

Gets the voters starting at page 500 and limits the results returned per request to 50

### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
C:\PS> Get-TApiVoters -address TMEQ4hu7DtLTHPn6qPsYktk1QGdTbAyTEK
```

Gets all voters for the current round starting at page 0 and the default API limit of 100 results per request

## PARAMETERS

### address


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: True (ByValue)
```

### start


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: 
Pipeline Input: false
```

### limit


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### System.Object