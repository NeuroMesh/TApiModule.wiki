## SYNOPSIS
Internal logger function

## SYNTAX

### Set 1
```
Write-Log [-message] <String> [[-path] <String>] [[-level] <String>] [<CommonParameters>]
```

## DESCRIPTION
Logging function used by the TApi cmdlets

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\> Write-Log -message 'Message to log' -path C:\temp\logfile.log -level Error
```

Takes a message to log as a string, the path to write the file (creates it if it doesn't exist), and specifies the logging level

## PARAMETERS

### message
Content to be logged

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: true
Position: 0
Default Value: 
Pipeline Input: True (ByPropertyName)
```

### path
Log path location

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: $opsLog
Pipeline Input: false
```

### level
Logging level

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: Info
Accepted Values: Error
                 Warn
                 Info
                 Console
                 ConsoleError
                 Debug
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
