## SYNOPSIS
Helper function used by other cmdlets

## SYNTAX

### p1
```
Invoke-TApiRequest [-resource <String>] [-query <String>] [-method <String>] [<CommonParameters>]
```

### Uri
```
Invoke-TApiRequest [-uri <String>] [-method <String>] [<CommonParameters>]
```

## DESCRIPTION
Cmdlets pass data in to this function in order to GET REST results

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>Invoke-TApiRequest -uri $uri
```

Perform a GET request for the constructed URI

### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
PS C:\>$response = Invoke-TApiRequest -method GET -resource '/transfer' -query '?token=HATE'
```

Performs a request allowing to to specify the method, objectType and query

## PARAMETERS

### resource
This is the objectClass that will be passed in to the query

```yaml
Type: String
Parameter Sets: p1
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### query
This takes a URI for direct operations

```yaml
Type: String
Parameter Sets: p1
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### method
This is the type of operation

```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: false
Position: named
Default Value: GET
Pipeline Input: false
```

### uri


```yaml
Type: String
Parameter Sets: Uri
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

* [System.Object] PSCustomObject
* [System.Object] Dictionary (Only if the returning object has duplicate properties eg, BitTorrent and bittorrent)
